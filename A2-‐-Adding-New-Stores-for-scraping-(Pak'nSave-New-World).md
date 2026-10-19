The instructions below outline how one can add new stores to the catalogue. As per `/server/src/main/resources/scrape_targets.json`, the structure for each store within a supermarket is as shown below:
```
{
    "store_name": "Royal Oak",
    "address": "691 Manukau Road, Royal Oak, Auckland 1023",
    "region_cookie": "e1925ea7-01bc-4358-ae7c-c6502da5ab12",
    "latitude": -36.91004274731704,
    "longitude": 174.77460064793365
}
```
While the store name and address are simple enough to find (and by extension, the latitude and longitude), the region cookies requires first visiting the website for manual extraction.
<img width="960" height="475" alt="image" src="https://github.com/user-attachments/assets/8e3561ed-d3cd-4b36-9182-a57dfc818664" />

Before attempting to change the store, one should look at the network tab of the developer tools for the tab. Changing the store results in a series of requests, but you should find the one that looks like a UUID, as shown below:

<img width="960" height="491" alt="image" src="https://github.com/user-attachments/assets/cfb76a3a-e0d1-4803-86cd-04616a3ba019" />

If the endpoint starts with `https://api-prod.paknsave.co.nz/v1/edge/cart/store/`, the link is correct. The UUID is the region cookie, which can be put into the json as the previous format, and all prices retrieved will follow that store's regional pricing.

