## Overview
Our project has Snyk integrated to automatically detect security vulnerabilities in dependency files. The integration runs automatically with each pull request, allowing any vulnerabilities to be detected during development workflow.

## Current Status
As of 21<sup>st</sup> August 2026, Snyk reports 10 issues in this project. All of these issues are associated with dependencies in `server/pom.xml`. No issues have been identified in `client/package.json`.

Although 3 of the flagged issues have been categorised as "fixable", none of them are able to be resolved through Snyk in this repository. Additionally, all of the current issues cannot trigger Snyk's automatic pull request fix feature, as these are not vulnernabilities with automated fixes supported by Snyk.

**Note:** With the assignment brief considered, our team has considered manually fixing vulnerabilities as a low priority in this project.

### Externally Managed Vulnerabilities:
The following snippet shows the issues classified as fixable:<br>
<img width="700" height="270" alt="image" src="https://github.com/user-attachments/assets/d2a2dd7c-fd55-4ca5-b178-ae0dbd5f414d" />

While the issues are identified as fixable, Snyk is unable to execute the solution. This is because the associated dependencies are managed externally and its version is outside the scope of this repository.

Hovering over the upgrade button leads to this pop-up:<br>
<img width="400" height="110" alt="image" src="https://github.com/user-attachments/assets/3f4ed4fc-8d76-4a08-a6c3-b6e550cb37e2" />

### Unsupported Snyk Vulnerabilities:
The following snippet shows the unsupported vulnerabilities:<br>
<img width="700" height="380" alt="image" src="https://github.com/user-attachments/assets/70338c24-6a64-495a-97fd-ed17a1196500" />

