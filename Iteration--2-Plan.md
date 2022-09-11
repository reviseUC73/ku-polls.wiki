
## Goal

Increase the functionality of the program and the web to be more diverse and accessible.
The objective of this iteration is to improve the navigation and page layout, add an end date for a poll, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
Another objective is to externalize configuration data for security and portability. 

## Features

1. Visitors may view the results without casting their votes.
2. Any page can lead a visitor back to the polls list screen.
3. Send visitors to the index page if they access the base URL.
4. No voting is permitted after the end date for each poll question.
5. A guest Voting is not permitted after the poll closes or is not published.
6. For increased security, separate configuration data from code.

## Milestone




## Tasks
All tasks should be recorded on [Task Board for Iteration 2](https://github.com/users/GToidZ/projects/4/views/5?layout=table).
1. Add attribute of Question 
  - "end_date" attribute that is the ending date for voting.
  - "is_published" returns True if current date is on or after question’s publication date
  -  "can_vote" returns True if voting is allowed for this question





## Evaluation Criteria




## Retrospective Summary


