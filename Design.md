# Design Documentation

## Architecture Overview

The Jeopardy game implements a **multi-pattern architecture** that coordinates game state management, player actions, and file I/O operations. The design emphasizes separation of concerns, extensibility, and maintainability through the strategic application of proven design patterns and SOLID principles.

---

## Design Patterns

### 1. Singleton Pattern

**Classes**: `GameController`, `Logger`

#### Justification

- **GameController**: Ensures a single, consistent game state throughout the application lifecycle. Multiple instances would lead to conflicting game states, duplicate player lists, and inconsistent question tracking.
- **Logger**: Provides a centralized logging mechanism accessible from any component without passing logger references through the entire call chain.

#### Implementation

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

#### Benefits

- **Controlled access** to shared resources (game state, log file)
- **Global point of access** without global variables
- **Lazy initialization** - instances created only when needed
- **Thread-safe game state** management

---

### 2. State Pattern

**Package**: `Game/State/`
**Classes**: `PlayerState` (interface), `WaitingState`, `SelectCategoryState`, `SelectQuestionState`, `AnswerQuestionState`

#### Justification

Players progress through distinct phases during their turn, each allowing different actions. The State pattern eliminates complex conditional logic and makes turn transitions explicit and manageable.

#### State Diagram

```
WaitingState
    ↓ (player's turn starts)
SelectCategoryState
    ↓ (category chosen)
SelectQuestionState
    ↓ (value selected)
AnswerQuestionState
    ↓ (answer submitted)
WaitingState (next player's turn)
```

#### Implementation

Each state validates whether specific actions are permissible:

- **WaitingState**: Blocks all actions (player is not active)
- **SelectCategoryState**: Only allows `SelectCategoryAction`
- **SelectQuestionState**: Only allows `SelectQuestionAction`
- **AnswerQuestionState**: Only allows `AnswerQuestionAction`

#### Benefits

- **Eliminates conditional complexity** - no large if/else chains
- **Type-safe transitions** - invalid actions caught at compile time
- **Easy to extend** - new states added without modifying existing code
- **Clear turn flow** - state transitions document game progression

---

### 3. Command Pattern

**Package**: `Game/Command/`
**Interface**: `Action`
**Classes**: `SelectCategoryAction`, `SelectQuestionAction`, `AnswerQuestionAction`

#### Justification

Game actions need to be validated, logged, and potentially undone. The Command pattern encapsulates actions as objects, allowing validation before execution and providing a consistent interface for all player operations.

#### Implementation

```java
public interface Action {
    boolean isValid();      // State validates the action
    ActionResult execute(); // Performs the action
}
```

#### Integration with State Pattern

Commands are validated by the player's current state before execution:

```java
// In GameController
Action action = new SelectCategoryAction(player, category);
if (action.isValid()) {  // Delegates to player's current state
    ActionResult result = action.execute();
    // Process result...
}
```

#### Benefits

- **Encapsulation** - Action logic separated from game controller
- **Validation** - State pattern validates before execution
- **Logging** - Each command execution can be logged uniformly
- **Extensibility** - New commands added without modifying controller
- **Testability** - Commands can be tested in isolation

---

### 4. Template Method Pattern

**Package**: `Game/Template/`
**Abstract Class**: `FileReaderTemplate`
**Concrete Classes**: `CsvFileReader`, `JsonFileReader`, `XmlFileReader`

#### Justification

Question files can be provided in multiple formats (CSV, JSON, XML), but the overall algorithm is the same: open file → parse content → build question list → return questions. The Template Method pattern defines the skeleton algorithm while allowing format-specific parsing implementations.

#### Template Method

```java
public abstract class FileReaderTemplate {
    // Template method - defines the algorithm
    public final QuestionList readFile(String filePath) {
        initFileReader(filePath);
        return buildQuestionList();
    }

    // Primitive operations - overridden by subclasses
    protected abstract void initFileReader(String filePath);
    protected abstract QuestionList buildQuestionList();
}
```

#### Runtime Selection

`GameConfig` selects the appropriate parser based on file extension:

```java
if (filePath.endsWith(".csv")) {
    parser = new CsvFileReader();
} else if (filePath.endsWith(".json")) {
    parser = new JsonFileReader();
} else if (filePath.endsWith(".xml")) {
    parser = new XmlFileReader();
}
```

#### Benefits

- **Code reuse** - Common algorithm defined once
- **Inversion of Control** - Abstract class calls subclass methods
- **Easy to add formats** - New parsers extend template without changing controller
- **Consistent interface** - All parsers return `QuestionList`

---

## SOLID Principles Application

### Single Responsibility Principle (SRP)

**✓ Applied**

- **GameController**: Orchestrates game flow only
- **Logger**: Handles logging exclusively
- **PlayerList**: Manages turn rotation only
- **QuestionList**: Manages question storage and retrieval
- **Each State**: Validates actions for one specific turn phase
- **Each Command**: Executes one specific player action
- **Each FileReader**: Parses one specific file format

**Counter-example avoided**: GameController does NOT handle file parsing, logging implementation, or turn rotation logic - each is delegated to specialized classes.

---

### Open/Closed Principle (OCP)

**✓ Applied**

- **Adding new file formats**: Extend `FileReaderTemplate` without modifying `GameConfig`
- **Adding new states**: Implement `PlayerState` interface without changing existing states
- **Adding new actions**: Implement `Action` interface without modifying `GameController`

**Example**: Supporting a YAML file format requires only:
```java
public class YamlFileReader extends FileReaderTemplate {
    protected void initFileReader(String filePath) { /* YAML parsing */ }
    protected QuestionList buildQuestionList() { /* Build from YAML */ }
}
```

No changes needed to `GameController`, `Player`, or existing file readers.

---

### Liskov Substitution Principle (LSP)

**✓ Applied**

- **All `PlayerState` implementations** can replace the `PlayerState` interface without breaking behavior
- **All `Action` implementations** honor the `Action` contract (`isValid()` + `execute()`)
- **All `FileReaderTemplate` subclasses** return valid `QuestionList` objects

**Example**: `GameController` works with `PlayerState` abstraction:
```java
player.getState().canSelectCategory(player);  // Works for ANY state
```

Each state returns appropriate boolean without breaking the contract.

---

### Interface Segregation Principle (ISP)

**✓ Applied**

- **`PlayerState`**: Only defines methods relevant to state validation (no file I/O, no logging)
- **`Action`**: Only defines validation and execution (no state management)
- **`FileReaderTemplate`**: Only defines file reading operations (no game logic)

**Counter-example avoided**: We don't have a giant `GameComponent` interface forcing classes to implement irrelevant methods.

---

### Dependency Inversion Principle (DIP)

**✓ Applied**

- **GameController depends on abstractions**:
  - `PlayerState` interface (not concrete states)
  - `Action` interface (not concrete commands)
  - `FileReaderTemplate` abstract class (not concrete parsers)

- **High-level modules** (GameController) don't depend on low-level modules (CsvFileReader)
- **Both depend on abstractions** (FileReaderTemplate)

**Example**:
```java
FileReaderTemplate parser;  // Depends on abstraction
if (filePath.endsWith(".csv")) {
    parser = new CsvFileReader();  // Concrete class assigned
}
QuestionList questions = parser.readFile(filePath);  // Uses abstraction
```

---

## Architectural Benefits

1. **Maintainability**: Each class has a single, clear purpose
2. **Extensibility**: New features added through extension, not modification
3. **Testability**: Components can be tested in isolation with mocks
4. **Readability**: Design patterns provide familiar structure
5. **Flexibility**: File formats, states, and actions are pluggable

---

## Design Trade-offs

### Complexity vs. Flexibility

**Trade-off**: Pattern-based design introduces more classes and abstraction layers.

**Justification**: The increased initial complexity enables easier long-term maintenance and feature additions. For a single-player, CSV-only game, this architecture would be over-engineered. For a multi-format, multiplayer game with potential extensions, it provides necessary flexibility.

### Performance vs. Maintainability

**Trade-off**: Singleton lazy initialization and pattern indirection add minimal overhead.

**Justification**: For a turn-based game with human input, performance impact is negligible (microseconds). The maintainability gains far outweigh the trivial performance cost.

---

[← Back to Home](Home) | [Next: Class Diagram →](Class-Diagram)
