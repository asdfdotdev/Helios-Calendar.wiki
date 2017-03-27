Helios Calendar employs many SEO best practices to encourage search engines to crawl and index it's events. The following discusses these practices, and their impact on SEO & usability, in more detail.

**Please Note:** All search engines are different and there is potential for the same content to be handled differently between engines. Helios Calendar's approach to SEO is done with the goal of broadest appeal but does NOT utilize manipulation or “gimmicks”.

## Event Details Page

### Pages Not Popups

Displaying events in their own page instead of in a popup (either window or inline) makes it possible for search engines to index events in search results. Because pop-up windows, DHTML divs, etc. cannot be crawled by search engines, using them to display event details makes the events effectively invisible to search engines, greatly reducing the calendar's search engine friendliness. Helios Calendar avoids this usability & SEO pitfall by providing a unique page, with a unique URL, for every event that can be bookmarked, shared & indexed by both search engines and calendar users.

### Event Title in Page Title

Adding the event title to the beginning of the page title makes it easier for users to identify which page they are viewing, making bookmarks, shortcuts & tabs more useful. In addition this approach also makes event pages more search engine friendly because the event title contains relevant keywords for the engine to index. Because common practice is for page titles to be included in search results, pages with event titles will be more useful to users searching for event related keywords.

### H1 Tag

In addition to the page title, each event page also includes the title of the event within an H1 tag. This identifies to the search engine crawling the page that the title contains important information & keywords that it should take note of, improving the event's relevance in search results.

## Metadata

Helios Calendar provides an administrative toolset for managing calendar page titles, and description & keyword metadata for all “static” (non-event and non-location) pages within the public calendar.

Reference [Search Optimization](./Customize-SEO) for information about editing metadata & submitting sitemaps to major search engines.

## Microdata

Helios Calendar includes native support for the following [HTML5 microdata](http://www.schema.org/):

- Event (Events)
- Place (Events & Location Profile)
- Organization (Location Profile)
- Geographical Coordinates (Events & Location Profile)
- Breadcrumb (All public calendar pages)

## Canonical URL

Canonical URL metadata is included in every page of the public calendar, including all events & location profiles.

## Sitemaps

To improve the success and completeness of search engine crawling, Helios Calendar employs several sitemaps to assist search engines in their collection of events & calendar pages.

Dynamic event sitemaps are cached locally, to reduce server workload, and are updated when events are added, edited or deleted. As this process is automated it does not require administrator interaction, or increased workload. Additionally, event sitemaps contain a subset of events to reduce the sitemap size and improve crawling by search engines and the size of these sitemaps (\# of events per sitemap) can be configured within the admin console.

## NoFollow

Helios Calendar provides many internal links to access the events it contains. While this is good for usability, as it provides users with more options to find events, it is possible that a search engine crawling the calendar could misinterpret these links as spam. To help reduce the appearance of duplicate links Helios Calendar uses rel=“nofollow” for all of it's secondary navigation tools including: Billboard, Most Popular & Newest Event lists, event series links within the event details and the language pack selection links.

## Browse Control

A common problem for web calendars (which drives SEO experts crazy) is their creation of hundreds of “invalid” URLs which can be crawled by search engines. These URLs are accessed by crawling calendar navigation infinitely backward and forward chronologically. The result is that the vast majority of these crawled pages do not have events and can cause the site to appear as full of blank pages, which can negatively impact SEO quality.

Helios Calendar addresses this issue in several ways:

1. Primary Browse Navigation is capped at the earliest (first) and latest (last) event dates, preventing indefinite browsing.
2. Mini-Calendar Navigation is capped at earliest (first) and latest (last) month with active events, preventing indefinite browsing.
3. All secondary links include the rel=nofollow attribute discussed above to reduce the appearance of duplicate content.
4. Individual dates in the Mini-Calendar only contains a link when the day has active events to prevent empty pages from being linked to (mini-calendar links are also all rel=nofollow).

By both limiting the number of URLs generated to pages with content and by identifying all secondary links as nofollow Helios Calendar improves search engine friendliness and addresses one of the single greatest SEO pitfalls native to web calendars.

### Past Events

Past events can, optionally, be removed from the public calendar automatically by configuring the [Browse Limit](Helios:_Preferences#General "wikilink") setting to *Current Only*. With this setting active past events cannot be browsed in the public calendar (calendar navigation is limited to current dates only) and all previously available past event URLs redirect (with a 301 header response code) to the calendar homepage.

Regardless of the Browse Limit setting past events are not included in sitemaps generated by Helios Calendar. When sitemap caches are generated only current events are included in the sitemap. (Sitemap cache files are automatically regenerated once daily and regenerated whenever an event is added/edited/deleted to ensure accuracy).

## Unified “Full” & Mobile Sites

All users, regardless of device, access the public calendar through the same URLs. The presentation of calendar content is customized in [device specific formats by using different themes](./Theme-Settings). Because there is not a separate mobile specific site search engines are able to crawl the same links, in the same manner, that users access the calendar. This uniformity eliminates the need for a separate “mobile site” filled with duplicate content at variant URLs, reducing the appearance of duplicate content and further improving search engine friendliness.

##Additional Resources

- [Sitemaps.org](http://www.sitemaps.org/)
- [Schema.org](http://www.schema.org/)

### Wikipedia Resources

- [Sitemaps](http://en.wikipedia.org/wiki/Sitemaps)
- [Metadata](http://en.wikipedia.org/wiki/Metadata)
- [Nofollow](http://en.wikipedia.org/wiki/Nofollow)

