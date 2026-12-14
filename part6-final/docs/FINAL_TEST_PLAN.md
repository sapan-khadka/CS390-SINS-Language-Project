# SINS Final Test Plan

## Complete Feature Programs

| Program | Requirement | Owner | Expected Result | Status |
|---|---|---|---|---|
| `01_arithmetic.sins` | Arithmetic operations | Swopnil | Correct results for `+`, `-`, `*`, and `/` | Passed |
| `02_precedence.sins` | Operator precedence | Swopnil | Multiplication/division before addition/subtraction | Passed |
| `03_variables.sins` | Variables and assignments | Swopnil | Declaration, lookup, and reassignment work | Passed |
| `04_print.sins` | Print statements | Swopnil | Values and expressions print correctly | Passed |
| `05_comparisons.sins` | Comparison operators | Swopnil | Correct Boolean comparison results | Passed |
| `06_if_else.sins` | Conditional statements | Nathaniel | Correct branch executes | Passed |
| `07_while.sins` | While loops | Nathaniel | Loop repeats and terminates correctly | Passed |
| `08_functions.sins` | Functions, parameters and returns | Ian | Function produces the expected return value | Passed |
| `09_scope.sins` | Global and local scope | Ian | Local shadowing does not overwrite the global value | Passed |
| `10_strings.sins` | Strings extension | Ian | Strings, escapes, and concatenation work | Passed |

## Intentional Error Programs

| Program | Error category | Owner | Expected Result | Status |
|---|---|---|---|---|
| `error_invalid_character.sins` | Lexical error | Nathaniel | Clear invalid-character message | Passed |
| `error_invalid_syntax.sins` | Syntax error | Nathaniel | Clear parser error message | Passed |
| `error_undefined_variable.sins` | Runtime error | Ian | Clear undefined-variable message | Passed |
| `error_division_by_zero.sins` | Runtime error | Ian | Clear division-by-zero message | Passed |

## Automated Tests

Run from `part5-functions`:

```bash
python3 -m unittest discover -s tests -p "test_*.py" -v
```

All automated tests must report `OK`.

## Complete Program Testing

Run from `part5-functions`:

```bash
find tests -maxdepth 1 -type f -name '[0-9][0-9]_*.sins' -print | sort |
while IFS= read -r file; do
    echo "===== $file ====="
    python3 run_interpreter.py "$file"
done
```

## Error Testing

Run each error program separately:

```bash
python3 run_interpreter.py tests/error_invalid_character.sins
python3 run_interpreter.py tests/error_invalid_syntax.sins
python3 run_interpreter.py tests/error_undefined_variable.sins
python3 run_interpreter.py tests/error_division_by_zero.sins
```

Each command should display a clear error message. An intentional error result is considered successful when the correct error is detected and explained.

## Final Verification

Before creating the submission ZIP:

- Confirm all ten complete programs exist.
- Confirm all four intentional-error programs exist.
- Confirm all automated tests pass.
- Compare every program’s output with its expected result.
- Update each `Pending` status to `Passed`.
- Confirm the README contains reproducible commands.
- Confirm the report accurately states the final test results.

## Verified Results

The final verification was performed on December 14, 2026,
using Python 3.14.6 on macOS.

- 32 of 32 final-stage automated unit tests passed.
- 10 of 10 complete feature programs executed successfully.
- 4 of 4 intentional error programs produced the expected
  error categories and returned exit status 1.

The complete feature programs returned exit status 0.
Their observed outputs were reviewed manually.

See [Verification Results](../../docs/TEST_RESULTS.md)
for the recorded results and reproduction instructions.

These results cover the supplied tests, not exhaustive
correctness or code coverage.
