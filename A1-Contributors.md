<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>All contributors are students in SOFTENG 310 at the University of Auckland, Semester 2, 2026.</p>

| Name | GitHub username | Role in the team |
|---|---|---|
| Taka | `Takahiro-uni` | Licence, floating support across tasks |
| Mansher | `MansherB` | Wiki documentation |
| Tevita | `taka052` | Feature request / issue templates |
| Wayne | `WayneTian0929` | Bug report template |
| Bryan | `SimonB-Engineer` | README |
| Jeffrey | `JeefJerky` | Contributor guidelines |


<blockquote>
<p>Roles above describe the <strong>documentation</strong> task each member owned. Everyone contributes code, reviews pull requests, and takes part in issues.</p>
</blockquote>

## Contributions

Contributions are listed by member, with the associated issue numbers. Where more than one person worked on an issue, all contributors are listed.

### Takahiro: 
- **Documentation:** Licence (#1), added `refactor` and `test coverage` labels and documented them in the contributor guidelines (#51, #52)
- **Backend:** Seed data, 30-50 NZ grocery items across Woolworths, PAK'nSAVE and New World, with dietary tags (#10)
- **Tooling:** Sonar suite integration for continuous static analysis (#21), Snyk setup

### Mansher: 
- **Documentation:** Wiki setup and wiki pages (#1)
- **Backend:** Product search endpoint with name and dietary tag filtering (#14)
- **Frontend:** Dietary filter checkbox grid (#32)
- **Testing:** Unit tests for previously untested frontend components, hooks and utilities (#59)

### Tevita: 
- **Documentation:** Feature request and issue templates (#1)
- **Frontend:** Product display container component (#31)
- Stopped more basket rows being added than there are filtered products available (#47)

### Wayne: 
- **Documentation:** Bug report template (#1), fixed template detection so it appears when creating an issue (#13)
- **Backend:** Cart price comparison across supermarkets, including stock availability and cheapest basket logic (#15); unit tests for backend services and DTOs (#60)
- **Frontend:** Virtual cart display with add and remove quantity (#33)

### Bryan: 
- **Documentation:** README (#1), relocated the bug report template to the correct folder (#11)
- **Backend:** Initial Spring Boot project setup, Java 17, package structure (#6); fixed server-side compilation failure (#38)
- **Frontend:** Initial Vite + React project setup in `client` (#16), automatic cleanup of empty basket rows on filter change and comparison (#48), basket content persists on different sessions (#74)
- **Maintainability:** Section headers and grouped styles in `index.css` (#66), refactored `App.jsx` into single-purpose components, separating data fetching, cart state and basket sync (#53)

### Jeffrey: 
- **Documentation:** Contributor guidelines (#1)
- **Backend:** JPA entity models, `Product`, `StorePrice` and related entities, with initial example rows (#9)
- **Frontend:** Prevented duplicate product entries across basket rows (#44)

## Contributions by feature

| Feature | Issues | Contributors |
|---|---|---|
| Project documentation | #1 | Whole team |
| Backend project setup | #6, #38 | Bryan |
| Data model and seed data | #9, #10 | Jeffrey, Taka |
| Issue template fixes | #11, #13 | Bryan, Wayne |
| Product search and dietary filtering | #14, #32 | Mansher |
| Cart and price comparison | #15, #33 | Wayne |
| Frontend setup and product display and refactor | #16, #31, #53 | Bryan, Tevita |
| Contributor guidelines and label documentation | #1, #51, #52 | Jeffrey, Taka |
| Basket row validation and cleanup | #44, #47, #48 | Jeffrey, Tevita, Bryan |
| Basket content persists across sesssions | #74 | Bryan |
| Frontend test coverage | #59 | Mansher |
| Backend test coverage | #60 | Wayne |
| Code readability and maintainability | #53, #66 | Bryan |
| Code quality and security tooling | #21 | Taka |

## Merge access

All team members have merge access. No pull request may be merged without an approving review from another team member. See [Project Management](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/wiki/Project-Management).

## Getting in touch

Team contribution happens in GitHub issue and pull request comments so that it is visible to everyone. Weekly meetings are recorded in [Meeting Minutes](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/wiki/Meeting-Minutes).
