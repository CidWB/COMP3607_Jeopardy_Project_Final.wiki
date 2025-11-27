# Demo Video

## Project Demonstration

> **Note**: This is a placeholder. Replace the URL below with your actual demo video link once uploaded.

**Video Link**: [PLACEHOLDER - Add YouTube/Google Drive/Vimeo link here]

---

## What to Include in the Demo Video

The demonstration video should cover the following aspects of the Jeopardy game project:

### 1. Introduction (1-2 minutes)
- Brief project overview
- Team member introduction (Cidney-Leigh Wilson Bellamy)
- Project goals and objectives
- Technology stack (Java, Maven, JUnit)

### 2. Architecture Overview (2-3 minutes)
- High-level system architecture
- Design patterns implemented:
  - Singleton (GameController, Logger)
  - State (PlayerState hierarchy)
  - Command (Action implementations)
  - Template Method (FileReaderTemplate)
- SOLID principles application
- Show class diagram

### 3. Code Walkthrough (3-5 minutes)

**Singleton Pattern**:
- Show `GameController.getInstance()`
- Explain single game state management

**State Pattern**:
- Demonstrate state transitions in `Player` class
- Show how states validate actions

**Command Pattern**:
- Walk through `SelectCategoryAction` implementation
- Show `isValid()` and `execute()` methods

**Template Method Pattern**:
- Show `FileReaderTemplate` abstract class
- Demonstrate `CsvFileReader` concrete implementation

### 4. Live Gameplay Demo (5-7 minutes)

**Setup**:
```bash
mvn clean install
mvn exec:java -Dexec.mainClass="com.jeopardyProject.GameRunner"
```

**Gameplay to demonstrate**:
1. Show initial question grid display
2. Player 1 selects a category (demonstrate partial matching)
3. Player 1 selects a question value
4. Player 1 answers question correctly → show score increase
5. Player 2's turn → show turn rotation
6. Player 2 answers incorrectly → show score decrease
7. Demonstrate question passing to next player on wrong answer
8. Show different file format (CSV, JSON, or XML)
9. Type "QUIT" to end game early

**Expected output to show**:
- Question grid with categories and values
- Player prompts and inputs
- Correct/incorrect feedback
- Score updates
- Turn rotation

### 5. File Format Support (2-3 minutes)

**Demonstrate**:
- Show CSV question file (`questions.csv`)
- Show JSON question file (`questions.json`)
- Show XML question file (`questions.xml`)
- Change file in `GameRunner.java`
- Run game with different format to prove template pattern works

### 6. Testing Demonstration (2-3 minutes)

**Run tests**:
```bash
mvn test
```

**Show**:
- Test execution output
- Number of tests run
- All tests passing
- Highlight key test classes:
  - `CsvFileReaderTest` (file parsing)
  - `PlayerTest` (state transitions)
  - `GameFlowIntegrationTest` (end-to-end)

### 7. Logging and Reports (1-2 minutes)

**After game ends, show**:
- `LogReport.csv` - timestamped event log
- `TurnReport.txt` - human-readable summary
- Open files and explain contents
- Show how events are logged throughout gameplay

### 8. Conclusion (1 minute)
- Summary of design patterns used
- SOLID principles demonstrated
- Testing coverage achieved
- Future enhancements possible
- Thank viewers

---

## Recommended Video Length

**Total Duration**: 15-20 minutes

---

## Recording Recommendations

### Tools
- **Screen Recording**: OBS Studio, Camtasia, or QuickTime (Mac)
- **Video Editing**: DaVinci Resolve, iMovie, or OpenShot
- **Microphone**: Use headset or external mic for clear audio

### Best Practices
1. **Audio Quality**: Ensure clear voice recording without background noise
2. **Screen Resolution**: Record in at least 1080p
3. **Code Font Size**: Increase IDE font size for readability (14-16pt minimum)
4. **Pacing**: Speak clearly and not too fast
5. **Terminal Output**: Use large terminal font for visibility
6. **Practice**: Do a dry run before final recording

### Video Structure
```
[00:00] Introduction & Project Overview
[02:00] Architecture & Design Patterns
[05:00] Code Walkthrough
[10:00] Live Gameplay Demo
[15:00] Testing Demonstration
[17:00] Logging & Reports
[18:00] Conclusion
```

---

## Upload Options

Choose one of these platforms:

### YouTube (Recommended)
1. Upload to YouTube (unlisted or public)
2. Copy video URL
3. Update this page with the link

**Format**:
```markdown
[Watch Demo Video](https://www.youtube.com/watch?v=VIDEO_ID)
```

### Google Drive
1. Upload to Google Drive
2. Set sharing to "Anyone with the link can view"
3. Copy shareable link
4. Update this page

**Format**:
```markdown
[Watch Demo Video](https://drive.google.com/file/d/FILE_ID/view?usp=sharing)
```

### Vimeo
1. Upload to Vimeo
2. Set privacy as needed
3. Copy video URL
4. Update this page

**Format**:
```markdown
[Watch Demo Video](https://vimeo.com/VIDEO_ID)
```

---

## How to Update This Page

Once your video is uploaded:

1. Navigate to the wiki directory:
   ```bash
   cd COMP3607_Jeopardy_Project_Final.wiki
   ```

2. Edit `Demo-Video.md`:
   ```bash
   # Replace PLACEHOLDER with actual URL
   ```

3. Commit and push:
   ```bash
   git add Demo-Video.md
   git commit -m "Add demo video link"
   git push origin master
   ```

4. Verify the link works by clicking it in the wiki

---

## Checklist Before Publishing

- [ ] Video clearly shows all design patterns implemented
- [ ] Live gameplay demonstration works without errors
- [ ] Test execution shows all tests passing
- [ ] Audio is clear and understandable
- [ ] Code/terminal font size is readable
- [ ] Video length is appropriate (15-20 minutes)
- [ ] Video is uploaded to chosen platform
- [ ] Link is updated in this wiki page
- [ ] Link is tested and works correctly

---

[← Back to Test Summary](Test-Summary) | [Back to Home](Home)
