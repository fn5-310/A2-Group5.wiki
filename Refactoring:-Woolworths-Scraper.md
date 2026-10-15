<h2>Refactor: Splitting the Woolworths Scraper</h2>

<h3>What was changed</h3>

<p><code>WoolworthsScraper</code> had grown to 683 lines with five jobs in one class: managing the guest session, building GraphQL requests, reading search results, reading product pages and collecting dietary tags. Its tests had to subclass the scraper and override protected methods to fake the network, so every test ran through the whole class.</p>

<p>We split it into a new <code>scraper.woolworths</code> package:</p>

<table>
<tr>
<th>Class</th>
<th>Responsibility</th>
</tr>
<tr>
<td><code>WoolworthsScraper</code></td>
<td>Coordinator implementing <code>SupermarketScraper</code>: paging and combining the pieces below</td>
</tr>
<tr>
<td><code>WoolworthsSession</code></td>
<td>Guest token, refresh before expiry, store selection, retry after rejection, store checks</td>
</tr>
<tr>
<td><code>WoolworthsRequests</code></td>
<td>Every endpoint, header, GraphQL query and variable</td>
</tr>
<tr>
<td><code>WoolworthsProductParser</code></td>
<td>Search JSON to <code>ProductInfo</code>, sizes and member prices (pure functions)</td>
</tr>
<tr>
<td><code>WoolworthsProductDetailParser</code></td>
<td>Ingredient and allergen text from product pages</td>
</tr>
<tr>
<td><code>WoolworthsDietaryTags</code></td>
<td>Vegan, vegetarian and organic filtered searches</td>
</tr>
<tr>
<td><code>HttpTransport</code></td>
<td>One-method interface for sending requests</td>
</tr>
</table>

<p>Behaviour is unchanged. The original scenario tests (store changes, paging, session refreshes, product details) still pass, and <code>WebScraperService</code> only needed a new import.</p>

<h3>How maintainability improved</h3>

<ul>
<li><strong>Single responsibility:</strong> each class has one reason to change, and the largest is now 234 lines instead of 683.</li>
<li><strong>Localised change:</strong> knowledge of the API's shape lives in <code>WoolworthsRequests</code>, and the response formats live in the two parsers.</li>
<li><strong>Testability:</strong> the parsers and requests are tested directly against recorded responses, with no fakes. Scraper tests now pass a fake <code>HttpTransport</code> into the constructor instead of subclassing, so <code>WoolworthsScraper</code> is <code>final</code>. Shared fixtures live in <code>WoolworthsFakes</code>. The suite went from 25 to 36 smaller tests, each grouped with the class it checks.</li>
<li><strong>Encapsulation:</strong> session state (token, current store, pinned store key) is private to <code>WoolworthsSession</code>, where it used to be protected fields that any subclass could change.</li>
</ul>

<h3>Examples of changes that are now easier</h3>

<ul>
<li><strong>Woolworths renames a response field</strong> (e.g. <code>sellingPrice</code>): edit <code>WoolworthsProductParser</code>, update a fixture and run its tests. No session or network code is involved.</li>
<li><strong>A new price tag type</strong> (e.g. multi-buy pricing): add a method next to <code>extractMemberPrice</code> and unit test it with a small JSON snippet.</li>
<li><strong>Guest sessions change</strong> (e.g. a header token instead of a cookie): only <code>WoolworthsSession</code> changes.</li>
<li><strong>A new dietary filter</strong> (e.g. gluten free): one line in <code>WoolworthsDietaryTags</code>.</li>
<li><strong>Logging or rate limiting for every request:</strong> write a new <code>HttpTransport</code> implementation. The scraper is untouched.</li>
</ul>