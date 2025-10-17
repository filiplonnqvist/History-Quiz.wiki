# Project Vision - History Quiz

**Name:** Filip Lönnqvist  
**Project Name:** History Quiz  
**Technologies:** JavaScript, Web Components, random-historical-facts (NPM module), Jest

## Background

History Quiz is a simple web application that demonstrates the random-historical-facts NPM module through an interactive quiz format. Users are presented with historical facts accompanied by images and must identify the correct time period for each fact.

## Target Audience

The application targets anyone interested in testing their historical knowledge in a casual, interactive format. In an era dominated by doomscrolling and passive content consumption, History Quiz offers a quick, educational alternative—allowing users to challenge themselves, learn new facts, and share their scores with friends and family.

## Functional Requirements

**FR1: Start Quiz**  
The user can initiate a new quiz session consisting of 10 randomly selected questions.

**FR2: Answer Questions**  
For each displayed historical fact, the user selects the corresponding time period from the available options.

**FR3: View Results**  
Upon completing all 10 questions, the user is shown their final score.

**FR4: Restart Quiz**  
The user can restart the quiz and receive a new set of random questions.

## Non-Functional Requirements

**NFR1: Usability**  
The interface maintains simplicity and intuitiveness with clear visual feedback throughout the user journey.

**NFR2: Reliability**  
The application gracefully handles edge cases and errors, such as missing or broken images, without disrupting the user experience.