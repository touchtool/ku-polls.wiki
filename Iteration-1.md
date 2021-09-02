## Goal

A working web app that displays poll questions, allows a visitor to select a poll question and choose a response. The application can count a number of votes and display a summary of them for selected poll questions.

## Feature
1. Display a page showing a list of current poll questions.
2. Each poll question has a starting date but not show before the starting date.
3. Each poll question has a link to a page that displays the question and a list of choices. Users can select a choice and submit a vote. Their vote will record for a summary of the poll.
4. After voting, users can see the total votes of choice in the poll.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface(only admin).

## Tasks
All tasks should be recorded on [[Project Board for Iteration 1.]](/touchtool/ku-polls/projects/1)

1. Create a task board on Github for this iteration, and enter tasks.
2. Create a polls application with Question and Choice model classes (Tutorial part 2).
      - home page (index) displays a list of poll questions with links to each question
      - question detail page displays poll question and list of choices with a way of selecting a choice
      - results page displays vote totals for a particular question, with navigation links
3. Implement the view for home page and start of question detail page (Tutorial part 3)
4. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
5. Write Unit Tests (Tutorial part 5)
      - test that question is not displayed before starting date (pub_date)
      - test that question is displayed after the pub_date
      - test that index page displays correctly even if no poll questions available
      - test that "votes" are counted correctly - this is not in the tutorial
6. Add CSS styling (Tutorial part 6)
7. Add at least 2 interesting questions to the application.    
      - Delete "what's up" question.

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