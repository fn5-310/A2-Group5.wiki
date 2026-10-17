Contributions are listed below, categorised as necessary:

## Calvin Shih (`Crynner`)
- *Backend*: Implemented backend webscraper to extract data from Pak'nSave and New World.
- *Frontend*: Implemented extra toggle chips for Allergens, distinct from dietary, based on scraped data. Added support for 6 stores (Paknsave Manukau, Albany, Royal Oak, and New World Browns Bay, Albany, Queen St Metro)
- *Testing*: Added test cases for webscraper, reworked existing backend test cases
- *Documentation*: Worked on new wiki, Contributors, Adding New Stores section, Meeting Minutes, etc.
- *Other*: Implemented SonarCloud fix for code coverage, implementing JaCoCo.

## Harry Wu (`harrywu23`)
- *Backend*: Implemented item stock status for individual store locations. Added an optional per-store stock quantity and a stock status (in stock / low stock / out of stock), and updated the basket comparison so a store without enough stock of an item no longer counts as able to fill the basket. Each missing item now reports why it's missing (not sold here, out of stock, or not enough stock). Stock is treated as unknown (and available) when it isn't recorded, so the feature works alongside the webscraped data and member prices, and is ready for the scrapers to supply stock levels later. Refactored the backend to resolve the open SonarCloud issues, including replacing console output in the scrapers with SLF4J logging, reducing the complexity of the basket comparison, and replacing a string-based product cache key with a typed key.
- *Frontend*: Added stock status labels to the store comparison cards: a reason next to each missing item ("Not sold here", "Out of stock", "Only N in stock") and a "Low stock" label on items that are running low, shown alongside the existing member price labels. Fixed the frontend SonarCloud issues (nested ternaries, a redundant fragment, and badge colour contrast to meet WCAG AA).
- *Testing*: Added backend tests for the out-of-stock, insufficient-stock, low-but-sufficient-stock and unknown-stock cases, plus tests for the stock status rules and frontend tests for the new labels. Replaced a placeholder controller test and a fully commented-out test class with real tests for the product search endpoint and the model classes.
- *Documentation*: Wrote issues for the SonarCloud and Snyk fixes, and updated the Spring Boot version in the README tech stack.
- *Other*: Fixed the Snyk vulnerabilities by upgrading Spring Boot to 4.1.1 and jackson-databind to 2.21.7, as separate PRs. 
- *Use of Generative AI*: Used Claude Code (Anthropic) to help implement and test the item stock status feature, fix the SonarCloud and Snyk issues. All changes were reviewed, tested and committed by me.
## Will Jin (`willjinjin`)
- *Backend*: Implemented logic to calculate each store’s distance from the user and exclude stores outside the range set by a slider.
- *Frontend*: Implemented the user geolocation grabber method using the browser’s location API, and the distance slider for filtering stores by distance.
- *Testing*: Added test cases for the geolocation grabber and the distance filtering feature.
- *Documentation*:
- *Other*: Reviewed and merged pull requests, created issues to clear.
## Vincent Ung (`Comrademonke`)
- *Backend*: Implemented OpenAI LLM integration for recipe generation.
- *Frontend*: Added a recipe generation button and section that allows users to generate recipes using ingredients in their shopping basket.
- *Testing*: Added test cases for LLM integration and recipe generation functionality.
- *Documentation*: Updated the README with instructions for configuring the .env file and running the Woolsworth database, helped with refining the A2 mistakes during development page, filled out the meeting minutes page.
- *Other*: Worked on improving SonarQube coverage reporting and incorporating frontend test coverage into the analysis. + Fixed the sonar actions issues between group4 and fn5 organisations.

## George Talukder (`MonkePeek`)
- *Backend*: Implemented backend webscraper to extract data from Woolworths.
- *Frontend*: Implemented the everyday rewards toggle button for Woolworths items with member prices
- *Testing*: Added test cases for the Woolworths webscraper and the Loyalty card feature.
- *Documentation*: Made the refactoring wiki page covering details on the refactoring of the Woolworths scraper class, made the A2 mistakes during development page.
- *Other*: Helped fix the sonar actions issue and other sonar reliability problems, refactored the woolworths scraper class.
## Ivan Yu (`ivanyuch`)
- *Backend*: Implemented coordinates system linked to each store we are scraping.
- *Frontend*: Implemented showing user distance to stores through calculating distance by looking at user coordinates and store coordinates. Updated CSS to fit newly added sections.
- *Testing*: Added test cases for coordinates systems, calculations, and all files impacted from changes above
- *Documentation*:
- *Other*: