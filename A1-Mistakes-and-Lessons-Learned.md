The team is learning the required GitHub workflow during this project. Where we got something wrong, we record it here honestly, along with why it happened and what we changed so it doesn't happen again.
 
## Log

### 6th August 2026: Pull requests merged without a formal approving review

**What happened:** Two pull requests were merged after a team member left a comment on them, but without an approving review being submitted through GitHub's review interface.

**Why:** Two causes combined. First, a misconception that commenting on a pull request was equivalent to approving it, the team did not realise that "Approve" is a distinct action under **Files changed → Review changes**, and that a comment carries no approval status. Second, not all members had permissions that allowed them to complete a review and merge, so the review step was worked around rather than completed.

**Impact:** No harm to the codebase, both changes had been read by another member and were correct, but the prescribed review workflow was not followed and the approvals are not recorded in the pull request history.

**Corrective actions:**
1. Repository permissions were raised so that every member can submit reviews and merge once approval is given.
2. Clarified at the Week 3 meeting that approval means submitting a review with the **Approve** option selected; a comment alone is not approval.
 
Things the team agreed to be careful about, based on the workflow requirements:
 
- Don't commit directly to `main`, always branch from `main` on your fork.
- Don't start work on an issue before it has been approved and you have claimed it.
- Don't open a pull request without an associated issue.
- Don't merge your own pull request without another member's approving review.
- Don't title a pull request with just an issue number, describe the actual change.
- Squash commits and resolve conflicts before merging, not after.
- Rebase onto `upstream/main` regularly rather than at the end of a long running branch.
- Only one claimed open issue per person at a time.
---
### 6th August 2026 - Issue closed accidentally when a pull request was merged

**What happened:** Issue was closed automatically when pull request was merged, even though the work described in the issue was not finished.

**Why:** The pull request referenced the issue using a closing keyword in its description. GitHub treats these keywords as an instruction to close the linked issue the moment the pull request merges into the default branch. The pull request only covered part of the issue, so the closure was premature.

**Impact:** The issue disappeared from the open list and the remaining work was briefly untracked. This was before coding stage, so no code was affected.

**Corrective actions:**
1. Reopened documentation issue and added a comment recording why it was closed early and what work remains.
2. Agreed that closing keywords (`closes`, `fixes`, `resolves`) are only used when a pull request completes an issue in full. 
3. Agreed that large issues are split into smaller issues up front, so that each pull request maps to exactly one issue it can genuinely close.
---
### 7th August 2026 - Creator of pull request accidentally merged the request themselves

**What happened:** A team member accidentally merged a pull request themselves without the required approval from another team member.

**Why:** Miscommunication made the team workflow not understood by all team members. Also, the pull request status was not clearly communicated to the team, so other members were not aware that the pull request was up and ready for review and approval at the time.

**Impact:** The pull request was merged without following the agreed upon approval process. This briefly disrupted team coordination, as other members were never provided the opportunity to review the pull request prevent this mistake.

**Corrective actions:**
1. Created a shared communication channel where team members post their pull requests whenever they create one, so others are aware when one is ready to be reviewed.
2. Team meeting to recall that the pull request owner must wait for another team member to review and approve their request before its merged. In addition, made it clear that the pull request creator should not merge their own requests.
---
### 13th August 2026 - Merged code that failed to compile

**What happened:** While testing and merging subsequent pull requests, a false positive during testing resulted in a merge that caused the main repository to have a compilation error.

**Why:** During code review testing, the backend database was not restarted after resolving some merge conflicts. As a result, the testing environment was based on the codebase state before the conflicts were introduced, leading to a false postiive test result.

**Impact:** Code that was in the main workspace had a compilation error, requiring development to be temporarily paused to identify the cause of the problem.

**Corrective actions:**
1. Created a bug issue to immediately solve the code compiling error.
2. When resolving future merge conflicts, ensure that both the backend and frontend servers are restarted so that testing is done in the correct state.
---

### 18th August 2026 - Merge commit created instead of rebasing

**What happened:** While updating the contributor guidelines, `git merge upstream/main` was run instead of `git rebase upstream/main`. This created a new merge commit (`bb7f9c6`) rather than replaying the work on top of the latest `main`, which does not follow the workflow set out in the assignment specification. The commit appears empty because the incoming changes were overwritten during conflict resolution.

**Why:** The difference between merging and rebasing when bringing a branch up to date was not fully understood. Merge was the more familiar command, and the consequence, an extra merge commit and a tangled history rather than a linear one, was not obvious until after the fact.

**Impact:** No work was lost, but the commit history contains a merge commit that the prescribed workflow is designed to avoid, and the commit itself carries no changes.

**Corrective actions:**
1. Agreed to use `git rebase upstream/main` rather than `git merge upstream/main` when updating a feature branch, so history stays linear.
2. Agreed to rebase regularly during a piece of work rather than only at the end, so conflicts are resolved a few at a time and are less likely to result in changes being overwritten.

---
### Throughout the project: Changes committed without an associated issue

**What happened:** On several occasions, small changes were committed directly to `main` on the upstream repository without an issue being created first and without going through the prescribed workflow. These changes should have been made on a feature branch in the contributor's own fork and submitted as a pull request for review before being merged. The changes themselves were mostly minor documentation edits, configuration tweaks, and one line fixes, but the specification requires all code and documentation contributions to be associated with an open issue and to pass through peer review.

**Why:** The overhead of creating an issue felt disproportionate to the size
of the change, particularly when the fix was obvious and took a couple of
minutes. It was easier to commit the change while it was in front of us than
to stop, write it up, wait for it to be approved, and claim it. 

**Impact:** No harm to the codebase, and the changes themselves were correct.
However, the work is not traceable through the issue tracker.

**Corrective actions:**
Agreed that an issue is created for every contribution regardless of size,
   including documentation and configuration changes, and that a small change
   is not a reason to skip the step.