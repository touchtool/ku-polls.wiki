## Goal

A working web app that displays poll questions, allows a visitor to select a poll question and choose a response. The application can count a number of votes and display a summary of them for selected poll questions.

## Feature
1. Display a page showing a list of current poll questions.
2. Each poll question has a starting date but not show before the starting date.
3. Each poll question has a link to a page that displays the question and a list of choices. Users can select a choice and submit a vote. Their vote will record for a summary of the poll.
4. After voting, users can see the total votes of choice in the poll.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface(only admin).

## Acceptance Criteria
1. Application runs, displays list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selected choice will add the vote count of selected choice.
3. After user submits his choice, application shows vote totals for each answer to a question.
4. Application passes all unit tests.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions.    
     - delete "What's up?"
8. All code committed to Github on `iteration1` branch and merged into `master`.