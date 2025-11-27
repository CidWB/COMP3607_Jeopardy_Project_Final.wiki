# Class Diagram

## System Architecture Diagram

> **Note**: This is a placeholder. Replace `class-diagram.png` with the actual UML class diagram image.

![Jeopardy Game Class Diagram](class-diagram.png)

---

## Diagram Components

The complete class diagram illustrates the following major components:

### Core Game Components

- **GameRunner** - Main entry point
- **GameController** - Singleton orchestrator
- **GameConfig** - Configuration and setup
- **Player** - Player entity with state reference
- **PlayerList** - Turn rotation management
- **Question** - Question entity
- **QuestionList** - Question storage and retrieval
- **GameView** - Display interface

### Command Pattern Components

- **Action** (interface)
  - SelectCategoryAction
  - SelectQuestionAction
  - AnswerQuestionAction
- **ActionResult** - Command execution result
- **ActionType** - Enumeration of action types

### State Pattern Components

- **PlayerState** (interface)
  - WaitingState
  - SelectCategoryState
  - SelectQuestionState
  - AnswerQuestionState
- **StateRegistry** - State instance manager

### Template Method Pattern Components

- **FileReaderTemplate** (abstract)
  - CsvFileReader
  - JsonFileReader
  - XmlFileReader

### Logging Components

- **Logger** - Singleton logger
- **GameEventLog** - Log entry builder

---

## Key Relationships

### Singleton Pattern
- GameController ← getInstance()
- Logger ← getInstance()

### State Pattern
- Player → PlayerState (composition)
- PlayerState ← WaitingState, SelectCategoryState, SelectQuestionState, AnswerQuestionState (realization)

### Command Pattern
- Action ← SelectCategoryAction, SelectQuestionAction, AnswerQuestionAction (realization)
- GameController → Action (dependency)

### Template Method Pattern
- FileReaderTemplate ← CsvFileReader, JsonFileReader, XmlFileReader (inheritance)
- GameConfig → FileReaderTemplate (dependency)

---

## Multiplicity

- GameController : 1 (Singleton)
- Logger : 1 (Singleton)
- GameController → PlayerList : 1
- GameController → QuestionList : 1
- PlayerList → Player : 1..*
- QuestionList → Question : 1..*
- Player → PlayerState : 1

---

## How to Update This Diagram

1. Generate or create your UML class diagram as a PNG file
2. Name the file `class-diagram.png`
3. Upload it to the wiki repository:
   ```bash
   # In the wiki directory
   git add class-diagram.png
   git commit -m "Add class diagram"
   git push origin master
   ```
4. The image will automatically display in this page

Alternatively, you can use a different filename and update the image reference:
```markdown
![Jeopardy Game Class Diagram](your-diagram-name.png)
```

---

## Recommended Tools for Creating the Diagram

- **PlantUML** - Text-based UML generation
- **Lucidchart** - Online diagramming tool
- **draw.io** - Free online/offline diagram editor
- **IntelliJ IDEA Ultimate** - Built-in UML diagram generation
- **Eclipse + ObjectAid** - Eclipse plugin for Java class diagrams

---

[← Back to Design](Design) | [Next: Implementation →](Implementation)
