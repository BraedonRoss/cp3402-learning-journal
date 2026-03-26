# Week 7

## Learning Activities & Resources
This week I wrote original PHP code to demonstrate core language features, building a two-page BudgetBites site that displays meal deals and restaurant information. I used Claude and YouTube tutorials for specific PHP concepts, and also drew on some prior PHP experience.

- YouTube: PHP tutorials for specific concepts
- Claude (AI assistant) for PHP queries
- PHP Documentation: https://www.php.net/docs.php

## Estimated Hours
2 hours

## Content Insights
Building the BudgetBites PHP site gave me a chance to use the following PHP features in a practical context:

**Echo** — used throughout both pages to output HTML dynamically from PHP, for example printing deal names, prices and formatted strings directly into the page structure.

**If/else** — used to display a "Budget Pick" badge on meals under $10 in `index.php`, and to show different savings messages depending on discount percentage in `deals.php`. Also used to display a different summary message depending on how many deals were under $10.

**Foreach** — used to loop over the array of featured meals in `index.php` and render a card for each one, and again in `deals.php` to list all deal expiry times.

**For** — used in `deals.php` to loop through deals with a numbered index, displaying each as a ranked "Top Pick" with its position number.

**While** — used in `deals.php` to count how many deals were priced under $10 by iterating through the array manually with an index counter.

**Functions with parameters** — several functions were written including `renderStars($rating)` to output a star rating as HTML, `formatPrice($price)` to format numbers as dollar amounts, `displayCard($deal)` to render a full deal card, and `savingsMessage($originalPrice, $dealPrice)` to calculate and display a discount percentage.

**Include** — `header.php` and `footer.php` were created as shared files and included at the top and bottom of both `index.php` and `deals.php`, meaning the navigation and footer only needed to be written once.

The include feature was probably the most immediately useful thing I learned. Being able to write a header once and reuse it across multiple pages is something that directly reduces repetition and makes updates much easier.

## Career/Employability/Learning Insights
Coming from mostly front-end work, PHP was interesting because it shifts some of the logic to the server side. Rather than just displaying static content, the page is being built dynamically before it reaches the browser. I can see how useful this becomes at scale, especially for things like pulling data from a database and rendering it into a page. It also helped me understand WordPress a lot better since WordPress is built on PHP, so the templating and include patterns I used this week are essentially what WordPress is doing under the hood with its template files.

## PHP Files
- `index.php`
- `deals.php`
- `header.php`
- `footer.php`
