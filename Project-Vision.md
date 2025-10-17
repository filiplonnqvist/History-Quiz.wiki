**Name:** Filip Lönnqvist  
**Project Name:** History Quiz  
**Technologies:** JavaScript, Web Components, random-historical-facts (NPM module), Jest

### Background

History Quiz is a simple web application that demonstrates the random-historical-facts NPM module through an interactive quiz format. Users are presented with historical facts accompanied by images and must identify the correct time period for each fact.

### Target Audience

The application targets anyone interested in testing their historical knowledge in a casual, interactive format. In an era dominated by doomscrolling and passive content consumption, History Quiz offers a quick, educational alternative for users to challenge themselves, learn new facts, and share their scores with friends and family.

### Use Cases

**UC1: Complete a History Quiz**
- **Actor:** User
- **Precondition:** User has opened the application
- **Main Flow:**
  - User clicks "Start Quiz" button
  - System displays first historical fact with image and period options
  - User selects a time period
  - System shows next question
  - Steps 3-4 repeat until 10 questions are answered
  - System displays final score
- **Postcondition:** User sees their quiz results

**UC2: Retry Quiz**
- **Actor:** User  
- **Precondition:** User has completed a quiz and is viewing results
- **Main Flow:**
  - User clicks "Restart Quiz" button
  - System returns to start screen
  - User can start a new quiz with different questions
- **Postcondition:** User is ready to play again

### Requirements

**FR1: Start Quiz**  
The user can initiate a new quiz session consisting of 10 randomly selected questions.

**FR2: Answer Questions**  
For each displayed historical fact, the user selects the corresponding time period from the available options.

**FR3: View Results**  
Upon completing all 10 questions, the user is shown their final score.

**FR4: Restart Quiz**  
The user can restart the quiz and receive a new set of random questions.