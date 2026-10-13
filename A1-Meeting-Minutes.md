The team meets weekly. Minutes are recorded here. Any decision that changes how the project is managed is also reflected on the [Project Management](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/wiki/Project-Management) page, and any discussion about a specific issue, pull request or commit is additionally recorded as a comment on that issue/PR/commit, clearly marked as a record of a group meeting discussion.
 
**Standing meeting:** Mondays, 2:00 PM: Level 3, Engineering Building and online. Additional meetings are called as needed and recorded here the same way.
 
---
 
## 28th July 2026, 2:00 PM (online)
 
**Absences:** None recorded
 
### Agenda
- Team name
- Software project — functionalities and tech stack
- Team agreement rundown
- GitHub repository creation
### Deadlines discussed
- Project proposal due Friday 31 July 2026, 6:00 PM
### Decisions and completed items
- Agreed to go forward with the **Grocery Price Comparison** project.
- **Tech stack:** Java. CSS and Figma for the front end. AI may be integrated into the product, to be used responsibly.
- Team agreement completed by all members.
- Shared group GitHub repository created; all members to fork it and work from forks.
### Actions
 
| Action | Owner | Due |
|---|---|---|
| Finalise project proposal document | Whole team | 31 Jul |
| Confirm team name | Whole team | 31 Jul |
 
---
 
## 4th August 2026, 2:00 PM (Level 3 Engineering and online)
 
**Absences:** None recorded
 
### Agenda
- Task discussion
- Task distribution
### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM
### Decisions and completed items
- Documentation tasks distributed, all due **5:00 PM Wednesday 5 August 2026**:
| Task | Owner |
|---|---|
| Licence, plus floating support | Taka |
| Wiki | Mansher |
| Feature request / issue template | Tevita |
| Bug report template | Wayne |
| README | Bryan |
| Contributor guidelines | Jeffrey |
 
### Actions
 
| Action | Owner | Due |
|---|---|---|
| Complete assigned documentation tasks | All | 5 Aug, 5:00 PM |
 
---
 
## 6th August 2026, 3:00 PM (Level 3 Engineering and online)
 
**Absences:** Tevita
 
### Agenda
- Task check and discussion
- Project discussion
### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM
### Decisions and completed items
- Reviewed progress on the documentation tasks assigned on 4 August.
- **Pull request workflow solidified.** Confirmed that approval means submitting a review with the **Approve** option selected, a comment on a pull request is not an approval. Repository permissions were adjusted so all members can submit reviews and merge once approval is given. See [Mistakes and Lessons Learned](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/wiki/Mistakes-and-Lessons-Learned).
- Agreed to use a mock database for A1. Integrating real price sources is deferred to A2 and will be raised as an `A2` issue.
- Agreed to begin implementation, starting with the search and price comparison features.
 
### Actions

| Action | Owner | Due |
|---|---|---|
| Update the wiki with current decisions and meeting minutes | Mansher | Ongoing |
| Write the Code of Conduct | Tevita | 11/08/26 |
| Write the Contributor Guidelines | Jeffrey | 11/08/26 |
| Project coding - Java backend | Taka, Wayne, Bryan | 11/08/26 |
| Familiarise yourself with React.js ahead of front-end work | All | 11/08/26 |
| Create issues for the mock database and seed dataset | All | 11/08/26 |
| Create issues for the search and comparison features | All | 11/08/26 |
---

## 8th August 2026, 2:00 PM (online)

**Absences:** Tevita, Mansher, Wayne

### Agenda
- Task check and discussion
- Project discussion

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- **Issue #6 approved** and is now available to be claimed.
- Work continuing on other issues; progress tracked on GitHub and coordinated over Discord.
- Agreed an internal cut-off of **20 August 2026** for project work, aiming for 19 August, to leave time before the 21 August submission deadline for the release, release notes and final documentation checks.
- **Focus for the coming week:** backend implementation, with particular attention to code documentation and readability.
- Discussed the database structure for the mock dataset, specifically how food items should be represented where quantities differ, per kilogram versus per item, so that prices remain comparable across retailers.

---

## 9th August 2026, 2:00 PM (online)

**Absences:** Tevita

### Agenda
- Task check and discussion
- Project discussion

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- **Database structure completed**
- **Front-end tasks defined and distributed** among the team.
- Agreed to aim for working communication between the front end and back end before **17 August 2026**, leaving time to integrate and test ahead of the 20 August internal cut-off.

---

## 10th August 2026, 2:00 PM (in person)

**Absences:** None recorded

### Agenda
- Task check and discussion
- Project discussion

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- Reviewed progress on front-end and back-end tasks assigned on 9 August.
- **Agreed to integrate Sonar into the project**, with Taka to lead the setup. 

---

## 11th August 2026, 2:00 PM (online and in person)

**Absences:** None recorded

### Agenda
- Task check and discussion
- Project discussion

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- Agreed that commits currently grouped together will be broken down so that each maps to its own issue, keeping the link between issues, commits and pull requests clear.
- Agreed to merge the back-end dietary preferences work, with the front-end side of dietary preferences also taken on by Mansher.
- Web design work is deferred until after the Sonar setup is complete, then picked up by Taka.
- Agreed to review the bug report template.
- Agreed on an approach for the pull request currently blocked by a Sonar issue: once a fix is found, close the existing pull request and open a new one containing the fixed commit.
- Raised the need to define A2 issues and record them on GitHub, so the scope left for the next team is visible.
- Raised the need for A1 test cases, as all additions or modifications to code must have associated tests.

### Actions

| Action | Owner |
|---|---|
| Break existing commits down into separate issues | Wayne |
| Merge the back-end dietary preferences work | Mansher |
| Implement front-end dietary preferences | Mansher |
| Complete the Sonar setup, then begin web design | Taka |
| Review the bug report template | Everyone |
| Close the blocked pull request and reopen with the Sonar fix | Everyone |
| Draft A2 issues and add them to GitHub with the `A2` label | Everyone |
| Write test cases for A1 features | Everyone |

---

## 13th August 2026, 2:00 PM (online)

**Absences:** Mansher, Jeffrey

### Agenda
- Documentation plan and ownership
- Merge conflicts and front-end contribution
- Sonar and Snyk setup
- Wrapping up A1
- Code readability and maintainability
- Test coverage
- Generating A2 issues

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- **Snyk set up** by Taka.
- **Sonar** still to be fixed, Taka to resolve the outstanding setup issues.
- **Documentation ownership confirmed**, checked against the assignment description and past repositories to make sure the requirements are being met in full:

| Document | Owner |
|---|---|
| README | Bryan |
| Contributor Guidelines | Jeffrey |
| GitHub wiki | Everyone |

- Agreed that Bryan, Wayne and Tevita will resolve the outstanding merge conflicts and front-end contribution.
- Agreed that Mansher takes the front-end dietary filter as part of wrapping up A1.
- Agreed that improving code readability and maintainability is everyone's responsibility, not a single owner's.
- Identified that test coverage is incomplete. A test case is needed for every functionality, and existing tests should be improved. Known gap: the virtual cart add and remove functions.
- Agreed that everyone generates A2 ideas before Monday, to be raised as issues on GitHub. Not every issue needs to be completed during A1, and a suitable number should be left open for the next team.

### Actions

| Action | Owner |
|---|---|
| Write the README | Bryan |
| Write the Contributor Guidelines | Jeffrey |
| Maintain the GitHub wiki | Everyone |
| Resolve merge conflicts and complete the front-end contribution | Bryan, Wayne, Tevita |
| Fix the Sonar setup | Taka |
| Begin Snyk configuration and review its pull requests | Taka |
| Implement the front-end dietary filter | Mansher |
| Add test cases for the virtual cart add/remove functions | Everyone |
| Review and improve existing test cases | Everyone |
| Generate A2 issue ideas and add them to GitHub | Everyone, before Monday |

---

## 16th August 2026, 2:00 PM (online)

**Absences:** Tevita

### Agenda
- Project discussion

### Deadlines discussed
- Assignment 1 due 21 August 2026, 6:00 PM

### Decisions and completed items
- **Added a documentation channel** to the team's communication tools, so documentation problems can be raised and resolved separately from general project discussion.
- Agreed that Tevita takes issue #47, limiting the number of basket rows to the number of filtered products available.
- Remaining A1 work assigned across the team, covering test coverage on both halves of the application, the contributor guidelines update, and the CSS refactor.

### Actions

| Action | Owner |
|---|---|
| Frontend test coverage | Mansher |
| Backend test coverage | Wayne |
| Contributor guidelines update | Jeffrey |
| `index.css` refactor with section headers | Bryan |
| Basket row limit (#47) | Tevita |