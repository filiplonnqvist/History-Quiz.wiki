# Test Report

## Automated Tests

Unit tests for the `QuizDataManager` class have been implemented using Jest. These tests verify that the data service correctly loads historical facts and periods from the NPM module.

<img width="500" alt="tests" src="https://github.com/user-attachments/assets/e7215bd1-c936-4ff7-947a-6e26800b5eda" />

---

## Manual Test Cases

The following test cases cover the functional requirements defined in the project vision. All tests were executed manually through the web interface.

| Test ID | Test Name | Input | Expected Output | Result |
|---------|-----------|-------|-----------------|--------|
| MT1 | Start quiz | Click "Start Quiz" button on start screen | Quiz initializes with 10 random questions, first question displays with historical fact, image (if available), and period options | Pass |
| MT2 | Answer question correctly | Click the correct period button for the displayed fact | Next question appears immediately, internal score counter increments by 1 | Pass |
| MT3 | Answer question incorrectly | Click an incorrect period button for the displayed fact | Next question appears immediately, score counter remains unchanged | Pass |
| MT4 | Progress through quiz | Answer questions sequentially | Each answered question loads the next one until 10 questions are completed | Pass |
| MT5 | View final results | Complete all 10 questions | Results screen displays showing final score in format "Your score: X / 10" | Pass |
| MT6 | Restart quiz | Click "Restart Quiz" button on results screen | Application returns to start screen, ready to begin new quiz with different random questions | Pass |
| MT7 | Handle missing image | Encounter a fact without an available image | Question displays with text only, quiz continues normally without errors or visual disruption | Pass |
| MT8 | Button interaction feed
back | Hover over and click period buttons | Buttons provide visual feedback (hover state, click state), preventing accidental double-clicks through disabled state | Pass |

---

## Test Summary

**Total Manual Tests:** 8  
**Passed:** 8  
**Failed:** 0  

All functional requirements (FR1-FR4) and non-functional requirements (NFR1-NFR2) have been validated through manual testing. The application performs as expected across all test scenarios.