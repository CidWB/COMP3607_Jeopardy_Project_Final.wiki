# Implementation Guide

## Prerequisites

- **Java Development Kit (JDK)**: Version 8 or higher
- **Apache Maven**: Version 3.6 or higher
- **Git**: For cloning the repository

### Verify Installation

```bash
java -version    # Should show Java 8+
mvn -version     # Should show Maven 3.6+
```

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/CidWB/COMP3607_Jeopardy_Project_Final.git
cd COMP3607_Jeopardy_Project_Final
```

### 2. Build the Project

```bash
# Full build with all dependencies and tests
mvn clean install

# Or just compile without running tests
mvn compile
```

### 3. Run the Application

```bash
mvn exec:java -Dexec.mainClass="com.jeopardyProject.GameRunner"
```

### 4. Run Tests

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=CsvFileReaderTest

# Run specific test method
mvn test -Dtest=CsvFileReaderTest#testReadValidCsvFile
```

---

## Project Structure

```
COMP3607_Jeopardy_Project_Final/
├── src/
│   ├── main/
│   │   ├── java/com/jeopardyProject/
│   │   │   ├── GameRunner.java
│   │   │   └── Game/
│   │   │       ├── GameController.java
│   │   │       ├── GameConfig.java
│   │   │       ├── GameView.java
│   │   │       ├── Player.java
│   │   │       ├── PlayerList.java
│   │   │       ├── Question.java
│   │   │       ├── QuestionList.java
│   │   │       ├── Command/
│   │   │       │   ├── Action.java
│   │   │       │   ├── ActionResult.java
│   │   │       │   ├── ActionType.java
│   │   │       │   ├── SelectCategoryAction.java
│   │   │       │   ├── SelectQuestionAction.java
│   │   │       │   └── AnswerQuestionAction.java
│   │   │       ├── State/
│   │   │       │   ├── PlayerState.java
│   │   │       │   ├── StateRegistry.java
│   │   │       │   ├── WaitingState.java
│   │   │       │   ├── SelectCategoryState.java
│   │   │       │   ├── SelectQuestionState.java
│   │   │       │   └── AnswerQuestionState.java
│   │   │       ├── Template/
│   │   │       │   ├── FileReaderTemplate.java
│   │   │       │   ├── CsvFileReader.java
│   │   │       │   ├── JsonFileReader.java
│   │   │       │   └── XmlFileReader.java
│   │   │       └── Logs/
│   │   │           ├── Logger.java
│   │   │           └── GameEventLog.java
│   │   └── resources/
│   │       ├── questions.csv
│   │       ├── questions.json
│   │       └── questions.xml
│   └── test/
│       └── java/com/jeopardyProject/
│           ├── (13 test classes)
├── target/               # Compiled classes and JAR
├── pom.xml              # Maven configuration
├── README.md
└── CLAUDE.md            # Project documentation
```

---

## Question File Formats

The game supports three file formats for loading questions: CSV, JSON, and XML. The format is automatically detected based on file extension.

### Standard Game Board

A complete Jeopardy game board consists of:
- **5 categories**
- **5 values per category**: 100, 200, 300, 400, 500
- **25 total questions**

---

### CSV Format

**File**: `questions.csv`

**Structure**:
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables & Data Types,100,What is the keyword to declare a constant in Java?,const,final,static,immutable,B
Variables & Data Types,200,Which primitive type stores true/false values?,boolean,bit,flag,bool,A
```

**Requirements**:
- Header row required: `Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer`
- Correct answer specified as A, B, C, or D
- Comma-separated values (use quotes for values containing commas)

**Example Entry**:
```csv
OOP Concepts,300,"What principle allows a subclass to provide a specific implementation?",Encapsulation,Polymorphism,Abstraction,Inheritance,B
```

**Parser**: `CsvFileReader` (uses OpenCSV library)

---

### JSON Format

**File**: `questions.json`

**Structure**:
```json
[
  {
    "category": "Variables & Data Types",
    "value": 100,
    "question": "What is the keyword to declare a constant in Java?",
    "optionA": "const",
    "optionB": "final",
    "optionC": "static",
    "optionD": "immutable",
    "correctAnswer": "B"
  },
  {
    "category": "Variables & Data Types",
    "value": 200,
    "question": "Which primitive type stores true/false values?",
    "optionA": "boolean",
    "optionB": "bit",
    "optionC": "flag",
    "optionD": "bool",
    "correctAnswer": "A"
  }
]
```

**Requirements**:
- Root element must be a JSON array
- Each question object must contain all fields
- Value must be a number
- Correct answer specified as "A", "B", "C", or "D"

**Parser**: `JsonFileReader` (uses Gson library)

---

### XML Format

**File**: `questions.xml`

**Structure**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<questions>
    <question>
        <category>Variables &amp; Data Types</category>
        <value>100</value>
        <question>What is the keyword to declare a constant in Java?</question>
        <optionA>const</optionA>
        <optionB>final</optionB>
        <optionC>static</optionC>
        <optionD>immutable</optionD>
        <correctAnswer>B</correctAnswer>
    </question>
    <question>
        <category>Variables &amp; Data Types</category>
        <value>200</value>
        <question>Which primitive type stores true/false values?</question>
        <optionA>boolean</optionA>
        <optionB>bit</optionB>
        <optionC>flag</optionC>
        <optionD>bool</optionD>
        <correctAnswer>A</correctAnswer>
    </question>
</questions>
```

**Requirements**:
- Root element must be `<questions>`
- Each question wrapped in `<question>` element
- All fields required within each question
- Special characters must be escaped (e.g., `&amp;` for &)

**Parser**: `XmlFileReader` (uses Java's built-in XML parser)

---

## Game Configuration

### Specifying Question File

Edit `GameRunner.java` to change the question file:

```java
public class GameRunner {
    public static void main(String[] args) {
        GameController controller = GameController.getInstance();

        // Change file path here
        String questionFile = "src/resources/questions.csv";  // or .json or .xml

        controller.startGame();
        controller.setupGame(questionFile);
        controller.playGame();
        controller.exitGame();
    }
}
```

### Adding Players

Players are configured in `GameConfig.setupGame()`:

```java
// In GameConfig.java
playerList.addPlayer(new Player("Alice", "P1"));
playerList.addPlayer(new Player("Bob", "P2"));
playerList.addPlayer(new Player("Charlie", "P3"));
```

---

## Gameplay Instructions

### Starting the Game

1. Run the application using Maven:
   ```bash
   mvn exec:java -Dexec.mainClass="com.jeopardyProject.GameRunner"
   ```

2. The game will display the available categories and values

### Player Turn Flow

**Step 1: Select Category**
- Current player is prompted to select a category
- Supports partial matching (e.g., "Variables" matches "Variables & Data Types")
- Type `QUIT` to end the game early

**Step 2: Select Question Value**
- Player chooses a value from the available questions in that category
- Must be one of: 100, 200, 300, 400, 500
- Question cannot have been previously answered

**Step 3: Answer Question**
- Question and four options (A, B, C, D) are displayed
- Player enters A, B, C, or D
- Type `QUIT` to end the game early

**Step 4: Scoring**
- **Correct answer**: +value points added to player's score
- **Wrong answer**: -value points deducted from player's score
- If the first player answers incorrectly, other players get attempts in queue order

**Step 5: Next Turn**
- Turn automatically rotates to the next player
- Repeat until all questions are answered or a player types `QUIT`

### Example Interaction

```
========================================
Current Categories and Questions:
========================================
Variables & Data Types: [100, 200, 300, 400, 500]
OOP Concepts: [100, 200, 300, 400, 500]
...

Player Alice's turn!
Enter category: Variables
Available values for 'Variables & Data Types': [100, 200, 300, 400, 500]
Enter value: 100

Question: What is the keyword to declare a constant in Java?
A: const
B: final
C: static
D: immutable

Enter your answer (A, B, C, or D): B

Correct! +100 points
Alice's score: 100
```

---

## Output Files

### LogReport.csv

Generated when the game ends. Contains a timestamped log of all game events.

**Columns**:
- Case ID
- Timestamp
- Player ID
- Event Type (e.g., CATEGORY_SELECTED, ANSWER_CORRECT)
- Category
- Value
- Question
- Answer
- Result
- Score

**Location**: Project root directory

**Example**:
```csv
CaseID,Timestamp,PlayerID,EventType,Category,Value,Question,Answer,Result,Score
CASE_001,2025-01-15 14:32:10,P1,CATEGORY_SELECTED,Variables & Data Types,,,,,0
CASE_001,2025-01-15 14:32:15,P1,QUESTION_SELECTED,Variables & Data Types,100,,,,0
CASE_001,2025-01-15 14:32:20,P1,ANSWER_CORRECT,Variables & Data Types,100,What is...,B,CORRECT,100
```

### TurnReport.txt

Human-readable summary of the game.

**Location**: Project root directory

**Contents**:
- Turn-by-turn summary
- Player actions and results
- Final scores

**Example**:
```
========== JEOPARDY GAME REPORT ==========
Case ID: CASE_001

----- Turn 1 -----
Player: Alice (P1)
Category: Variables & Data Types
Value: 100
Question: What is the keyword to declare a constant in Java?
Answer: B (final)
Result: CORRECT (+100)
Score: 100

========== FINAL SCORES ==========
1. Alice (P1): 500 points
2. Bob (P2): 300 points
3. Charlie (P3): 200 points
```

---

## Dependencies

Managed via Maven (defined in `pom.xml`):

```xml
<dependencies>
    <!-- CSV Parsing -->
    <dependency>
        <groupId>com.opencsv</groupId>
        <artifactId>opencsv</artifactId>
        <version>4.1</version>
    </dependency>

    <!-- JSON Parsing -->
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.10.1</version>
    </dependency>

    <!-- Testing -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

All dependencies are automatically downloaded when running `mvn install`.

---

## Troubleshooting

### Build Fails

**Issue**: `mvn clean install` fails

**Solutions**:
1. Verify Java 8+ is installed: `java -version`
2. Verify Maven is installed: `mvn -version`
3. Clear Maven cache: `mvn clean` then `mvn install`
4. Check internet connection (Maven downloads dependencies)

### File Not Found Error

**Issue**: `FileNotFoundException` when running the game

**Solutions**:
1. Verify question file exists in `src/resources/`
2. Check file path in `GameRunner.java` matches actual file location
3. Ensure file extension matches format (.csv, .json, or .xml)

### Tests Fail

**Issue**: `mvn test` reports failures

**Solutions**:
1. Run with verbose output: `mvn test -X`
2. Run individual test to isolate issue: `mvn test -Dtest=ClassName`
3. Check test resources exist in `src/test/resources/`

---

[← Back to Class Diagram](Class-Diagram) | [Next: Test Summary →](Test-Summary)
