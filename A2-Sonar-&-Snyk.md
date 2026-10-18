
## Snyk
As shown from the image below, Snyk was configured for new vulnerabilities.
<img width="735" height="304" alt="snyk new vulnerabilities toggled on" src="https://github.com/user-attachments/assets/ce7c3a01-d84e-4064-b8b2-1350dddcbf39" />

It should be noted that for the duration of A2, there were CI checks on PR and comments submitted, as shown below. These were automated messages, and generally we had no reason to assume there were any vulnerabilities.
<img width="926" height="326" alt="image" src="https://github.com/user-attachments/assets/b33db93d-25db-441d-884f-c68e8dc0932a" />

However, looking at our own Snyk instance we saw that there were issues, e.g. the critical shown below:
<img width="678" height="218" alt="image" src="https://github.com/user-attachments/assets/0fbb3fcd-c422-44ee-ace8-9ea767681476" />

This had to be fixed, therefore [#112](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/pull/112), [#113](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/pull/113) and [#117](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/pull/117) were made to remedy this.

After all the fixes, there is only 1 notable vulnerability (with 3 transitive issues) which has no supported fix, so it remains as is. This is shown from the images below:
<img width="738" height="307" alt="image" src="https://github.com/user-attachments/assets/3335aaa2-0e1b-48d3-bbe1-5f30a6a9594c" />
<img width="902" height="167" alt="image" src="https://github.com/user-attachments/assets/399f6e8f-f038-44ac-811d-8f87871ae3f7" />

---
## SonarCloud



