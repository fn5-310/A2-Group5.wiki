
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

After the issues with SonarCloud (see A2 Mistakes during Development), there were refactors that were required, as code coverage was only around 65% and with 53 issues, as shown from the images below:

<img width="663" height="320" alt="image" src="https://github.com/user-attachments/assets/51f03375-5eec-4b21-ac99-5c5c298a2089" />
<img width="660" height="343" alt="image" src="https://github.com/user-attachments/assets/4b5f57e0-9afe-4bf7-a18f-f582b6616cf9" />

There were many cases for which the cause was repeated, e.g. cookie header names being repeated, or `System.err.println` utilisation instead of using a logger. Once the majority of the features have been added, we made a major refactoring PR to address most of the issues ([#111](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/pull/111)). After this, the total number of issues went down to 4, and the code coverage went up to 91%, above the 80% cutoff. The SonarCloud statistics and figure are shown from the images below.

<img width="780" height="441" alt="image" src="https://github.com/user-attachments/assets/11d19cbe-307d-4b85-adf3-9d628100e11e" />
<img width="1123" height="422" alt="image" src="https://github.com/user-attachments/assets/47859359-1f20-41f3-b9e6-88202b1e455a" />
<img width="1137" height="423" alt="image" src="https://github.com/user-attachments/assets/504dc6d8-2009-4169-867f-7d2fca25213e" />
<img width="795" height="407" alt="image" src="https://github.com/user-attachments/assets/b7c8871c-30a1-4be1-bc6d-c686c16e7df1" />
<img width="1160" height="559" alt="image" src="https://github.com/user-attachments/assets/144802ad-15ac-4b8d-bc11-bf87817338ea" />





