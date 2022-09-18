## Goal
This iteration's goal is to incorporate a login and logout system into our application. The user who logs in can vote, but the user who does not login cannot. Despite the fact that each logged-in user can only cast one vote for each question, he can change his vote as many times as he wants, and the results will be updated.

## Features

1. Per the poll, only one vote per user is allowed. 
2. Users can log in and logout
3. From the polls index page, the user can access the login/logout page. 
4. A user's answer to a poll question can be modified and resubmitted.

## Milestone
- Users who are logged in can vote, but they are limited to one vote per poll. A user's vote in a poll can be changed.
- The application allows users to change their vote in each poll, which replaces the user's previous vote.

## Task
All tasks should be recorded on [Task Board for Iteration](https://github.com/users/reviseUC73/projects/3/views/8)
1. An authenticated user can submit a vote (the user can modify the voting feature).
2. Add login/logout for the user.
3. The user can test login and logout user id.
4. Redirect for users after you use the login and logout system.
5. Write a unit test for features that you add to this iteration3

## Acceptance Criteria
1. Users can able to log in and logout
2. Voting must log in before he can vote.
3. In voting users can vote only one time per poll.
4. You can view the results of each question without having to vote.
5. Only verified users can change their votes during the voting period, and old votes are replaced with new votes.
6. On the voting page, users can view previous votes and results for themselves.
7. Pass all your uni tests.


