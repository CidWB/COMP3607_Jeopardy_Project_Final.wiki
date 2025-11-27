# AI Usage Tracking

This page documents all instances of AI assistance used throughout the COMP3607 Jeopardy Project. In the interest of academic integrity and transparency, we provide a comprehensive record of how AI tools contributed to design decisions, code implementation, and documentation.

---

## Overview

**AI Tools Used:**
- Large Language Model AI assistants (ChatGPT/Claude)
- Purpose: Design guidance, code generation assistance, documentation writing, and problem-solving

**Scope of AI Assistance:**
- Initial architecture and design pattern recommendations
- Specific code implementations (question grid display, exception handling)
- Documentation generation (JavaDoc comments, README.md, wiki pages)
- Reference material identification

**Human Oversight:**
- All AI-generated code was reviewed, tested, and integrated manually
- Design decisions were validated against course requirements
- Code was extensively tested with JUnit 5 test suite (13 test classes)
- Documentation was customized to match project specifics

---

## Initial Design Guidance

When planning the architecture for the Jeopardy simulation, AI was consulted for general guidance on applicable design patterns. The following response informed our initial design decisions:

### AI Prompt
> "What design patterns should I use for designing a Jeopardy simulation in Java?"

### AI Response Summary

**Goal:**
Simulate a Jeopardy-style quiz game where:
- There are categories and questions with monetary values
- A host runs the game
- Players choose questions, buzz in, answer, and score points
- The game flow proceeds through rounds

**Recommended Design Patterns:**

#### 1. Singleton Pattern
- **Use for:** Game controller or configuration manager
- **Rationale:** Only one instance of the main GameEngine or GameController should manage the overall state
- **Implementation:** Prevents inconsistent game states and ensures only one active game session

```java
public class GameController {
    private static GameController instance;
    private GameController() {}
    public static GameController getInstance() {
        if (instance == null) {
            instance = new GameController();
        }
        return instance;
    }
}
```

#### 2. Factory Method / Abstract Factory Pattern
- **Use for:** Creating questions, categories, and rounds
- **Rationale:** Jeopardy has structured but varied content — different categories and question types
- **Implementation:** QuestionFactory handles creation of Question objects

```java
public abstract class QuestionFactory {
    public abstract Question createQuestion(String category, int value);
}
```

#### 3. Strategy Pattern
- **Use for:** Player behavior or scoring logic
- **Rationale:** Different player types (human vs AI) with different decision strategies

```java
public interface AnswerStrategy {
    boolean answerQuestion(Question q);
}

public class HumanPlayerStrategy implements AnswerStrategy { ... }
public class AIPlayerStrategy implements AnswerStrategy { ... }
```

#### 4. Observer Pattern
- **Use for:** UI updates or event broadcasting
- **Rationale:** Game state changes need to notify multiple observers (GUI, scoreboard, logs)

```java
public interface Observer {
    void update(GameEvent e);
}
public interface Subject {
    void attach(Observer o);
    void detach(Observer o);
    void notifyObservers(GameEvent e);
}
```

#### 5. Command Pattern
- **Use for:** Handling user actions like "Select Question", "Buzz In", "Answer", "Pass"
- **Rationale:** Encapsulates actions as objects for easy recording, replay, and undo

```java
public interface Command {
    void execute();
}
public class BuzzInCommand implements Command { ... }
public class SelectQuestionCommand implements Command { ... }
```

#### 6. State Pattern
- **Use for:** Managing game phases
- **Rationale:** Game transitions through distinct states (WaitingForPlayerState, QuestionSelectedState, AnsweringState, etc.)

```java
public interface GameState {
    void handleInput(GameController context, GameEvent event);
}
```

#### 7. Template Method Pattern
- **Use for:** Defining a game round sequence
- **Rationale:** Each round follows a similar flow but with customizations

```java
public abstract class GameRound {
    public final void playRound() {
        showBoard();
        while (hasQuestions()) {
            handleQuestion();
        }
        summarizeRound();
    }
}
```

#### 8. Composite Pattern
- **Use for:** Representing the category–question hierarchy
- **Rationale:** Jeopardy board is composed of categories containing questions

```java
public interface GameComponent {
    void display();
}

public class Category implements GameComponent {
    private List<Question> questions;
    public void display() { ... }
}
```

#### 9. Decorator Pattern
- **Use for:** Adding extra features to questions or players
- **Rationale:** "Daily Double" questions could be decorated versions of regular questions

```java
public class DailyDoubleQuestion extends QuestionDecorator {
    @Override
    public void ask() {
        super.ask();
        System.out.println("It's a Daily Double!");
    }
}
```

### Design Pattern Summary Table

| Pattern | Role in Jeopardy Simulation |
|---------|----------------------------|
| Singleton | Ensure one game controller / engine |
| Factory / Abstract Factory | Create questions, categories, and rounds |
| Strategy | Vary player or scoring behavior |
| Observer | Notify UI or scoreboard of game events |
| Command | Encapsulate player actions (buzz, answer, etc.) |
| State | Manage transitions between game phases |
| Template Method | Define round flow structure |
| Composite | Represent categories and questions hierarchy |
| Decorator | Extend behavior (Daily Double, Final Jeopardy) |

**Note:** The final implementation used **Singleton, State, Command, and Template Method** patterns as the core architecture. Other patterns were considered but not implemented due to project scope constraints.

---

## Specific Code Contributions

### 1. Question Grid Display Implementation

#### AI Prompt
> "Please help me write code to print all questions in the QuestionList.java file to the console. I want some way to visually indicate that a Question object has been answered."

#### AI-Generated Code

```java
public void printQuestionGrid(){
    int[] categoryWidths = formatGrid();
    StringBuilder fmt = new StringBuilder();
    for (int width : categoryWidths) {
        fmt.append("| %-").append(width).append("s ");
    }
    fmt.append("|\n");
    String format = fmt.toString();

    System.out.printf(format, categories.toArray());

    StringBuilder sep = new StringBuilder();
    for (int width : categoryWidths) {
        sep.append("+");
        for (int i = 0; i < width + 2; i++) sep.append("-");
    }
    sep.append("+");
    System.out.println(sep.toString());

    for (Integer v : valueSet) {
        Object[] row = new Object[categories.size()];
        for (int i = 0; i < categories.size(); i++) {
            Map<Integer, Question> map = grid.get(categories.get(i));
            String cell = "";
            if (map != null && map.containsKey(v)) {
                Question q = map.get(v);
                if(q.getIsAnswered())
                    cell = "X";
                else
                    cell = String.valueOf(q.getValue());
            }
            row[i] = cell;
        }
        System.out.printf(format, row);
    }
}
```

#### Usage in Project
- **File:** `src/main/java/com/jeopardyProject/Game/QuestionList.java`
- **Purpose:** Display game board in console with answered questions marked as "X"
- **Modifications:** Code was reviewed, tested, and integrated with existing `formatGrid()` method
- **Testing:** Verified through manual testing and integration tests

---

### 2. Exception Handling for XML Parser

#### AI Prompt
> "Please write code to handle the exception in initFileReader()"

#### AI-Generated Code

```java
try {
    this.dBuilder = DocumentBuilderFactory.newInstance().newDocumentBuilder();
    this.doc = dBuilder.parse(xmlFile);
} catch (javax.xml.parsers.ParserConfigurationException | org.xml.sax.SAXException | java.io.IOException e) {
    throw new RuntimeException("Failed to initialize XML parser for file: " + this.xmlFile.getPath(), e);
}
```

#### Usage in Project
- **File:** `src/main/java/com/jeopardyProject/Game/Template/XmlFileReader.java`
- **Purpose:** Handle multiple exception types when parsing XML files
- **Modifications:** Multi-catch syntax was adopted for cleaner exception handling
- **Testing:** Verified with `XmlFileReaderTest.java` (test cases for malformed XML, missing files)

---

### 3. JavaDoc Documentation Generation

#### AI Prompt
> "Look at the existing code and insert JavaDocs for each function and class"

#### AI-Generated JavaDoc Example

```java
/**
 * Abstract base class implementing the Template Method pattern for question file parsing.
 * <p>
 * This class defines the skeleton algorithm for reading question files:
 * <ol>
 *   <li>Validate file exists</li>
 *   <li>Parse questions using format-specific logic (delegated to subclasses)</li>
 * </ol>
 * Subclasses implement {@link #parseQuestions()} to handle format-specific parsing
 * for CSV, JSON, and XML files.
 * <p>
 * Concrete Implementations:
 * <ul>
 *   <li>{@link CsvFileReader} - Parses CSV files using OpenCSV library</li>
 *   <li>{@link JsonFileReader} - Parses JSON files using Gson library</li>
 *   <li>{@link XmlFileReader} - Parses XML files using Java DOM parser</li>
 * </ul>
 *
 * @see QuestionList
 * @author COMP3607 Jeopardy Project Team
 * @version 1.0
 */
```

#### Usage in Project
- **Scope:** All classes and methods in `src/main/java/com/jeopardyProject/`
- **Purpose:** Generate comprehensive JavaDoc comments following Oracle conventions
- **Modifications:**
  - Customized to match project-specific terminology
  - Added cross-references with `@see` tags
  - Included `@author` and `@version` tags consistently
  - Enhanced with HTML formatting (`<p>`, `<ul>`, `<ol>`, `<b>`)
- **Output:** Complete JavaDoc documentation viewable via `mvn javadoc:javadoc`

---

## Documentation Assistance

### README.md
- **AI Contribution:** Initial structure and content generation
- **Sections Created:** Features, Quick Start, How to Play, Question Files, Output
- **Human Modifications:** Customized to match actual project structure and commands
- **Status:** Enhanced by Claude Code for improved clarity and organization

### Wiki Pages

#### Design.md
- **AI Contribution:** SOLID principles section with code examples
- **Content:** Detailed explanations of SRP, OCP, LSP, ISP, DIP with real project code
- **Enhancements:** Added "How SOLID Enables Design Patterns" bridging section
- **Status:** Recently enhanced with 400+ lines of detailed examples and diagrams

#### Implementation.md
- **AI Contribution:** Setup instructions, file format specifications
- **Sections:** Prerequisites, installation steps, usage examples
- **Human Modifications:** Verified all commands work correctly

#### Test-Summary.md
- **AI Contribution:** Test suite documentation structure
- **Content:** Overview of 13 test classes, test results, coverage information
- **Human Modifications:** Updated with actual test results and specific test cases

#### Class-Diagram.md
- **AI Contribution:** PlantUML diagram generation assistance
- **Content:** Visual representation of class relationships and design patterns
- **Human Modifications:** Refined for accuracy and clarity

### JavaDoc Comments Throughout Codebase
- **AI Contribution:** Generated JavaDoc comments for all public classes, methods, and fields
- **Format:** Followed Oracle JavaDoc conventions with HTML tags
- **Coverage:**
  - `Game/` package (GameController, GameView, Player, etc.)
  - `Game/Command/` package (Action interface, all command implementations)
  - `Game/State/` package (PlayerState interface, all state implementations)
  - `Game/Template/` package (FileReaderTemplate, all file readers)
  - `Game/Logs/` package (Logger, GameEventLog)
- **Human Modifications:** Reviewed for accuracy, added project-specific details

---

## Validation & Testing

### Testing Approach
All AI-generated code underwent rigorous validation:

1. **Unit Testing**
   - 13 JUnit 5 test classes created
   - Total test coverage includes:
     - `GameControllerTest.java` - Singleton pattern validation
     - `CsvFileReaderTest.java` - 17 test cases for CSV parsing
     - `JsonFileReaderTest.java` - JSON parsing validation
     - `XmlFileReaderTest.java` - XML parsing validation
     - State pattern tests (4 test classes)
     - Command pattern tests (3 test classes)
     - Integration tests

2. **Manual Testing**
   - Question grid display verified visually
   - Game flow tested with multiple file formats
   - Exception handling tested with invalid files
   - All commands executed to verify README accuracy

3. **Code Review**
   - All AI-generated code reviewed for:
     - Correctness and efficiency
     - Adherence to project coding standards
     - Integration with existing architecture
     - Security vulnerabilities

4. **Documentation Verification**
   - JavaDoc generation tested: `mvn javadoc:javadoc`
   - All wiki links verified functional
   - Code examples in documentation tested for compilation

### Test Results
- **All 13 test classes pass successfully**
- **Code compiles without errors:** `mvn clean install`
- **Application runs correctly:** `mvn exec:java`
- **JavaDoc generates without warnings**

---

## Human Contributions & Understanding

### What AI Did NOT Do
- **Architecture Design:** Final pattern selection and class structure were human decisions
- **Algorithm Design:** Game logic, turn rotation, scoring rules were designed by team
- **Test Case Design:** All test cases and expected behaviors were defined by team
- **Integration:** All code integration and refactoring performed by team
- **Debugging:** All bugs identified and fixed by team
- **Requirements Analysis:** Project requirements interpreted by team

### What Humans Controlled
- **Design Decisions:** Which patterns to implement, how to structure classes
- **Code Quality:** Refactoring, optimization, style consistency
- **Testing Strategy:** What to test, how to test, test coverage goals
- **Documentation Accuracy:** Ensuring documentation matches implementation
- **Academic Compliance:** Following COMP3607 course requirements

### Learning Outcomes
- **Design Patterns:** Deep understanding of Singleton, State, Command, Template Method
- **SOLID Principles:** Practical application of all five principles
- **Java Best Practices:** JavaDoc, exception handling, interface design
- **Testing:** JUnit 5 testing methodology
- **Software Architecture:** Multi-pattern system integration

---

## Academic Integrity Statement

### Appropriate Use of AI
This project used AI assistance as a **learning tool and productivity enhancer**, not as a substitute for understanding:

1. **AI as Teacher:** AI provided explanations and examples that helped us understand design patterns and best practices
2. **AI as Assistant:** AI accelerated documentation and boilerplate code generation
3. **Human Validation:** Every AI contribution was reviewed, understood, tested, and often modified
4. **Original Work:** Core architecture, game logic, and design decisions are original team work
5. **Transparency:** This document provides complete disclosure of AI usage

### Compliance with Course Guidelines
- All AI usage conforms to COMP3607 academic integrity policies
- No AI-generated code was used without understanding its functionality
- All code is explained and justified in documentation and design decisions
- Team members can explain every aspect of the implementation
- AI was used as a reference tool, similar to StackOverflow or textbooks

### Declaration
We, the COMP3607 Jeopardy Project Team, certify that:
- We understand all code in this project, whether AI-assisted or not
- We can explain the design patterns, SOLID principles, and architecture decisions
- We have tested and validated all functionality
- This documentation provides an accurate and complete record of AI assistance
- The final implementation reflects our learning and understanding of OOP concepts

---

[← Back to Demo Video](Demo-Video) | [Back to Home](Home)
