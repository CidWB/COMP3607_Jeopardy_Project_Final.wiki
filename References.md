# References

This page contains all external references, documentation, and learning resources used during the development of the COMP3607 Jeopardy Project.

---

## System Design

### Refactoring Guru - Code Smells
**URL:** https://refactoring.guru/refactoring/smells

**Usage:** Identifying and avoiding common code smells during refactoring phases. Helped ensure clean, maintainable code throughout the project.

**Key Topics Used:**
- Long Method detection and refactoring
- Duplicate Code identification
- Large Class anti-patterns
- Code smell prevention strategies

---

### Refactoring Guru - Design Patterns Catalog
**URL:** https://refactoring.guru/design-patterns/catalog

**Usage:** Primary reference for understanding and implementing the Gang of Four design patterns used in the project.

**Patterns Implemented:**
- **Singleton Pattern** - GameController and Logger classes
- **State Pattern** - PlayerState interface and implementations (WaitingState, SelectCategoryState, SelectQuestionState, AnswerQuestionState)
- **Command Pattern** - Action interface and implementations (SelectCategoryAction, SelectQuestionAction, AnswerQuestionAction)
- **Template Method Pattern** - FileReaderTemplate abstract class with CSV, JSON, and XML implementations

**Key Learning:**
- Pattern structure and intent
- UML diagrams for each pattern
- Implementation best practices
- When to use each pattern

---

### GeeksforGeeks - System Design
**URL:** https://www.geeksforgeeks.org/system-design

**Usage:** General system design principles and best practices for architecting scalable, maintainable software systems.

**Topics Applied:**
- Object-oriented design principles
- Component separation and modularity
- Dependency management
- System architecture planning

---

## File Handling

### GeeksforGeeks - Reading CSV File in Java using OpenCSV
**URL:** https://www.geeksforgeeks.org/java/reading-csv-file-java-using-opencsv/

**Usage:** Implementation guide for `CsvFileReader.java` using the OpenCSV library (version 4.1).

**Implementation Details:**
- **File:** `src/main/java/com/jeopardyProject/Game/Template/CsvFileReader.java`
- **Library:** OpenCSV 4.1
- **Features Used:**
  - CSVReader for parsing CSV files
  - CSVParser for handling custom delimiters
  - Header row parsing
  - Data validation

**Code Applied:**
```java
CSVReader reader = new CSVReader(new FileReader(filepath));
String[] nextLine;
while ((nextLine = reader.readNext()) != null) {
    // Parse question data
}
```

---

### GeeksforGeeks - Java Program to Extract Content from XML Document
**URL:** https://www.geeksforgeeks.org/java/java-program-to-extract-content-from-a-xml-document/

**Usage:** Implementation guide for `XmlFileReader.java` using Java DOM parser.

**Implementation Details:**
- **File:** `src/main/java/com/jeopardyProject/Game/Template/XmlFileReader.java`
- **Parser:** Java DOM (Document Object Model)
- **Features Used:**
  - DocumentBuilderFactory for XML parsing
  - NodeList for element traversal
  - Element content extraction
  - Attribute handling

**Code Applied:**
```java
DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
DocumentBuilder builder = factory.newDocumentBuilder();
Document doc = builder.parse(new File(filepath));
NodeList nodeList = doc.getElementsByTagName("question");
```

---

## Creating Logs and Timestamps

### Oracle Java Docs - DateTimeFormatter
**URL:** https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html

**Usage:** Formatting timestamps in `Logger.java` for LogReport.csv with consistent date-time format.

**Implementation Details:**
- **File:** `src/main/java/com/jeopardyProject/Game/Logs/Logger.java`
- **Format Pattern:** `yyyy-MM-dd HH:mm:ss` for CSV compatibility
- **Features Used:**
  - Custom date-time formatting patterns
  - ISO_LOCAL_DATE_TIME formatting
  - Locale-independent timestamp generation

**Code Applied:**
```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String timestamp = LocalDateTime.now().format(formatter);
```

**CSV Output Example:**
```
Case ID,Timestamp,Player ID,Event Type,Category,Value,Question,Answer,Result,Score
Game_001,2024-03-15 14:23:45,Player1,SELECT_CATEGORY,Java Basics,100,...
```

---

### Oracle Java Docs - LocalDateTime
**URL:** https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html

**Usage:** Generating timestamps for game events in the logging system.

**Implementation Details:**
- **File:** `src/main/java/com/jeopardyProject/Game/Logs/Logger.java`
- **Features Used:**
  - `LocalDateTime.now()` for current timestamp capture
  - Immutable timestamp objects
  - Thread-safe timestamp generation
  - Integration with DateTimeFormatter

**Benefits:**
- Consistent timestamp format across all log entries
- No timezone conversion issues
- Precise event timing for game analysis
- CSV-compatible timestamp format

---

## Design Patterns

### Wikipedia - Fluent Interface
**URL:** https://en.wikipedia.org/wiki/Fluent_interface#Java

**Usage:** Reference for understanding method chaining in `GameEventLog.java` builder pattern implementation.

**Implementation Details:**
- **File:** `src/main/java/com/jeopardyProject/Game/Logs/GameEventLog.java`
- **Pattern:** Builder pattern with fluent interface
- **Features Used:**
  - Method chaining for readable log entry construction
  - Builder pattern for complex object creation
  - Immutable log entry objects

**Code Applied:**
```java
GameEventLog log = new GameEventLog()
    .setCaseId("Game_001")
    .setPlayerId("Player1")
    .setEventType("SELECT_CATEGORY")
    .setCategory("Java Basics")
    .setValue(100)
    .build();
```

**Benefits:**
- Readable, self-documenting code
- Flexible log entry construction
- Compile-time validation of required fields
- Easy to extend with new log fields

---

## Exception Handling

### W3Schools - Java Try Catch
**URL:** https://www.w3schools.com/java/java_try_catch.asp

**Usage:** Reference for implementing exception handling throughout the project, particularly in file readers and game controller.

**Implementation Details:**
- **Files:** All file readers (`CsvFileReader.java`, `JsonFileReader.java`, `XmlFileReader.java`), `GameController.java`
- **Exception Types Handled:**
  - `FileNotFoundException` - Missing question files
  - `IOException` - File reading errors
  - `ParserConfigurationException` - XML parser initialization errors
  - `SAXException` - XML parsing errors
  - `RuntimeException` - Custom exceptions with wrapped causes

**Code Applied:**
```java
try {
    QuestionList questions = parser.readFile(filePath);
} catch (FileNotFoundException e) {
    System.err.println("Error: Question file not found - " + e.getMessage());
    // Handle missing file gracefully
} catch (IOException e) {
    System.err.println("Error reading file: " + e.getMessage());
    // Handle I/O errors
}
```

**Multi-Catch Syntax Used:**
```java
try {
    DocumentBuilder builder = DocumentBuilderFactory.newInstance().newDocumentBuilder();
    Document doc = builder.parse(xmlFile);
} catch (ParserConfigurationException | SAXException | IOException e) {
    throw new RuntimeException("Failed to initialize XML parser for file: " +
                               xmlFile.getPath(), e);
}
```

**Benefits:**
- Graceful error handling without crashing
- Informative error messages for debugging
- Proper exception propagation
- User-friendly error reporting

---

## Additional Resources

### Maven Documentation
**URL:** https://maven.apache.org/guides/

**Usage:** Build configuration, dependency management, and project structure.

**Key Configurations:**
- `pom.xml` dependency declarations
- OpenCSV 4.1
- Gson 2.10.1
- JUnit Jupiter 5.10.2
- Build plugins (compiler, exec, javadoc)

---

### JUnit 5 User Guide
**URL:** https://junit.org/junit5/docs/current/user-guide/

**Usage:** Comprehensive test suite development with 13 test classes.

**Testing Features Used:**
- `@Test` annotations for test methods
- `@BeforeEach` and `@AfterEach` for setup/teardown
- Assertions (`assertEquals`, `assertTrue`, `assertFalse`, `assertNotNull`)
- Exception testing with `assertThrows`
- Parameterized tests
- Test lifecycle management

---

### Java 8 Documentation
**URL:** https://docs.oracle.com/javase/8/docs/api/

**Usage:** Core Java API reference for collections, I/O, and utilities.

**Key APIs Used:**
- `java.util.ArrayDeque` - Queue-based turn rotation in PlayerList
- `java.util.Scanner` - User input handling
- `java.util.HashMap` - Question grid storage
- `java.io.File` - File validation
- `java.time` package - Timestamp generation

---

## Summary

These references were instrumental in implementing:
- ✅ **4 Gang of Four Design Patterns** (Singleton, State, Command, Template Method)
- ✅ **3 File Format Parsers** (CSV with OpenCSV, JSON with Gson, XML with DOM)
- ✅ **Comprehensive Logging System** (CSV and TXT reports with timestamps)
- ✅ **Exception Handling** (Graceful error management throughout)
- ✅ **13 JUnit Test Classes** (Comprehensive test coverage)

All references were used as learning resources and implementation guides, with code adapted to fit the specific requirements and architecture of the COMP3607 Jeopardy Project.

---

[← Back to AI Tracking](AI-Tracking) | [Back to Home](Home)
