GitHub provides basic, but powerful is used correctly, project management tools based around KanBan boards and Issues.  This is similar at a basic level for how an Agile workflow can be adopted using planned "sprints" under the project boards.  Although sprints are not broken out in the GitHub project tools there are a couple of options to do this under the assigned project
1. New labels can be created from the menu to the right of the Issue ("Labels")
2. Issues can have tags inserted in the descriptions to allow grouping

# Issue Naming Convention
_Details to be added here once examples have been tested_

# Issue Automation
Each Issue should be assigned to a project so the status of the Issue can be monitored through the project KanBan board.  Every Issue has a unique number so these can be called out to in commit comments or Issue details by preceding the unique Issue number with a hash (#) symbol.  By including other words directly before the Issue number certain tasks can be automated.

## In Progress Automation
Ideally Issues are moved from the To Do" column into the "In Progress" column when an assignee is added (blank to value).  This approach has been requested on the GitHub website [here](https://github.com/isaacs/github/issues/1414)

## Review Automation
_Add details here once tested and KanBan board updated to reflect this column._

## Closed Automation
_Add details here to external links including a list of commands to achieve this._


# Logging Work
Work can be logged in GitHub by adding a comment to the Issue being worked with text (ideally at the end of the comment) with the prefix _#lw=_ and then the value of hours.  An example comment is below:
  * _Added VBA code to control auto-archiving and folder management. #lw=1hr_
A separate application can then be used to access the GitHub API to scrape logged work.  Ideally GitHub Projects is also used to group Issues to add more structure to logged work.
