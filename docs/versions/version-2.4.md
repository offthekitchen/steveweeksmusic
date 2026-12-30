# Version 2.4

**Status:** In progress
**Base:** main (after version 2.3)

## Summary
A public Copyright page states ownership, how to ask permission, and that the works may not be used to train or operate AI systems. The footer links to that page. Public pages carry machine-readable no-AI tags, and known AI crawlers are turned away in robots.txt while ordinary search indexing stays allowed. Artist revenue and expense links from the Artist Report open maintenance lists that total the same dollars as the report. Expense Maintenance opens Product on ALL, so an artist-only search returns every product for that artist. Review Maintenance can associate an optional product with a review and search by that product. Unavailable Date Maintenance can search previous-year records and delete the listed Old Records or Booked Date rows after a confirmation that shows the count.

## Changes

### Features
- **copyright-page** (version2.4-feature-copyright-page): Copyright notice, footer link, public no-AI meta tags, and AI-crawler rules.
  - What changed:
    - `copyright.php` shows the copyright notice, a permission contact (`steve@steveweeksmusic.com` and the contact page), and the AI-training and voice/style-cloning prohibition.
    - The footer keeps its existing copyright paragraph and adds a Copyright link to that page.
    - The shared public header adds `noai`, `noimageai`, and `tdm-reservation` meta tags.
    - `robots.txt` still allows general crawlers except `/PressKit/`, and disallows GPTBot, ChatGPT-User, OAI-SearchBot, Google-Extended, Google-CloudVertexBot, ClaudeBot, anthropic-ai, CCBot, FacebookBot, Meta-ExternalAgent, Applebot-Extended, Bytespider, Amazonbot, PerplexityBot, cohere-ai, Diffbot, and ImagesiftBot.
  - Why: Visitors and compliant crawlers need one clear reservation of Steve Weeks Music's works, including a ban on AI training and voice or style cloning, while performance schedules remain available to ordinary search engines.
- **review-product-id** (version2.4-feature-review-product-id): Review Maintenance can store and search an optional product on a review. Depends on offthekitchen `version1.6-feature-review-product-id`.
  - What changed:
    - Review Maintenance shows a Product dropdown after Song, using the same ALL/blank pattern as CD. A blank choice saves as no product. Choosing a product filters search, and Edit Product appears when a product is selected.
    - The shared review datalayer reads and writes `REVIEW.PRODUCT_ID` and can filter by `productId`.
    - Public Reviews, CD, and Song pages are unchanged. The Expense/Revenue Product dropdown is unchanged.
  - Why: Reviews can already be tied to an artist, CD, or song. This adds the same optional link to a product so maintenance can record and find that association.
- **old-unavailable-dates** (version2.4-feature-old-unavailable-dates): Unavailable Date Maintenance can find previous-year records and delete the listed Old Records or Booked Date rows after confirmation.
  - What changed:
    - The maintenance form has an OLD RECORDS checkbox. Search with that box checked keeps records whose `UNAVAILABLE_DATE` year is earlier than the server year. Current-year and future-year dates stay out of that list.
    - OLD RECORDS combines with Reason, Start Date, and Booked Date. One match still opens for edit. Two or more matches show the results list and a Delete All button.
    - Delete All opens a confirmation dialog with the listed record count, Delete Records, and Cancel. Cancel leaves the records unchanged. Delete Records deletes the records in that list and reports how many succeeded and failed.
    - Booked Date Delete All uses the same confirmation and deletes only the records in the current list.
  - Why: Previous-year unavailable dates can be cleared without removing current or future dates, and a bulk delete now asks for confirmation with the record count first.

### Bugfixes
- **artist-expense-filter** (version2.4-bugfix-artist-expense-filter): Artist filters and revenue search totals match the Artist Report. Depends on offthekitchen `version1.5-bugfix-artist-expense-filter`.
  - What was wrong:
    - Revenue Maintenance turned a blank description into a single space and then searched for descriptions that contain a space. One-word descriptions were left out, so The Travel Bugs 2026 revenue showed $385.63 instead of $417.10.
    - Expense Maintenance ignored `ARTIST_ID`. Expenses are tied to a product, and the product is tied to an artist, so the artist link listed every expense for the year.
  - What fixed it:
    - A blank or whitespace-only description is no longer a revenue search filter. Saving a blank description is unchanged.
    - Expense search accepts `ARTIST_ID`, shows an Artist dropdown on the add/search form, and keeps an expense only when its product belongs to that artist. The Artist Report expense total uses the same search.
    - The shared expense search lives in offthekitchen `ExpenseRepository.php` on `version1.5-bugfix-artist-expense-filter`.
- **expense-artist-search** (version2.4-bugfix-expense-artist-search): An artist-only expense search returns every product for that artist.
  - What was wrong: Expense Maintenance opened Product on NONE. NONE means “no product,” and an artist match requires a product, so choosing only an artist returned no rows. Choosing that artist and one product did return rows. Revenue Maintenance already opened Product on ALL.
  - What fixed it: A fresh Expense Maintenance form leaves Product on ALL. After a search that posts NONE (`0`), that option stays selected. Search rules are unchanged: an empty product does not filter, and `0` still means expenses with no product.
- **booked-date** (version2.4-bugfix-booked-date): Performance Maintenance shows a blank Booked Date when no date is booked.
  - What was wrong: An unset booked date was shown as `0000-00-00`. Clicking that value opened a calendar that could not land on a usable month. Clear emptied the field, and the empty field opened the current month. Performances that already had a booked date, and the form with no performance loaded, already worked.
  - What fixed it: Loading a performance, copying one, and drawing Booked Date now treat `0000-00-00`, blank, and null as no date, so the field is empty and the calendar opens on the current month. A real booked date is unchanged. Saving a blank booked date still stores no date.

## Test notes
- Pages to check: Copyright (`copyright.php`), Home (`index.php`), Schedule (`schedule.php`), Contact (`contact.php`), `robots.txt`
- Special setup steps: None. Confirm the Copyright page shows the current year and the AI paragraph word for word. Confirm the footer paragraph is unchanged and its Copyright link opens the new page. View source on a public page and confirm `noai`, `noimageai`, and `tdm-reservation`. Confirm `robots.txt` still lists the sitemap and `Disallow: /PressKit/` for general crawlers, and `Disallow: /` for each AI crawler above.
- Artist finance pages to check: Revenue Maintenance, Expense Maintenance, and the Artist Report for The Travel Bugs in 2026 (`ARTIST_ID=2`, `YEAR=2026`). Revenue total $417.10, including ADJUSTED ($1.47) and F ($30.00). Expense total $24.67 (two rows). Expense search with artist set to all still returns the full 2026 list. Deploy the offthekitchen `version1.5-bugfix-artist-expense-filter` expense search with this site change.
- **product-report-filters** (version2.4-bugfix-product-report-filters): Product Report Category layout and ALL totals.
  - What was wrong:
    - The Category label and dropdown always stacked, including on desktop, while Year and Product sat side by side and stacked only on a phone.
    - Choosing ALL for Category sent `-1` into the top Expenses query, so expenses showed `$0.00` while revenue still showed.
    - Choosing ALL for Product sent `0` into the top Revenue and Expenses queries, which means “no product.” The headline matched only the NO PRODUCT row and disagreed with Product Data, Yearly Summary, and the maintenance links.
  - What fixed it:
    - The Category filter uses the same desktop and phone row as Year and Product. Maintenance category dropdowns still print their own label.
    - The top Revenue and Expenses summary applies Year, Category, or Product only when the selected value is greater than 0, the same rule Product Data and Yearly Summary already used.

## Test notes
- Pages to check: Copyright (`copyright.php`), Home (`index.php`), Schedule (`schedule.php`), Contact (`contact.php`), `robots.txt`, Product Report (`admin/ProductReport.php`), Expense Maintenance (`admin/ExpenseMaintenance.php`), Revenue Maintenance (`admin/RevenueMaintenance.php`), Performance Maintenance (`admin/PerformanceMaintenance.php`), Unavailable Date Maintenance (`admin/UnavailableDatesMaintenance.php`), Availability (`Availability.php`)
- Expense artist search: On Expense Maintenance, Product shows ALL before a search. The Travel Bugs alone returns expenses for every product of that artist, including Found It!. That artist plus Found It! returns only that product. Product NONE with no artist returns only expenses with no product, and NONE stays selected. A vendor with Product left on ALL includes expenses that have a product. Revenue Maintenance still opens Product on ALL, and an artist-only revenue search still returns that artist’s revenues.
- Special setup steps: None. Confirm the Copyright page shows the current year and the AI paragraph word for word. Confirm the footer paragraph is unchanged and its Copyright link opens the new page. View source on a public page and confirm `noai`, `noimageai`, and `tdm-reservation`. Confirm `robots.txt` still lists the sitemap and `Disallow: /PressKit/` for general crawlers, and `Disallow: /` for each AI crawler above. On the Product Report, confirm Category sits beside its label on desktop and stacks on a phone. With Product “Found It!”, Year ALL, and Category ALL, expenses are greater than `$0.00`. With Category “Colorado Sessions”, Year ALL, and Product ALL, the top totals match Product Data and Yearly Summary, not only the NO PRODUCT row.
- Booked Date: On Performance Maintenance, open a performance with no booked date (such as 404 or 886). The field is blank, and clicking it shows the current month. Open a performance with a booked date (such as 892, `2026-12-31`) and confirm that date still opens on its own month. With no performance loaded, and after Copy, Booked Date is blank and opens on the current month. Save with Booked Date left blank, reload, and confirm it is still blank.
- Review product: On Review Maintenance, open review 1 and confirm Product shows Oddities. Search with Product Oddities and confirm that review is returned. Open a review with no product and confirm Product stays on ALL. Save a product, reload, then clear it and save again. Confirm Reviews, CD, and Song pages still load. Deploy offthekitchen `version1.6-feature-review-product-id` with this site change.
- Old unavailable dates: On Unavailable Date Maintenance, check OLD RECORDS and Search. Confirm the list contains only dates from years before the server year. Combine OLD RECORDS with Reason, Start Date, or Booked Date and confirm every listed record matches all selected filters. With two or more matches, click Delete All, confirm the dialog shows the listed count, then Cancel and confirm nothing was deleted. Search so that one record returns and confirm the edit form opens with no Delete All button. Search Booked Date and confirm Delete All uses the same confirmation and would delete only the listed records. Confirm a normal search with neither checkbox still lists matches and does not show Delete All. Confirm the public Availability page still loads.
