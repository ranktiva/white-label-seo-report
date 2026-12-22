# Data guide

What to ask for, how to read it, and the mistakes that make a report wrong.

## Exports to ask for

Give the user only the lines they need. Exports 1 to 4 and the work list make a full report. The rest add
sections.

**1. Search Console: the long view.** Performance, Search results, date "Last 16 months". Export, Download
CSV. This gives every trend and last year's figures in one go.

**2. Search Console: the month.** The same report with the date set to Compare: the report month against the
month before. Export, Download CSV. This gives the pages and searches that moved.

**3. Search Console: Google's AI results.** Performance, Search results, Generative AI. The longest period
offered, and if possible the month compared with the one before. Export, Download CSV.

**4. Google Analytics.** Reports, Acquisition, Traffic acquisition, with "Session default channel group" and
the key events column. The report month against the month before. Download as CSV. For the monthly history,
the same figures by month for the last 6 to 13 months: an exploration with month as a row does it.
If there are several key events, ask which ones are real results for the client.

For the traffic table, also: visitors, average engagement time and engagement rate for Organic Search, for
this month, last month and the same month last year.

**Optional, each adds a section or fields.** Most come from the SEO tool the user already pays for:

- **Positions:** a rank or organic keywords export with place now, place last month, searches a month and page.
- **Links:** strength, linking websites, links in total and estimated traffic value by month. New links. The
  link profile: followed or not, kinds of websites, risk.
- **Competitors:** two to five names with first-page searches this month and last, strength and new pages.
- **AI answers:** AI Overview mentions, sources and the searches that show one. Buyer questions asked in ChatGPT.
- **Google Business Profile:** views, calls, direction requests, website clicks, search terms, reviews.
- **Site health:** the page indexing report and the sitemaps report from Search Console.

Do not push for the optional ones. Mention once which sections they would add. Menu names change: if the
user cannot find one, describe what the report shows instead of insisting on the label. If the user has a
connection to these services, take the same data through it.

## Reading Search Console files

- The export is a set of files: dates, queries, pages, countries, devices, and a filters file. **Read the
  filters file first.** It states the dates and the search type.
- **Totals come from the dates file.** Never add up the queries file: Google leaves out rare searches and
  limits the rows, so that sum is too low. The gap is normal, not an error.
- **Click rate** = total clicks divided by total impressions. Never the average of the daily rates.
- **Average position:** use the figure Search Console shows. If only daily rows are available, weight
  each day by its impressions. A lower number is better. When the site starts to appear for more
  searches, the average can get worse while results improve; look at clicks before calling it a loss.
- **Months:** group the daily rows by calendar month. Drop a month at either end that is not complete.
- Rank gains and drops by **number of clicks**, not by percentage. A page that went from 2 to 6 clicks is
  not the story of the month.
- The last two to three days of data may be incomplete. If the month ended less than three days ago,
  say that the final figures may still move.
- **Brand searches:** when the client's name is a large part of the clicks, show searches with and
  without the name separately. A busy month for the brand is not an SEO gain. Rare searches are left out
  of the queries file, so call these figures "of the searches Google lists".

## Reading Google Analytics files

- The first lines may be comments with the property name and the dates. Check both.
- **Organic Search** is the row for visits from search engines. "Unassigned" is not organic.
- Analytics visits and Search Console clicks measure different things and never match. Show both, each
  with its own name, and do not try to explain the gap as an error.
- A key event is what the site recorded, for example "form sent". Do not call it a customer or a sale
  unless the user says so.

## AI traffic

Two sources, two meanings. Keep them apart.

| | Visits from AI assistants | Google's AI results |
|---|---|---|
| Where | Google Analytics, channel "AI Assistant" | Search Console, Generative AI report |
| What it counts | Visits from assistants such as ChatGPT, Gemini or Claude that Analytics recognizes | Clicks and impressions from AI Overviews and AI Mode in Google Search |
| Starts | 13 May 2026 | 18 May 2026 |
| Already counted in | All visits. Not part of Organic Search | The normal Search Console totals, and Organic Search in Analytics |
| Limits | Some visits arrive without a source and are missed, so the real number is probably higher | AI Overviews and AI Mode are one figure. No list of searches, no position |

Rules:

- **Never add the two together,** and never add Google's AI clicks to the Search Console total. They are
  inside it.
- **No comparison with last year** until there is data for the same month last year. Write "Not available".
- Small numbers stay small. "31 visits, up from 19" is honest. "Up 63%" on its own is not.
- An appearance in an AI answer is not a visit. Say "shown" for impressions and "clicked" for clicks.
- If the Bing AI report is supplied, it shows how often pages were cited. It is not traffic.
- If the user has no AI data, leave the section out and mention in the private notes how to get it.

## Reading figures from other tools

- Every tool has its own strength score and its own keyword list. Call the score "strength, from 0 to 100",
  never by a rival tool's name for it, and say once that the numbers differ from Google's.
- Never mix two tools in one table.

## Changes

- Change in percent = (this period minus earlier period) divided by the earlier period.
- When the earlier figure is zero, or both figures are under 20, show the two numbers and no percentage.
- Months have 28 to 31 days. When a change is under 5% and the months differ in length, compare the daily
  average before calling it a rise or a fall.
- For a seasonal business, last year is the fairer comparison. Lead with it.
