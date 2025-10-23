# Quiz Game

## 📋 Exercise Description

This is the first exercise from Gophercises, aimed at building a command-line quiz application.

## 🎯 Key Learning Points

- CSV file reading
- Standard input/output handling
- Timer usage
- Basic data structure operations

## 🛠️ Feature Requirements

### Part 1: Basic Version

- [ ] Read quiz questions from CSV file
- [ ] Display questions in command line and accept user answers
- [ ] Calculate and display the number of correct answers
- [ ] Support custom CSV file path (using flag)

### Part 2: Advanced Version

- [ ] Add timer functionality
- [ ] Automatically end quiz when time expires
- [ ] Support custom time limit (using flag)
- [ ] Improve user experience

## 📥 CSV Format Example

```csv
5+5,10
7+3,10
1+1,2
8+3,11
```

Format: `question,answer`

## 🚀 Usage

### Compile and Run

```bash
# Initialize module (first time only)
go mod init gophercises/0x01-quiz-game

# Build
go build .

# Run (with default settings)
./0x01-quiz-game

# Run (with custom CSV file)
./0x01-quiz-game -csv=my_problems.csv

# Run (with custom time limit: 30 seconds)
./0x01-quiz-game -limit=30
```

### Direct Execution

```bash
go run quiz.go
go run quiz.go -csv=problems.csv -limit=30
```

## 📝 Implementation Notes

### Current Status

- [x] Set up basic project structure
- [ ] Implement CSV reading functionality
- [ ] Implement quiz logic
- [ ] Add timer functionality

### Technical Points

- Use `flag` package for command-line arguments
- Use `encoding/csv` package for reading CSV files
- Use `time` package for timer implementation
- Use `fmt` and `bufio` for input/output handling

## 🔗 Related Resources

- [Go flag package documentation](https://pkg.go.dev/flag)
- [Go encoding/csv package documentation](https://pkg.go.dev/encoding/csv)
- [Go time package documentation](https://pkg.go.dev/time)

