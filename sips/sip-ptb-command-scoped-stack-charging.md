SIP-Number | 
--- | ---
Title | Command-Scoped Stack Gas Charging for PTBs
Description | Scope progressive Move stack gas charging to individual PTB commands while preserving transaction-wide computation limits.
Author | Nguyen Nhat Anh (@anh2025)
Editor | 
Type | Standard
Category | Core
Created | 2026-12-18
Comments-URI | 
Status | 
Requires | N/A

## Abstract

This proposal introduces command-scoped progressive gas charging for operand stack height and abstract stack memory size within Sui Programmable Transaction Blocks (PTBs). At the completion of each top-level PTB command, the command-local stack pricing state is discarded so that the following command starts at the initial stack pricing tiers. Progressive pricing remains unchanged within a command, including all of its nested Move calls. The transaction-wide instruction count, remaining gas budget, native function charges, storage accounting, and applicable resource limits remain in force.

The objective is to align stack-related gas pricing with the lifetime of Move execution resources, without eliminating the economic constraints on total transaction computation.

## Motivation

PTBs are a foundational composability mechanism in Sui. They allow applications to orchestrate existing on-chain functions, pass values between commands, and perform multi-protocol operations atomically without deploying another Move package. This is particularly significant for application developers who are familiar with client-side languages but are not Move experts. Workflows such as routing a swap, depositing the proceeds into a lending protocol, and staking a receipt can be expressed as a sequence of PTB commands.

Sui's progressive gas model is reasonable within a Move execution. Nested calls (including recursive calls where applicable) can retain execution frames and associated values until the nested invocation returns. Nonlinear pricing of intensive resource consumption can help protect validators against disproportionately expensive execution. Operand stack height and abstract memory size are imperfect proxies for that pressure; neither should be equated directly with call depth or actual resident memory.

At the PTB level, however, top-level commands form a flat execution sequence. Each command completes before the next begins. Results, objects, references where supported, and runtime state may persist between commands, but the completed command's Move call frames do not remain active. A sequence of shallow calls is not a deep recursive call tree. Charging subsequent commands at elevated stack tiers solely due to earlier completed commands therefore overstates the persistence of transient stack resource use.

This mismatch penalizes composability: developers can combine individually reasonable calls into a PTB only to encounter sharply increasing stack-related computation charges or exhaust a computation budget. It can discourage client-side composition, push users toward unnecessary wrapper packages or separate non-atomic transactions, and reduce the practical usefulness of PTBs. Wrapper packages are not necessarily cheaper under the existing gas model; the concern is that developers must consider alternative execution structures rather than being able to rely on predictable command-level stack pricing.

## Current Behavior

The PTB interpreter in [`interpreter.rs`](https://github.com/MystenLabs/sui/blob/main/sui-execution/latest/sui-adapter/src/static_programmable_transactions/execution/interpreter.rs) establishes a shared execution context in `execute_inner`, then sequentially invokes `execute_command`. Each successful command performs command-level charging and processes results. The interpreter checks that the metered operand stack height is zero at command entry and exit. It does not reset the gas meter's stack pricing state at that boundary.

The progressive charging implementation in [`tables.rs`](https://github.com/MystenLabs/sui/blob/main/crates/sui-types/src/gas_model/tables.rs) maintains three pricing dimensions:

- **Instruction count:** `instructions_executed` increases as instructions are charged; its multiplier and cached next threshold are transaction-wide.
- **Operand stack height:** `push_stack` raises the current height and may advance the cached tier. `pop_stack` decreases the height but does not lower the multiplier or rewind its next threshold. Even when height returns to zero, the elevated tier survives.
- **Abstract memory size:** `increase_stack_size` adds positive size increments and may advance the pricing tier. `charge` accepts `_decr_size` but ignores it, so the size measure accumulates positive abstract allocation/size charges rather than recording only simultaneously live memory. It does not return to zero at command exit.

For each call to `charge`, the updated pricing multipliers are applied to the number of instructions, abstract memory size increase, and operand pushes, respectively, before pops are recorded. Deduction is against the common transaction gas budget. The `charge_bytes` method can additionally contribute byte charges to the abstract memory accumulator depending on the gas model version.

For illustration, the `initial_cost_schedule_v5` function defines stack height tier thresholds at 1,000 (2x) and 10,000 (10x), and abstract size thresholds at 100,000 (2x), 500,000 (5x), 1,000,000 (100x), and 100,000,000 (1,000x). Both start at 1x. These values describe that source schedule, not an assertion about the gas model currently activated on every network. The actual total cost also depends on the granularity and order of metering operations and transaction-level gas bucketing.

Consider a PTB with three commands that each contribute 400,000 abstract size units and retain no relevant stack values after returning. Under the cumulative model, the abstract size accounting reaches 1,200,000 and enters the 100x tier. With command-local size pricing, each command reaches only 400,000 and its stack-size multiplier reaches 2x. This example compares the tier state, not the overall transaction fee. Instructions, native operations, bytes, and other gas components may still be charged progressively or independently.

## Specification

### 1. Command-local pricing state

For each top-level executable PTB command, maintain an independent stack pricing state containing:

- Current operand stack height, stack-height tier multiplier, and the next height-tier threshold.
- Command-local accumulated abstract memory size, size-tier multiplier, and the next size-tier threshold.
- Command-local high-water marks, if needed for diagnostics.

Initialize this state immediately before processing the first command, and repeat for every subsequent command. Initialize both pricing tiers and their next thresholds from the active cost table at zero; do not hard-code a multiplier of 1 because different schedules, including unmetered schedules, may have different initial values.

Within the command, apply the existing stack charging rules without resetting at ordinary Move function entries or returns. All nested calls and adapter operations within that command share its local state. In particular, retain the existing within-command treatment of positive abstract size increments and stack-height tier progression. This SIP does not propose a new live-memory accounting algorithm.

At successful command completion, after all command charging, result handling, and stack-height invariants have completed, discard the command-local state. Accumulated charges are never refunded. The following command starts with a new local state. A command that fails stops execution under the ordinary failure and gas-accounting rules.

The boundary is an actual executable top-level command in the typed interpreter, rather than a nested Move invocation or a timing annotation. Automatically inserted top-level commands are subject to the same rule. All command kinds, including non-MoveCall commands, use the command scope; package initialization invoked within a Publish command does not introduce additional reset boundaries.

### 2. Transaction-wide accounting

The following must not reset at a command boundary:

- Remaining gas, original budget, gas price, and total gas consumed.
- Total executed instructions, instruction multiplier, and its next threshold.
- Native function accounting and charges.
- Storage charges, rebates, object runtime state, and transaction-level resource counters and limits.
- Legacy transaction-wide abstract size accounting used for byte charging, where applicable.

The transaction remains atomic and subject to the same gas budget and computation ceiling. Final computation bucketing takes place at transaction scope as before. No per-command gas allowance is introduced.

### 3. Byte charges and persistent resources

`charge_bytes` can use the same abstract-size tier machinery as VM stack charging on applicable gas model versions. A blanket reset of `GasStatus` would therefore alter byte pricing and could discard resource usage that is intended to be transaction-wide. This proposal instead separates the command-local VM stack pricing state from existing transaction-wide accounting.

For a conservative initial implementation, retain the original aggregate size/tier updates for `charge_bytes`, including the cumulative positive VM abstract size contributions that historically advance its tier. Continue pricing `charge_bytes` according to that aggregate state and the existing gas-model predicate. Use command-local size pricing only for the stack-size component of `GasStatus::charge` while executing a top-level command. Outside command execution, keep existing charging behavior. This avoids making the new stack tiers a way to reset transaction-wide byte charging.

An empty operand stack does not imply that all transaction memory has been freed. Values retained in PTB results, input objects, cached native runtime data, and effects may survive across command boundaries. Their existing resource charges and hard limits must be preserved. Benchmarks shall examine aggregate retained memory; if limits and charges are insufficient, a separately metered transaction-wide live-PTB-resource limit or charge should be added before activation. Such a mechanism should be based on retained resources rather than the historical maximum operand stack height.

### 4. Protocol activation

Introduce the new behavior behind a protocol-versioned gas-model predicate or feature flag. All execution, simulation, dry-run, estimation, and historical replay paths must use the selected version's semantics. Historical transactions retain the previous gas accounting rules. The cost tables, transaction format, Move language, and command semantics need not change.

## Rationale

A transaction-wide instruction counter measures total execution work, which is cumulative by nature. A stack-height multiplier measures historical stack pressure, while the current abstract-size counter measures positive size work. Treating both memory-related counters as permanently elevated throughout a flat PTB conflates the resource intensity of a command with the aggregate amount of execution.

The proposed model preserves the existing nonlinear penalties for expensive operations within a single command, while ensuring that a completed command does not cause another unrelated command to start at an elevated transient stack tier. The stack-related portion of the cost becomes additive across commands for identical standalone stack traces, though the full transaction fee is not necessarily additive because other pricing dimensions remain global.

This differs from resetting every gas tier. The latter would weaken transaction-wide computational protection by allowing the instruction schedule to restart after each command. Keeping the instruction schedule global is a deliberate conservative compromise. It also differs from replacing stack tiers with a linear schedule everywhere, which would remove protection within nested execution.

## Reference Implementation

The implementation can be localized to the meter and interpreter boundary, with any gas-meter forwarding required by the adapter. The following is conceptual, not compiled Rust.

1. Extract a `CommandStackPricing` state that can be initialized using the active `CostTable`'s `stack_height_tier(0)` and `stack_size_tier(0)`.
2. Add `begin_ptb_command` and `finish_ptb_command` methods to `GasStatus` or an appropriate wrapper. Maintain the transaction-wide accounting described above separately. When metering is active in a command, the stack terms in `charge` use the command-local multipliers; instruction and byte terms retain transaction-wide behavior.
3. In `execute_command`, call the begin method after the existing entry invariant and before argument handling. Call the finish method after `context.charge_command`, `context.result`, and the existing successful exit invariant, before returning success. Ensure all error paths preserve charged gas and cannot leak command-local state into later execution. Retain the existing interpreter behavior when the protocol feature is disabled.
4. Audit all direct users of `push_stack`, `pop_stack`, `increase_stack_size`, and `charge_bytes`, including native calls, so the active local state is updated consistently while legacy aggregate reporting and byte charging remain correct.

Merely assigning the cached multipliers to their initial values is insufficient. The cached next thresholds must be restored as well, and abstract size must restart from zero in the command-local pricing state. Do not recreate the entire `GasStatus` or force a nonempty stack to zero. The existing entry/exit invariant must remain meaningful.

## Backwards Compatibility

No transaction schema, SDK interface, or Move contract changes are required. Gas charges and budget-dependent success or failure may change after activation, making this a consensus-critical gas-model change. Existing transaction effects must remain reproducible under the protocol versions at which they were produced. Applications must re-estimate gas under the new schedule. The change does not guarantee that every complex PTB becomes executable: transaction-wide instruction charging, resource limits, byte charges, and native costs can still be limiting factors.

## Security Considerations and Evaluation

The principal risk is that aggregating many individually modest commands may increase the amount of execution possible under a fixed gas budget. This is partially intentional but must not enable underpriced validator resource contention. In particular, total CPU work, native work, allocation churn, persistent PTB values and object runtime data, peak memory, and effects size must remain sufficiently constrained. The instruction counter does not by itself bound every possible native or memory cost.

Before activation:

- Verify exact compatibility of gas accounting when the feature is disabled and deterministic replay when enabled.
- Verify that a command reaching an elevated stack-height tier returns to zero current height and the next command starts at its base tier; check equality and crossing behavior at every threshold.
- Verify that two identical isolated stack traces have the same command-local pricing, regardless of their position in the PTB, while instruction tiers and debited gas continue accumulating. Test command-level abstract size reset and cached threshold reset separately.
- Verify that nested calls and native call metering within a command do not receive resets; include error and out-of-gas cases, unmetered execution, non-MoveCall commands, Publish/Upgrade, and automatically inserted commands.
- Verify unchanged transaction-wide byte charging and accounting for resources retained across commands, including large intermediate results, repeated inputs and runtime-loaded objects.
- Benchmark representative multi-protocol workflows and batches against the current model at both internal-gas and final billed-gas levels. Measure validator execution time, peak resident memory and allocation volume in addition to computation gas; cover both modest repeated commands and resource-intensive workloads under the existing total limits.
- Compare worst-case resource consumption at a fixed gas budget. If needed, calibrate a separate transaction-wide resource limit or less aggressive aggregate surcharge rather than restoring sticky stack-height tiers.

No mainnet performance or fee-reduction claim is made pending these measurements. The intended outcome is a gas model which better reflects actual execution structure, preserves sufficient resource protection, and allows PTBs to serve their intended composability role.
