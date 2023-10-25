## Arbitrary Asset Transfer

* Name: `arbitrary_asset_transfer`
* Severity: 🔴 High

### Description

Checks for functions that transfer native assets to an arbitrary address without access restriction.

### Exploit Scenario

TODO

### Recommendation

TODO

## Arbitrary Code Execution

* Name: `arbitrary_code_execution`
* Severity: 🔴 High

### Description

Checks for functions that make use of the `LDC` assembly instruction without access restriction.

### Exploit Scenario

TODO

### Recommendation

TODO

## Boolean Comparison

* Name: `boolean_comparison`
* Severity: 🟢 Low

### Description

Checks if an expression contains a comparison with a boolean literal, which is unnecessary.

### Exploit Scenario

TODO

### Recommendation

TODO

## Discarded Assignment

* Name: `discarded_assignment`
* Severity: 🔴 High

### Description

Checks for variables that are assigned to without being utilized.

### Exploit Scenario

TODO

### Recommendation

TODO

## Division Before Multiplication

* Name: `division_before_multiplication`
* Severity: 🟢 Low

### Description

Checks for division operations before multiplications, which can result in value truncation.

### Exploit Scenario

TODO

### Recommendation

TODO

## Explicit Return Statement

* Name: `explicit_return_statement`
* Severity: 🟢 Low

### Description

Checks for functions that end with explicit `return` statements, which is unnecessary.

### Exploit Scenario

TODO

### Recommendation

TODO

## External Call In Loop

* Name: `external_call_in_loop`
* Severity: 🟡 Medium

### Description

Checks if any functions contain any loops which performs calls to external functions.

### Exploit Scenario

TODO

### Recommendation

TODO

## Inline Assembly Usage

* Name: `inline_assembly_usage`
* Severity: 🟡 Medium

### Description

Checks functions for inline assembly usage.

### Exploit Scenario

TODO

### Recommendation

TODO

## Large Literal

* Name: `large_literal`
* Severity: 🟢 Low

### Description

Checks for expressions that contain large literal values, which may be difficult to read or interpreted incorrectly.

### Exploit Scenario

TODO

### Recommendation

TODO

## Magic Number

* Name: `magic_number`
* Severity: 🟢 Low

### Description

Checks for expressions that contain irregular numerical constants that can be introduced as named constants.

### Exploit Scenario

TODO

### Recommendation

TODO

## Missing Logs

* Name: `missing_logs`
* Severity: 🟡 Medium

### Description

Checks for publicly-accessible functions that make changes to storage variables without emitting logs.

### Exploit Scenario

TODO

### Recommendation

TODO

## Msg Amount In Loop

* Name: `msg_amount_in_loop`
* Severity: 🟡 Medium

### Description

Checks for calls to `std::context::msg_amount()` or `std::registers::balance()` inside a while loop. In most cases, the result of the call should be stored in a local variable and decremented over each loop iteration.

### Exploit Scenario

TODO

### Recommendation

TODO

## Non Zero Identity Validation

* Name: `non_zero_identity_validation`
* Severity: 🟢 Low

### Description

Checks to see if functions containing `Identity`, `Address` and `ContractId` parameters are checked for a zero value.

### Exploit Scenario

TODO

### Recommendation

TODO

## Potential Infinite Loop

* Name: `potential_infinite_loop`
* Severity: 🔴 High

### Description

Checks for potentially infinite loops.

### Exploit Scenario

TODO

### Recommendation

TODO

## Redundant Comparison

* Name: `redundant_comparison`
* Severity: 🟡 Medium

### Description

Checks for functions that make redundant comparisons.

### Exploit Scenario

TODO

### Recommendation

TODO

## Redundant Storage Access

* Name: `redundant_storage_access`
* Severity: 🟡 Medium

### Description

Checks for redundant calls to `storage.x.read()` and `storage.x.write(x)`.

### Exploit Scenario

TODO

### Recommendation

TODO

## Storage Field Mutability

* Name: `storage_field_mutability`
* Severity: 🟢 Low

### Description

Checks for any storage fields that can be refactored into constants or configurable fields.

### Exploit Scenario

TODO

### Recommendation

TODO

## Storage Not Updated

* Name: `storage_not_updated`
* Severity: 🔴 High

### Description

Checks for local variables that are read from storage, then modified without being written back to storage.

### Exploit Scenario

TODO

### Recommendation

TODO

## Storage Read In Loop Condition

* Name: `storage_read_in_loop_condition`
* Severity: 🟢 Low

### Description

Checks for loops that contain a storage read in their condition, which can increase gas costs for each iteration.

### Exploit Scenario

TODO

### Recommendation

TODO

## Strict Equality

* Name: `strict_equality`
* Severity: 🔴 High

### Description

Checks for the use of strict equalities, which can be manipulated by an attacker.

### Exploit Scenario

TODO

### Recommendation

TODO

## Unchecked Call Payload

* Name: `unchecked_call_payload`
* Severity: 🟢 Low

### Description

Checks for functions that supply a `raw_ptr` argument to the `CALL` assembly instruction, or a `Bytes` argument without checking its length.

### Exploit Scenario

TODO

### Recommendation

TODO

## Unprotected Initialization

* Name: `unprotected_initialization`
* Severity: 🔴 High

### Description

Checks for initializer functions that can be called without requirements.

### Exploit Scenario

TODO

### Recommendation

TODO

## Unprotected Storage Variable

* Name: `unprotected_storage_variable`
* Severity: 🔴 High

### Description

Checks for functions that make changes to storage variables without access restriction.

### Exploit Scenario

TODO

### Recommendation

TODO

## Unsafe Timestamp Usage

* Name: `unsafe_timestamp_usage`
* Severity: 🟡 Medium

### Description

Checks for dependence on `std::block::timestamp` or `std::block::timestamp_of_block`, which can be manipulated by an attacker.

### Exploit Scenario

TODO

### Recommendation

TODO

## Unused Import

* Name: `unused_import`
* Severity: 🟢 Low

### Description

Checks for imported symbols that are not used.

### Exploit Scenario

TODO

### Recommendation

TODO

## Weak Prng

* Name: `weak_prng`
* Severity: 🟡 Medium

### Description

Checks for weak PRNG due to a modulo operation on a block timestamp.

### Exploit Scenario

TODO

### Recommendation

TODO
