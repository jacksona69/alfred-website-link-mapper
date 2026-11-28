# Website Link Mapper for Alfred 6

A free, open-source Alfred workflow for crawling websites, visualising internal link relationships, auditing contextual links, identifying new linking opportunities and comparing changes between saved crawls.

Website Link Mapper helps website owners, developers and SEO professionals investigate how pages connect, identify overlooked content and monitor improvements to their internal linking structure.

Everything runs locally on your Mac, with no AI services, API keys or subscriptions.

<img width="1505" height="857" alt="CleanShot 2026-11-28 at 22 16 50" src="https://github.com/user-attachments/assets/2c323a55-ab6c-4fc1-9ba3-2f902e63401d" />

## Requirements

- macOS 12 Monterey or later.
- Alfred 6 with the Powerpack.
- Python 3.9 or later.
- A modern web browser with JavaScript enabled.

The workflow uses Python's standard library and requires no additional Python packages. It automatically looks for suitable Python installations, including Homebrew installations.

If you encounter SSL certificate errors using a Python installation from python.org, run the supplied `Install Certificates.command`.

## Installation

1. Download `Website-Link-Mapper-v0.7.0.alfredworkflow` from the latest release.
2. Double-click the downloaded file to import it into Alfred.
3. Open Alfred and type `linkmap`.

If upgrading from an earlier version, retain your existing workflow customisations when Alfred offers the option.

The workflow retains its existing bundle identifier and storage locations, allowing you to upgrade without losing saved crawls or configuration.

## Getting started

1. Open Alfred and type `linkmap`.
2. Enter the website address you want to crawl.
3. Configure the maximum crawl depth and page request limit.
4. Start the crawl.

The workflow defaults to HTTPS if you omit the protocol.

The default maximum crawl depth is 10, with a page request limit of 350.

Once the crawl completes, the workflow automatically opens the interactive report in your default browser.

To reopen a previous crawl, select it from the saved crawls list and choose **Open map**.

## Report views

Website Link Mapper provides four complementary report views:

| View | Purpose |
| --- | --- |
| **Graph** | Visualise internal link relationships and investigate individual pages. |
| **Audit** | Analyse incoming and outgoing links across the website. |
| **Suggestions** | Identify potential contextual linking opportunities. |
| **Compare** | Investigate changes between two saved crawls and track previous recommendations. |

Switch between views using the controls at the top of the report.

## Graph

The interactive graph visualises the internal link structure of your website.

### Graph modes

- **Crawl depth:** Visualise pages according to their shortest recorded click distance from the starting page.
- **All links:** Display relationships that match the selected filters.
- **Focus on page:** Concentrate on the direct incoming and outgoing relationships of an individual page.

### Exploring the graph

- Search for pages by title or URL.
- Select a page to inspect its incoming and outgoing links.
- Filter by link direction and placement.
- Exclude menus, headers and footers to concentrate on editorial connections and unclassified links.
- Inspect anchor text, recorded link occurrences, page status, canonical URLs, redirects and review flags.
- Drag individual nodes to reposition them.
- Pan, zoom and fit the graph to the available space.

Incoming, outgoing and reciprocal relationships use different colours to make their direction easier to identify.

The Focus on page view limits the number of directly displayed neighbours to keep the graph readable. The accompanying sidebar provides access to additional relationships.

## Audit

The Audit view provides a searchable, sortable table of crawled pages and their internal link relationships.

It is particularly useful for identifying pages that receive few or no contextual links from other pages.

### Audit features

- Incoming and outgoing relationship counts.
- Incoming and outgoing Content link counts.
- Unclassified relationship counts.
- Page titles and URLs.
- Crawl depth and HTTP status.
- Recorded issues and review flags.
- Search, filters and configurable columns.
- Sortable column headings.
- Direct access to individual pages in Graph.
- CSV export.

The default sorting prioritises pages with the fewest incoming Content relationships, followed by outgoing Content relationships and page title.

Select column headings to change the sorting order. Use **Reset** to restore the default configuration.

CSV exports reflect the active filters, sorting and selected columns, with page titles and URLs in separate fields.

## Link placements

Website Link Mapper categorises internal links according to their recorded placement within the page markup.

| Placement | Description |
| --- | --- |
| **Content** | Links identified within editorial page content. |
| **Navigation** | Links within recognised navigation structures. |
| **Header** | Links within recognised page headers. |
| **Footer** | Links within recognised page footers. |
| **Unclassified** | Links for which the crawler cannot confidently establish a placement. |

Classification uses structural evidence from the HTML returned by the website.

Website builders, custom markup and responsive layouts can make classification less straightforward. An Unclassified link may still represent a perfectly valid contextual connection.

### How links are counted

Website Link Mapper distinguishes between individual link occurrences and distinct directional relationships.

For example, if Page A links to Page B three times, the crawler records three link occurrences but counts one distinct directional relationship.

If Page B also links to Page A, that represents a separate relationship.

A relationship can contribute to more than one placement category when links between the same pages appear in different parts of the source page.

Self-links remain in the raw crawl evidence but do not contribute to distinct relationships between pages.

Responsive menus, repeated logos and alternative device-specific content can increase raw occurrence counts without increasing the number of distinct relationships.

The workflow preserves the original crawl evidence so you can inspect individual occurrences where necessary.

## Suggestions

The Suggestions view identifies potential contextual linking opportunities using the content and existing internal link structure of your website.

The analysis runs entirely on your Mac using locally saved crawl data.

### How Suggestions works

The workflow analyses:

- Page titles and headings.
- Editorial content and individual passages.
- Shared subjects and distinctive phrases.
- Existing contextual relationships.
- Existing navigation, header, footer and unclassified connections.
- Local link density and the proximity of potential linking opportunities.

The analysis applies editorial safeguards to reduce unsuitable, repetitive or excessive recommendations.

Where sufficient structural evidence identifies identical responsive editorial content, the analysis avoids counting multiple copies as independent editorial evidence. The original crawl data remains unchanged.

### Suggested Links

This category identifies potential contextual connections between pages that share relevant subject matter.

An existing navigation, header or footer relationship does not automatically exclude a potential contextual linking opportunity.

The workflow avoids recommending an additional contextual relationship where it already recognises an existing Content link.

### Connections Requiring Review

Some pages already have an Unclassified relationship that may represent a suitable contextual link.

The workflow presents these separately for manual review, helping you avoid adding unnecessary duplicate links.

### Reviewing recommendations

Each recommendation provides supporting information, including:

- Source and destination pages.
- Shared subject matter.
- Relevant editorial passages.
- Existing relationship evidence.
- The number of pages linking contextually to the destination.
- Technical relevance and priority information.

Open the source or destination page directly, or inspect its existing relationships in Graph.

Search, filter and sort recommendations, exclude individual pages from the analysis and regenerate Suggestions when required.

Exclusions apply to both source and destination candidates. They do not change the original crawl data or affect Graph and Audit.

CSV exports include the recommendation evidence for the selected category and active filters.

### About these suggestions

Recommendations use automated text analysis and your website's existing internal link structure. They may include unsuitable opportunities or overlook relevant connections.

Always review suggestions in context and add links where they provide genuine value to your readers. Relevance scores indicate textual similarity and do not predict SEO benefits.

The workflow may return very few recommendations, or none at all, where it cannot identify suitable opportunities.

## Compare

The Compare view allows you to investigate changes between two saved crawls.

Use it to monitor internal linking improvements, investigate changes to website structure, review recorded issues and track the outcomes of previous recommendations.

### Selecting crawls

Choose a baseline crawl and a later comparison crawl.

By default, the workflow selects the active crawl and the most recent eligible earlier crawl from the same website.

The selectors display available information about each crawl, including:

- Website and starting URL.
- Original crawl date and time.
- Descriptive name, where available.
- Protection and import status.
- Page and link counts.
- Crawl limits and recorded completion information.

Website Link Mapper uses exact website origins for automatic selection. Comparisons across different origins require supporting redirect evidence and explicit selection.

### Comparison overview

The overview summarises changes between the selected crawls, including:

- Recorded HTML pages.
- Raw link occurrences.
- Distinct internal link relationships.
- Distinct Content relationships.
- Pages with no incoming Content relationships.
- Pages with no outgoing Content relationships.
- Recorded issues and broken destinations.

The overview presents original values, later values and changes, with percentage differences where appropriate.

### Detailed comparison results

Five categories provide access to the underlying comparison evidence.

#### Pages

Investigate newly observed and unobserved pages, together with changes to recorded titles, HTTP status, canonical URLs, redirects and crawl depth.

#### Links

Investigate:

- Newly observed directional relationships.
- Relationships that the later crawl did not observe.
- Changes to link placement.
- Changes to anchor text.
- Changes to the number of recorded occurrences.
- Possible classification changes.

Inspect the original and later link evidence to establish what changed.

#### Page link counts

Compare incoming and outgoing relationship counts for individual pages, including contextual relationships and changes to crawl depth.

#### Issues

Review changes to recorded website issues, including broken destinations, redirects and other available crawl findings.

The workflow requires evidence of a successful later response before identifying a previously broken destination as resolved.

#### Recommendation outcomes

Review previous linking recommendations against the later crawl to establish whether the suggested contextual relationships now exist.

### Recommendation history

Website Link Mapper retains recommendation history when generating Suggestions.

When verified historical recommendations exist, Compare can identify whether:

- The later crawl records the suggested contextual relationship.
- The later crawl has yet to observe the relationship.
- An Unclassified relationship requires further review.
- The source or destination page is unavailable.
- The available crawl evidence cannot establish an outcome.

A contextual relationship can fulfil a recommendation even if you used different anchor text or a different editorial passage.

Existing navigation, header or footer links alone do not fulfil a contextual linking recommendation.

Where sufficient saved editorial evidence exists, you can explicitly request a reconstruction of historical recommendations.

The workflow clearly identifies reconstructed recommendations and distinguishes them from recommendations recorded at the time.

Older crawls without saved editorial content or recommendation history cannot provide these features.

### Comparison accuracy

Website Link Mapper compares the evidence recorded by each crawl.

Differences in crawl settings, website coverage, redirects, robots restrictions, sitemap availability and classification rules can affect the results.

A page or relationship that the later crawl did not observe may still exist on the website.

Similarly, a link that changes from Unclassified to Content may reflect a classification improvement rather than a website edit.

Compare identifies possible classification changes and provides coverage and compatibility information to help you interpret the results.

Unavailable historical information remains unknown.

### Working with comparison results

- Search and filter individual result categories.
- Sort results by column.
- Configure visible columns.
- Navigate large result sets using pagination.
- Inspect original and later evidence.
- Open available pages in Graph.
- Export comparison results to CSV.

The workflow preserves comparison settings when you switch between report views.

CSV exports include crawl provenance, relevant comparison limitations and the evidence associated with the selected results.

## SEO findings and review flags

Website Link Mapper identifies several common technical issues and structural characteristics that may warrant investigation.

These include:

- Broken internal link destinations.
- Redirects, redirect chains and redirect loops.
- Pages with few incoming relationships.
- Pages with few or no incoming Content relationships.
- Pages with a recorded crawl depth of three or more.
- Pages linking to 50 or more distinct HTML destinations.
- Fetch failures.
- Sitemap URLs that the crawl did not observe.

Review flags highlight characteristics that may warrant further investigation. They do not automatically indicate an SEO problem.

The significance of each finding depends on the purpose of the page, the website structure and the available crawl evidence.

## Saved crawls

The workflow automatically saves completed crawls in:

`~/Library/Application Support/Website Link Mapper/Crawls/`

Each saved crawl contains its original crawl evidence and associated report files. Newer crawls may also contain editorial analysis data, recommendation history and management metadata.

Select an existing crawl in Alfred and choose **Open map** to reopen its report without crawling the website again.

### Naming saved crawls

Give important crawls descriptive names to make them easier to identify.

For example:

- Before internal linking improvements.
- After website redesign.
- November 2026 baseline.
- Before adding new case studies.

Names supplement the original crawl date and website information.

You can rename a crawl or clear its descriptive name without changing its original evidence.

### Protecting saved crawls

Protect important crawls to prevent automatic retention cleanup from removing them.

Protected crawls remain available for future analysis and comparison, regardless of the configured retention limit.

You can protect or unprotect crawls through the saved crawl management controls.

Compare also provides a convenient option to protect the selected baseline crawl.

### Crawl retention

The **Keep saved crawls** setting controls how many unprotected crawls the workflow retains.

Two retention modes are available:

| Mode | Behaviour |
| --- | --- |
| **Across all websites** | Retains the configured number of unprotected crawls across the entire collection. |
| **Per website** | Retains the configured number of unprotected crawls for each website origin. |

Set the retention limit to `0` to retain every saved crawl.

Protected crawls sit outside the configured allowance.

For example, a retention limit of 12 with three protected crawls can retain 15 crawls in total.

The workflow applies retention after a successful new crawl, moving eligible older crawl folders to the macOS Trash.

Changing the retention limit or mode, importing a crawl, unprotecting a crawl or upgrading the workflow does not immediately trigger cleanup.

The workflow also excludes crawls with invalid or inconsistent management metadata from automatic removal.

### Importing historical crawls

Use **Import crawl…** in Alfred to select a previously exported `crawl.json` file.

The workflow validates the file, preserves its original evidence and generates compatible report files without crawling the website again.

Imported crawls retain their original crawl timestamp, where available, with the import date recorded separately.

The workflow protects imported crawls by default.

Duplicate detection prevents repeated imports of the same crawl evidence. Conflicting records with the same crawl identity are rejected rather than overwritten.

Imported historical crawls support Graph, Audit and Compare where sufficient data exists.

A JSON-only export may lack the editorial content or recommendation history required for Suggestions and historical recommendation reconstruction.

## Exporting and sharing data

Website Link Mapper provides CSV exports for Audit, Suggestions and Compare.

You can also export the original crawl JSON for backup, further analysis or later import.

Comparison exports retain information about both crawls, their provenance and relevant limitations.

The workflow includes safeguards against spreadsheet formula injection when exporting comparison data.

### Portable HTML reports

Saved HTML reports provide access to their supported embedded report functionality.

To access Compare and saved crawl management, reopen the saved crawl through Alfred. These features use the local report service to access your saved crawl collection.

## Crawl scope and limitations

Website Link Mapper crawls internal HTTP and HTTPS links within the supported website scope.

- The crawler respects robots.txt restrictions.
- Sitemap information can assist discovery and identify URLs that the crawl did not observe.
- Crawl depth and page request limits control the extent of the crawl.
- Redirects and canonical URLs remain available as recorded evidence.
- External websites are outside the crawl scope.
- The crawler analyses the HTML returned by the website.
- It does not execute client-side JavaScript to discover additional links.
- Content behind authentication, anti-bot protection or other access restrictions may remain unavailable.
- Some non-HTML resources and unrequested destinations may appear in the recorded evidence without a corresponding fetched page.

Responsive classification uses available HTML and structural evidence. The crawler cannot reliably establish actual browser visibility for every responsive layout or custom CSS implementation.

Only crawl websites that you own or have permission to analyse.

## Privacy

All crawling, analysis, comparison and recommendation processing takes place locally on your Mac.

Website Link Mapper does not require:

- AI services.
- External analysis platforms.
- API keys.
- User accounts.
- Subscriptions.

The crawler makes HTTP requests to the website you choose to analyse.

The local report service provides access to saved crawl data and comparison functionality.

Saved crawl files may contain website content, URLs, query parameters, anchor text and other information from the crawled website. Review these files before sharing them with other people.

## Performance

Website Link Mapper uses indexed relationship data to compare saved crawls efficiently.

Pagination limits the number of comparison rows displayed at once, keeping filtering, sorting and evidence inspection responsive on larger websites.

The workflow has undergone testing with synthetic websites containing up to 1,000 pages and a genuine crawl containing more than 70,000 link occurrences.

Suggestions analysis may take longer on larger websites because it evaluates editorial content and potential relationships between pages.

Actual performance depends on website size, link density, content volume and the Mac running the workflow.

## Upgrading and rolling back

Version 0.7.0 retains the existing workflow identity, configuration and saved crawl storage locations.

Existing crawls remain accessible through Graph and Audit and can participate in comparisons where sufficient evidence exists.

The upgrade does not automatically trigger retention cleanup or rewrite historical crawl evidence.

Before upgrading, retain a backup of your saved crawl collection and previous workflow package.

### Rolling back to v0.6.0

If you need to return to v0.6.0:

1. Back up your saved crawl collection.
2. Set **Keep saved crawls** to `0` in v0.7.0.
3. Close existing report tabs.
4. Restart your Mac or allow existing local report sessions to expire.
5. Install the previous workflow package.
6. Confirm that the retention limit remains at `0`.

Version 0.6.0 does not recognise saved crawl protection, descriptive names or per-website retention settings.

Keep retention unlimited while using the earlier version to avoid removing crawls that v0.7.0 would otherwise protect.

Recheck your retention settings after returning to v0.7.0.

## Support and feedback

If you encounter a problem or have a suggestion, please raise an issue through the GitHub repository.

When reporting a problem, include relevant information such as:

- Workflow version.
- macOS version.
- Alfred version.
- Python version.
- Browser.
- Website or affected page URLs.
- Relevant crawl settings.
- A description of the problem and steps to reproduce it.

For classification, comparison or recommendation issues, relevant crawl evidence can help identify the cause.

Please check exported data for sensitive information before sharing it.

## Author

Created by Adam Jackson.

[**jaxmore.com**](https://jaxmore.com/)

## Licence

Website Link Mapper is free, open-source software released under the MIT Licence.
