# SINS Programming Language

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Language](https://img.shields.io/badge/Language-Custom%20Interpreted-purple)
![Unit Tests](https://img.shields.io/badge/Unit%20Tests-32%20Passed-brightgreen)
![Feature Tests](https://img.shields.io/badge/Feature%20Tests-10%2F10-brightgreen)
![Error Tests](https://img.shields.io/badge/Error%20Tests-4%2F4-brightgreen)
![Status](https://img.shields.io/badge/Status-Academic%20Project-orange)

A custom interpreted programming language designed and
implemented in Python, featuring lexical analysis,
recursive-descent parsing, abstract syntax trees,
runtime interpretation, functions, variable scope,
and string manipulation.

Developed collaboratively as a CS390 Programming
Languages project.

## Project Overview

SINS demonstrates the complete development lifecycle
of a small programming language, from formal language
specification to an executable interpreter.

The project explores:

- Programming language design
- Formal grammar and syntax
- Lexical analysis and tokenization
- Parsing and abstract syntax trees
- Runtime interpretation
- Environment and scope management
- Error detection and reporting
- Collaborative software engineering
- System integration and verification

## Language Features

| Feature | Supported |
|---|---|
| Variable declarations and assignments | Yes |
| Arithmetic expressions | Yes |
| Operator precedence | Yes |
| Comparison operators | Yes |
| Print statements | Yes |
| If/else statements | Yes |
| While loops | Yes |
| User-defined functions | Yes |
| Function parameters and return values | Yes |
| Global and local scope | Yes |
| Variable shadowing | Yes |
| String concatenation | Yes |
| String escape sequences | Yes |
| Lexical error handling | Yes |
| Syntax error handling | Yes |
| Runtime error handling | Yes |

## System Architecture

```mermaid
flowchart TD
    A[SINS Source Code] --> B[Lexical Analyzer]
    B --> C[Token Stream]
    C --> D[Parser]
    D --> E[Abstract Syntax Tree]
    E --> F[Interpreter]
    F <--> G[Runtime Environment]
    F --> H[Program Output]
    B --> I[Error Reporting]
    D --> I
    F --> I
```

The lexer converts source code into tokens.
The parser organizes tokens into an abstract syntax
tree. The interpreter evaluates the tree using a
runtime environment that manages variables,
functions, and scope.

## Language Syntax

### Keywords

    let
    print
    if
    else
    while
    func
    return

### Arithmetic Operators

    +  -  *  /

### Comparison Operators

    ==  !=  <  >  <=  >=

### Assignment Operator

    =

## Example Programs

### Arithmetic and Operator Precedence

```text
let a = 10;
let b = 3;

print(a + b);
print(2 + 3 * 4);
print((2 + 3) * 4);
```

Output:

```text
13
14
20
```

### Conditional Execution

```text
let score = 85;

if (score >= 70) {
    print(1);
} else {
    print(0);
}
```

Output:

```text
1
```

### While Loop

```text
let count = 1;

while (count <= 5) {
    print(count);
    count = count + 1;
}
```

Output:

```text
1
2
3
4
5
```

### Functions

```text
func factorial(input) {
    let x = input - 1;

    while (x > 0) {
        input = input * x;
        x = x - 1;
    }

    return input;
}

print(factorial(10));
```

Output:

```text
3628800
```

### Variable Scope

```text
let x = 'I will not be printed';

func local() {
    x = 'I am a global variable';
    let x = 'I am a local variable';
    print(x);
}

local();
print(x);
```

Output:

```text
I am a local variable
I am a global variable
```

## Project Structure

```text
CS390-SINS-Language-Project/
├── docs/
├── part2-lexer/
├── part3-parser/
├── part4-interpreter/
├── part5-functions/
│   ├── docs/
│   ├── src/
│   ├── tests/
│   ├── run_interpreter.py
│   └── run_parser.py
├── part6-final/
└── README.md
```

## Development Lifecycle

| Phase | Objective |
|---|---|
| Part 1 | Language design and formal specification |
| Part 2 | Lexer and tokenization |
| Part 3 | Parser and abstract syntax tree |
| Part 4 | Interpreter and runtime evaluation |
| Part 5 | Functions, scope, and string extensions |
| Part 6 | System integration, testing, and documentation |

## Getting Started

### Requirements

- Python 3
- Tested with Python 3.14.6
- Git

### Clone the Repository

```bash
git clone https://github.com/sapan-khadka/CS390-SINS-Language-Project.git

cd CS390-SINS-Language-Project/part5-functions
```

### Run the Interpreter

```bash
python3 run_interpreter.py tests/08_functions.sins
```

### Run the Parser

```bash
python3 run_parser.py tests/02_precedence.sins
```

### Run Automated Unit Tests

From the part5-functions directory:

```bash
python3 -m unittest discover -s tests -p "test_*.py" -v
```

## Testing and Verification

| Verification Category | Result |
|---|---:|
| Final-stage automated unit tests | 32/32 passed |
| Feature demonstration programs | 10/10 passed |
| Intentional error programs | 4/4 passed |

Earlier development stages also recorded 12 passing
parser tests and 19 passing interpreter tests.

The final feature programs demonstrated arithmetic,
precedence, variables, printing, comparisons,
conditional execution, loops, functions, scope,
and strings.

Intentional error programs verified detection of:

- Division by zero
- Invalid characters
- Missing semicolons
- Undefined variables

See [Feature Verification Results](docs/TEST_RESULTS.md)
for observed outputs and reproduction instructions.

## Project Leadership and Management

### Sapan Khadka — Project Lead & System Integration Coordinator

Led and coordinated a four-member development team
through the design, implementation, integration,
verification, and documentation of the SINS
programming language.

Leadership and technical responsibilities included:

- Project planning and development coordination
- Task delegation and milestone management
- GitHub repository administration
- Branching and pull request coordination
- Language design and syntax specifications
- UML modeling and technical documentation
- Scope-related implementation and review
- Integration conflict resolution
- Coordination of lexer, parser, and interpreter integration
- Final test suite organization
- Technical report and deliverable preparation
- Recorded demonstration coordination

The project combined technical development with
collaborative engineering leadership and structured
software development practices.

## Development Team

| Team Member | Primary Contributions |
|---|---|
| Sapan Khadka | Project leadership, integration, language design, scope, and documentation |
| Swopnil Dahal | Lexer, parser, expressions, and abstract syntax trees |
| Nathaniel Kirkpatrick | Interpreter, control flow, runtime environment, and error handling |
| Ian Hemingway | Functions, scope, strings, and language grammar |

The SINS programming language is a collaborative
achievement. All team members contributed to its
development and completion.

## Technical Skills Demonstrated

- Python programming
- Interpreter development
- Programming language design
- Formal grammars and EBNF
- Lexical analysis
- Recursive-descent parsing
- Abstract syntax trees
- Runtime environment management
- Automated unit testing
- Software architecture
- Git and GitHub workflows
- Technical leadership
- Collaborative development

## Limitations and Future Improvements

SINS is an educational programming language prototype,
not a production-grade programming language.

Potential future improvements include:

- Expanded language type system
- Arrays and additional data structures
- Improved diagnostic messages
- Interactive REPL
- Additional automated regression tests
- Syntax highlighting and editor integration
- Performance benchmarking

The current verification results demonstrate the tested
features but do not establish exhaustive correctness
or complete code coverage.

## Academic Context and AI Disclosure

Developed as a collaborative academic project for
CS390 Programming Languages.

The original project documentation and AI disclosure
are preserved.

See [AI Use Statement](docs/AI-use-statement.md).
