# BJorne Arithmetic Evaluator

> Arithmetic expression evaluator for shell expressions in the bjorne shell.

## Overview

The BJorne Arithmetic Evaluator is a component of JNode's bjorne shell that parses and evaluates arithmetic expressions in the POSIX shell `$((...))` syntax. It provides integer arithmetic operations commonly used in shell scripts for calculations, comparisons, and value manipulations.

## Key Components

| File | Purpose |
|------|---------|
| `BjorneArithmeticEvaluator.java` | Main evaluator class implementing the arithmetic expression parser and calculator |
| `BjorneParser.java` | Shell parser that invokes the arithmetic evaluator when `$((...))` expressions are encountered |
| `BjorneContext.java` | Shell context providing variable access for the evaluator |

## How It Works

### Expression Syntax

The evaluator supports the following operators with POSIX precedence:

| Precedence | Operators | Description |
|------------|------------|-------------|
| 1 | `++`, `--` | Postfix increment/decrement |
| 2 | `+`, `-` (prefix) | Unary plus/minus |
| 3 | `!`, `~` | Logical NOT, bitwise NOT |
| 4 | `**` | Exponentiation |
| 5 | `*`, `/`, `%` | Multiplication, division, modulo |
| 6 | `+`, `-` (infix) | Addition, subtraction |
| 7 | `<<`, `>>` | Bitwise shift (if supported) |

### Parsing Algorithm

The evaluator uses a **shunting-yard algorithm** with two stacks:

1. **Operator Stack**: Stores operators and their precedence
2. **Value Stack**: Stores operands (numbers or variable references)

```
$(( x + 3 * y ))

Tokens: x, +, 3, *, y
Result: Evaluates to integer value after variable substitution
```

### Variable Resolution

- Variables are resolved through `BjorneContext.variable(name)`
- Undefined variables default to `0`
- Variable values are parsed as `Long`
- Non-integer variable values trigger a syntax error

### Increment/Decrement Operations

The evaluator handles both prefix and postfix `++` and `--`:
- **Postfix**: Returns original value, then modifies variable
- **Prefix**: Modifies variable first, then returns new value
- Applied via `context.setVariable()` to persist changes

### Code Flow

```
BjorneParser encounters $((expr))
  → BjorneParser.parseArithmeticExpression()
    → BjorneArithmeticEvaluator.evaluateExpression(source)
      → evalExpression() with shunting-yard algorithm
        → evalPrimary() handles numbers, variables, parentheses
        → evalOperation() computes binary/unary operations
      → Returns String result
```

## Gotchas

- **Integer-only**: All operations are integer (long) arithmetic; no floating-point
- **Division by zero**: Throws `ShellException` for divide and modulo by zero
- **Variable type**: Variables must contain integer strings; "abc" causes error
- **Overflow**: Uses Java `long` — no overflow detection
- **Exponentiation**: `**` operator uses `Math.pow()` and rounds result
- **No negative literals**: `-5` is parsed as unary minus + number 5

## Related Pages

- [[Shell-Commands]] — Shell command framework and built-ins
- [[Syntax]] — Shell argument parsing and syntax trees
- [[Shell-Syntax]] — MuParser-based command parsing infrastructure