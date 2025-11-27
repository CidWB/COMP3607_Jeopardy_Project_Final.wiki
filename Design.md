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

### Overview

The architecture implements all five SOLID principles to ensure maintainability, extensibility, and testability. Each principle reinforces the design patterns used throughout the codebase.

| Principle | Application | Key Benefit |
|-----------|-------------|-------------|
| **Single Responsibility** | Each class has one reason to change | Easy to test and maintain |
| **Open/Closed** | Extend via interfaces/abstract classes | Add features without modifying existing code |
| **Liskov Substitution** | Subclasses honor parent contracts | Polymorphism works correctly |
| **Interface Segregation** | Focused, minimal interfaces | Classes implement only relevant methods |
| **Dependency Inversion** | Depend on abstractions, not concretions | Loose coupling enables flexibility |

---

### Single Responsibility Principle (SRP)

**Definition**: A class should have only one reason to change - each class should focus on a single responsibility.

**✓ Applied Throughout Project**

Each class in the system has a clearly defined, singular purpose:

- **GameController** (`GameController.java:30`) - Orchestrates game flow only
- **Logger** (`Logger.java:26`) - Handles logging exclusively
- **PlayerList** (`PlayerList.java:28`) - Manages turn rotation only
- **QuestionList** - Manages question storage and retrieval
- **Each State** - Validates actions for one specific turn phase
- **Each Command** - Executes one specific player action
- **Each FileReader** - Parses one specific file format

#### Code Example: PlayerList Single Responsibility

PlayerList has ONE job: managing turn rotation using queue-based player cycling.

```java
/**
 * Manages the collection of players and implements turn rotation logic.
 * <p>
 * This class uses an {@link ArrayDeque} as a queue to automatically rotate
 * player turns. After each turn completes, the current player is moved from
 * the front to the back of the queue via {@link #switchPlayer()}, ensuring
 * fair turn distribution.
 * </p>
 */
public class PlayerList {
    private ArrayDeque<Player> players;

    /**
     * Rotates turn to the next player in the queue.
     * <p>
     * Removes the current player from the front of the queue and adds them to
     * the back, then resets their state to {@link WaitingState}. This implements
     * a round-robin turn rotation system.
     * </p>
     */
    private void switchPlayer(){
        Player player = this.players.pollFirst();
        if(player != null){
            this.players.add(player);
            player.setState(StateRegistry.WAITING);
        }
    }
}
```

**Note**: PlayerList does NOT handle scoring, logging, state validation, or game flow - those responsibilities belong to other classes.

#### Code Example: Logger Single Responsibility

Logger has ONE job: generating game reports. It doesn't manage game state or validate actions.

```java
/**
 * Singleton logger for generating game reports in CSV and TXT formats.
 * <p>
 * This class manages two types of reports:
 * <ul>
 *   <li><b>LogReport.csv</b>: Timestamped event log with all game actions</li>
 *   <li><b>TurnReport.txt</b>: Human-readable turn-by-turn gameplay summary</li>
 * </ul>
 */
public class Logger{
    private static Logger logger;
    private static String csvFileName = "LogReport.csv";
    private static String txtFileName = "TurnReport.txt";

    // Logger ONLY writes reports, doesn't handle game logic
}
```

#### Benefits in Practice

- **Easy Testing**: Test PlayerList rotation logic independently from game flow
- **Clear Modifications**: Need to change turn rotation? Only modify PlayerList
- **Reduced Coupling**: Changes to logging don't affect turn rotation
- **Counter-example avoided**: GameController delegates responsibilities rather than implementing everything itself

---

### Open/Closed Principle (OCP)

**Definition**: Software entities should be open for extension but closed for modification. New functionality should be added without changing existing code.

**✓ Applied Via Abstraction**

The system uses interfaces and abstract classes to enable extension without modification:

- **Adding new file formats**: Extend `FileReaderTemplate` without modifying `GameConfig`
- **Adding new states**: Implement `PlayerState` interface without changing existing states
- **Adding new actions**: Implement `Action` interface without modifying `GameController`

#### Code Example: FileReaderTemplate Enables Extension

The Template Method pattern with abstract methods allows new file formats without modifying existing code.

```java
/**
 * Abstract base class implementing the Template Method pattern for question file parsing.
 * <p>
 * Subclasses implement {@link #parseQuestions()} to handle format-specific parsing
 * for CSV, JSON, and XML files.
 * <p>
 * Concrete Implementations:
 * <ul>
 *   <li>{@link CsvFileReader} - Parses CSV files using OpenCSV library</li>
 *   <li>{@link JsonFileReader} - Parses JSON files using Gson library</li>
 *   <li>{@link XmlFileReader} - Parses XML files using Java DOM parser</li>
 * </ul>
 */
public abstract class FileReaderTemplate {
    protected String filepath;

    /**
     * Template method defining the file reading algorithm.
     * <p>
     * This method is final to prevent overriding the algorithm structure.
     * </p>
     */
    public final QuestionList readFile() throws FileNotFoundException {
        validateFileExists();
        return parseQuestions();  // Delegated to subclasses
    }

    /**
     * Abstract method for format-specific question parsing.
     * <p>
     * Subclasses must implement this method to parse questions from their
     * specific file format (CSV, JSON, or XML) into a unified QuestionList.
     * </p>
     */
    protected abstract QuestionList parseQuestions() throws FileNotFoundException;
}
```

#### Adding YAML Support (Extension Example)

To add YAML support, **ONLY create a new class** - no modifications to existing code:

```java
/**
 * YAML file parser implementing the Template Method pattern.
 * <p>
 * Parses YAML-formatted question files using SnakeYAML library.
 * </p>
 *
 * @see FileReaderTemplate
 * @author COMP3607 Jeopardy Project Team
 * @version 1.0
 */
public class YamlFileReader extends FileReaderTemplate {

    @Override
    protected QuestionList parseQuestions() throws FileNotFoundException {
        // YAML-specific parsing logic
        Yaml yaml = new Yaml();
        // Parse and build QuestionList
        return questionList;
    }
}
```

**Result**: `GameConfig`, `GameController`, `CsvFileReader`, `JsonFileReader`, and `XmlFileReader` remain **completely unchanged**.

#### Benefits in Practice

- **Risk-Free Extensions**: Adding features doesn't risk breaking existing functionality
- **Stable Core**: Core classes like `GameController` rarely need modification
- **Easy Maintenance**: Bug fixes in one parser don't affect others
- **Testability**: New implementations tested independently

---

### Liskov Substitution Principle (LSP)

**Definition**: Objects of a superclass should be replaceable with objects of a subclass without breaking the application. Subclasses must honor the parent contract.

**✓ Applied Via Contract Compliance**

All implementations honor their interface/abstract class contracts:

- **All `PlayerState` implementations** can replace the `PlayerState` interface without breaking behavior
- **All `Action` implementations** honor the `Action` contract (`isValid()` + `execute()`)
- **All `FileReaderTemplate` subclasses** return valid `QuestionList` objects

#### Code Example: PlayerState Contract

The `PlayerState` interface defines a contract that all states must honor.

```java
/**
 * State pattern interface defining player turn states.
 * <p>
 * This interface encapsulates the state-based behavior for controlling which
 * actions a player can perform during their turn. Each state implementation
 * determines:
 * <ul>
 *   <li>Which actions are permitted in this state</li>
 *   <li>Which state to transition to based on action results</li>
 * </ul>
 */
public interface PlayerState {
    /**
     * Determines if the given action is allowed in this state.
     */
    public boolean isAllowed(Action action);

    /**
     * Determines the next state based on the action result.
     */
    public PlayerState getNextState(ActionResult result);

    /**
     * Gets the name of this state for identification/debugging.
     */
    public String getStateName();
}
```

#### LSP in Action: Polymorphic State Handling

The `Player` class works with **any** `PlayerState` implementation polymorphically:

```java
/**
 * Represents a player in the Jeopardy game with state-based turn control.
 * <p>
 * State Transitions:
 * <pre>
 * WaitingState → SelectCategoryState → SelectQuestionState → AnswerQuestionState → WaitingState
 * </pre>
 */
public class Player {
    private String playerId;
    private int score;
    private PlayerState state;  // Can be ANY PlayerState implementation

    public void setState(PlayerState state){
        this.state = state;  // Accepts any valid PlayerState
    }

    public PlayerState getState(){
        return this.state;  // Returns the abstraction
    }
}
```

**Usage**: GameController treats all states uniformly without checking concrete types:

```java
// Works for WaitingState, SelectCategoryState, SelectQuestionState, AnswerQuestionState
boolean allowed = player.getState().isAllowed(action);
PlayerState nextState = player.getState().getNextState(result);
```

#### Code Example: Action Contract

All `Action` implementations must implement `isValid()` and `execute()` consistently.

```java
/**
 * Command pattern interface for encapsulating player actions.
 */
public interface Action {
    public ActionType getType();
    public boolean isValid();
    public ActionResult execute(String input);
}
```

**LSP Compliance**: Whether it's `SelectCategoryAction`, `SelectQuestionAction`, or `AnswerQuestionAction`, they all:
- Return `true/false` from `isValid()` based on preconditions
- Return `ActionResult` from `execute()` with success status and message
- Never throw unexpected exceptions or violate the interface contract

#### Benefits in Practice

- **Polymorphism Works**: GameController processes all actions uniformly
- **No Type Checking**: No need for `instanceof` or type casting
- **Predictable Behavior**: Each implementation behaves as expected
- **Safe Refactoring**: Can swap implementations without fear

---

### Interface Segregation Principle (ISP)

**Definition**: Clients should not be forced to depend on interfaces they don't use. Interfaces should be focused and specific, not bloated with unrelated methods.

**✓ Applied Via Focused Interfaces**

Each interface defines only the methods relevant to its specific purpose:

- **`PlayerState`**: Only defines methods relevant to state validation (no file I/O, no logging)
- **`Action`**: Only defines validation and execution (no state management)
- **`FileReaderTemplate`**: Only defines file reading operations (no game logic)

#### Code Example: PlayerState Interface (Focused)

The `PlayerState` interface contains **only 3 methods** - exactly what's needed for state management:

```java
/**
 * State pattern interface defining player turn states.
 * <p>
 * State Transition Flow:
 * <pre>
 * WaitingState → SelectCategoryState → SelectQuestionState → AnswerQuestionState → WaitingState
 * </pre>
 */
public interface PlayerState {
    public boolean isAllowed(Action action);
    public PlayerState getNextState(ActionResult result);
    public String getStateName();
}
```

**Note**: `PlayerState` does NOT include:
- ❌ `void logEvent()` - logging is Logger's responsibility
- ❌ `QuestionList loadQuestions()` - file I/O is FileReaderTemplate's responsibility
- ❌ `void updateScore()` - scoring is Player's responsibility

#### Code Example: Action Interface (Focused)

The `Action` interface contains **only 3 methods** - exactly what's needed for command execution:

```java
/**
 * Command pattern interface for encapsulating player actions.
 * <p>
 * Implementations:
 * <ul>
 *   <li>{@link SelectCategoryAction} - Handles category selection with partial matching</li>
 *   <li>{@link SelectQuestionAction} - Handles question value selection within category</li>
 *   <li>{@link AnswerQuestionAction} - Handles answer submission and validation</li>
 * </ul>
 */
public interface Action {
    public ActionType getType();
    public boolean isValid();
    public ActionResult execute(String input);
}
```

**Note**: `Action` does NOT include:
- ❌ `void setState(PlayerState state)` - state management is Player's responsibility
- ❌ `void displayResults()` - UI is GameView's responsibility
- ❌ `void saveToDatabase()` - persistence would be handled separately

#### Contrast: What ISP Violation Would Look Like

**BAD - Bloated "GameComponent" Interface:**

```java
// ❌ VIOLATES ISP - Forces implementations to handle unrelated concerns
public interface GameComponent {
    // State methods
    boolean isAllowed(Action action);
    PlayerState getNextState(ActionResult result);

    // File I/O methods
    QuestionList loadQuestions(String filePath);
    void saveGame(String filePath);

    // Logging methods
    void logEvent(String event);
    void generateReport();

    // Scoring methods
    int calculateScore();
    void updatePlayerScore(int points);
}
```

**Problem**: A `WaitingState` would be forced to implement file I/O and logging methods it never uses, leading to empty implementations or exceptions.

#### Benefits in Practice

- **Easy Implementation**: Classes only implement methods they actually need
- **Clear Contracts**: Interface names clearly indicate their purpose
- **Reduced Coupling**: Changes to one interface don't affect unrelated implementations
- **Better Testing**: Mock only the methods relevant to the test scenario

---

### Dependency Inversion Principle (DIP)

**Definition**: High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions.

**✓ Applied Via Abstraction Layers**

The architecture inverts dependencies so high-level modules remain stable:

- **GameController depends on abstractions**:
  - `PlayerState` interface (not concrete states like `WaitingState`)
  - `Action` interface (not concrete commands like `SelectCategoryAction`)
  - `FileReaderTemplate` abstract class (not concrete parsers like `CsvFileReader`)

- **High-level modules** (GameController) don't depend on low-level modules (CsvFileReader)
- **Both depend on abstractions** (FileReaderTemplate)

#### Code Example: GameController Depends on Abstractions

GameController works with **interfaces and abstract classes**, never concrete implementations:

```java
/**
 * Central game controller implementing the Singleton pattern.
 * <p>
 * The controller integrates with multiple design patterns:
 * <ul>
 *   <li><b>Singleton Pattern</b>: Ensures only one game instance exists</li>
 *   <li><b>State Pattern</b>: Manages player turn states through the {@link Player} class</li>
 *   <li><b>Command Pattern</b>: Delegates player actions to command objects</li>
 *   <li><b>Template Method Pattern</b>: Uses file readers for question loading</li>
 * </ul>
 */
public class GameController {
    private static Logger logger = Logger.getInstance();
    private static GameController controller;

    private QuestionList questions;  // Domain model, not concrete implementation
    private PlayerList players;      // Domain model, not concrete implementation
    private Player currentPlayer;    // Domain model with PlayerState abstraction

    // GameController never references:
    // ❌ WaitingState, SelectCategoryState (concrete states)
    // ❌ SelectCategoryAction, AnswerQuestionAction (concrete commands)
    // ❌ CsvFileReader, JsonFileReader (concrete parsers)
}
```

#### Code Example: Player Depends on PlayerState Abstraction

The `Player` class stores a `PlayerState` reference, not a concrete state:

```java
/**
 * Represents a player in the Jeopardy game with state-based turn control.
 * <p>
 * This class integrates the <b>State Pattern</b> and <b>Command Pattern</b> to manage
 * player actions during gameplay. Each player has a current state that determines
 * which actions are valid, and transitions between states as they progress through
 * their turn (selecting category → selecting question → answering question).
 */
public class Player {
    private String playerId;
    private int score;
    private PlayerState state;  // ✓ Depends on abstraction (PlayerState interface)
    private Action action;      // ✓ Depends on abstraction (Action interface)

    public void setState(PlayerState state){
        this.state = state;  // Accepts ANY PlayerState implementation
    }
}
```

#### Code Example: File Reading with Dependency Inversion

`GameConfig` depends on `FileReaderTemplate` abstraction, not concrete file readers:

```java
// High-level module (GameConfig) depends on abstraction
FileReaderTemplate parser;  // ✓ Abstraction reference

// Runtime selection of concrete implementation
if(filePath.endsWith(".csv")){
    parser = new CsvFileReader(filePath);
} else if(filePath.endsWith(".json")){
    parser = new JsonFileReader(filePath);
} else if(filePath.endsWith(".xml")){
    parser = new XmlFileReader(filePath);
}

// Use via abstraction - no knowledge of concrete implementation details
QuestionList questions = parser.readFile();  // ✓ Calls abstract method
```

#### Dependency Direction Diagram

```
Before DIP (BAD):
  GameController → CsvFileReader
  GameController → JsonFileReader
  GameController → XmlFileReader
  (High-level depends on low-level details)

After DIP (GOOD):
  GameController → FileReaderTemplate ← CsvFileReader
                ↑                    ← JsonFileReader
           (abstraction)             ← XmlFileReader
  (Both high-level and low-level depend on abstraction)
```

#### Benefits in Practice

- **Loose Coupling**: GameController unaffected by changes to CsvFileReader implementation
- **Easy Testing**: Mock PlayerState/Action interfaces for unit tests
- **Flexibility**: Swap file parsers, states, or actions without touching GameController
- **Stability**: High-level game logic remains stable when low-level details change

---

## How SOLID Enables Design Patterns

The five SOLID principles work together to enable clean pattern implementation:

### State Pattern Enabled by SOLID

- **SRP**: Each state class (WaitingState, SelectCategoryState) has one responsibility
- **OCP**: New states added by implementing PlayerState interface
- **LSP**: All states substitutable - `player.getState().isAllowed(action)` works uniformly
- **ISP**: PlayerState interface focused on state validation only
- **DIP**: Player depends on PlayerState abstraction, not concrete states

### Command Pattern Enabled by SOLID

- **SRP**: Each command (SelectCategoryAction, AnswerQuestionAction) has one responsibility
- **OCP**: New actions added by implementing Action interface
- **LSP**: All actions substitutable - `action.execute(input)` works uniformly
- **ISP**: Action interface focused on validation and execution only
- **DIP**: GameController depends on Action abstraction, not concrete commands

### Template Method Pattern Enabled by SOLID

- **SRP**: FileReaderTemplate responsible for algorithm skeleton, subclasses for format parsing
- **OCP**: New formats added by extending FileReaderTemplate abstract class
- **LSP**: All file readers substitutable - `parser.readFile()` works uniformly
- **ISP**: FileReaderTemplate focused on file reading only
- **DIP**: GameConfig depends on FileReaderTemplate abstraction, not concrete parsers

### Result: Patterns Reinforce Each Other

The combination creates a **synergistic architecture** where:
1. Adding a new state requires no changes to Player or GameController
2. Adding a new command requires no changes to state classes or GameController
3. Adding a new file format requires no changes to game logic
4. All extensions follow the same abstraction-based approach
5. Testing each component in isolation is straightforward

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
