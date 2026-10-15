# Mistakes During Development

This page documents instances of not following the intended workflow during development. The issue is noted, as well as the action taken to ensure that it doesn't happen again.

---

## Not fixing SonarCloud at the beginning

When we took over the project, SonarCloud was not running properly. At the time, we assumed this would be an easy fix and prioritised other work, however it turned out to be a much bigger problem than expected.

There were two underlying issues. Firstly, the previous group had an issue with test coverage in SonarCloud, where frontend test cases were not being picked up, so the reported coverage did not reflect the tests that actually existed. Secondly, our team repo had an invalid secret key, which prevented the SonarCloud analysis from running correctly.

Because this wasn't addressed early, PRs were being reviewed without reliable quality gate feedback. Once the scale of the problem was recognised, the team investigated both issues, configured SonarCloud to correctly include frontend test coverage, and replaced the invalid secret key. In hindsight, verifying that CI and code analysis tooling worked should have been one of the first tasks when taking over the project.

---

## Accepting pull requests with improper details

On one occasion, a pull request was accepted without proper details in its description. Maintaining good documentation within pull requests is important for keeping a clear and useful git history, as it allows anyone looking back to understand what was changed and why.

This only happened once, and was an easy fix, as the pull request description was edited afterwards to follow the proper template and include the required documentation. The team was reminded to check that the PR template has been properly filled out before approving a pull request.

---

## Making a pull request in the incorrect repository

A pull request was made in the incorrect repository. This was due to confusion surrounding the workflow for A2, particularly regarding which repository changes should be made to and where pull requests should be opened.

This was quickly brought to the team's attention, and the workflow was clarified so that everyone was on the same page. Since then, the proper workflow has been maintained.

---

## Not properly labelling issues and not including dependent issues

Some issues were created without labels, or with incorrect labels, and did not reference the issues they depended on. Using labels makes the git history cleaner and the issue board easier to navigate, while linking dependent issues makes it clear which tasks need to be completed before others can begin.

This was an easy fix, as the team went through any unlabelled or improperly labelled issues and assigned them the correct labels. Team members were also reminded to include dependent issues when creating new ones.

---

## Potential Improvements

Although these weren't explicitly required by the assignment, the project may have benefited from the following:

### Verifying tooling at handover

When taking over an existing project, checking that SonarCloud, CI pipelines and repository secrets are working correctly should be done before starting on new features. This would have caught the coverage and secret key issues early, rather than after development had already begun.

### Stricter PR review checklist

Having a clear checklist for reviewers, such as confirming the PR template is filled out, the correct repository is targeted, and a linked issue exists, would make it less likely for improperly documented pull requests to be accepted.

### Labelling guidelines

Documenting what each label means and when it should be used would make labelling more consistent across team members, and reduce the need to go back and fix labels later.