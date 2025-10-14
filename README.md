# Math Operations CLI - Python

A command-line calculator application in Python performing basic and advanced mathematical operations. Clean architecture with modular operation files.

## Overview

Simple yet well-structured CLI calculator demonstrating:
- Modular design
- Separation of concerns
- Clean code principles
- Basic arithmetic operations
- Advanced mathematical functions
- User-friendly interface

## Features

- **Basic Operations**: Addition, subtraction, multiplication, division
- **Advanced Operations**: Power, square root, percentage calculations
- **Modular Architecture**: Each operation in separate file
- **Error Handling**: Division by zero, invalid input
- **Interactive CLI**: User-friendly prompts
- **Extensible Design**: Easy to add new operations

## Tech Stack

- **Language**: Python 3.x
- **Dependencies**: None (standard library only)
- **Architecture**: Modular CLI

## Installation

### Prerequisites
- Python 3.6 or higher

### Setup

```bash
# Clone repository
git clone <repository-url>
cd project-vanilla-shell-python_math-operations

# Run application
python3 main.py
```

## Project Structure

```
├── main.py                 # Entry point and menu
├── addition.py             # Addition operation
├── substract.py            # Subtraction operation
├── multiplication.py       # Multiplication operation
├── divide.py               # Division operation
├── advance_addiction.py    # Advanced operations
└── README.md
```

## Usage

### Running the Calculator

```bash
python3 main.py
```

### Operations Available

1. **Addition**: Add two or more numbers
2. **Subtraction**: Subtract numbers
3. **Multiplication**: Multiply numbers
4. **Division**: Divide with zero check
5. **Advanced**: Power, roots, percentage

### Example Session

```
Welcome to Math Operations Calculator!

Select operation:
1. Addition
2. Subtraction  
3. Multiplication
4. Division
5. Advanced Operations
6. Exit

Enter choice: 1
Enter first number: 10
Enter second number: 5
Result: 15
```

## Code Structure

### Addition Module
```python
def add(a, b):
    """Add two numbers"""
    return a + b
```

### Division Module (with error handling)
```python
def divide(a, b):
    """Divide a by b with zero check"""
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

## Features

### Error Handling
- Division by zero protection
- Invalid input validation
- Type checking
- User-friendly error messages

### Extensibility
Add new operations:
1. Create new operation file (e.g., `modulo.py`)
2. Define operation function
3. Import in `main.py`
4. Add menu option

### Best Practices
- Descriptive function names
- Single responsibility principle
- Modular file organization
- Clear documentation
- Error handling

## Development

### Adding New Operations

1. Create `operation_name.py`:
```python
def operation_name(a, b):
    """Operation description"""
    return result
```

2. Update `main.py`:
```python
import operation_name

# Add to menu and call function
```

### Testing

```python
# Test addition
python3 -c "from addition import add; print(add(5, 3))"

# Test division
python3 -c "from divide import divide; print(divide(10, 2))"
```

## Contributing

See CONTRIBUTING.md for guidelines.

## License

MIT License

## Educational Value

This project demonstrates:
- **Modular Design**: Each operation isolated
- **Clean Code**: Readable and maintainable
- **Error Handling**: Robust input validation
- **CLI Development**: User interaction patterns
- **Python Basics**: Functions, imports, control flow

## Future Enhancements

- [ ] Scientific operations (trigonometry, logarithms)
- [ ] Expression parser (evaluate "2 + 3 * 4")
- [ ] History tracking
- [ ] Unit tests
- [ ] Configuration file
- [ ] GUI version

---

**Simple & Clean Mathematical Operations** ➕➖✖️➗

