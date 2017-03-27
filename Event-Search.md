Helios Calendar supports full-text event keyword search, including native MySQL full-text operators.

Stopwords will be ignored and not reflected in search results. [Click here for a full list of MySQL Full-Text stopwords.](http://dev.mysql.com/doc/refman/5.5/en/fulltext-stopwords.html)

> **Note:** The following is taken from [the MySQL documentation](http://dev.mysql.com/doc/refman/5.5/en/fulltext-boolean.html) please reference it for more details.

## Supported Operators

| Operator  | Meaning |
| :--: | :-- |
| + | Must Be Present|
| - | Must NOT Be Present|
| * | Wildcard |
| " or ' | Exact Phrase  |
| () | Subexpression  |

## Sample Searches

The following keyword search variations will be matched against Event Title, Description and Custom Location Name. These samples can best tested [in the Helios Calendar demo](http://www.helioscalendar.com/demo.php) to see how variations on these examples will affect the searches results.

**event syndication** - Find events containing the word 'event' OR 'syndication'

**event syndication -submission** - Find events containing the word 'event' OR 'syndication' WITHOUT the word 'submission'

**down\*** - Find events containing words that begin with 'down'.

**“ready for .MOBI”** - Find events containing the phrase “ready for .MOBI”

**event +(submission syndication)** - Find events containing the word 'event' AND the word 'submission' OR 'syndication'

## Link to Search Results

Each search performed in the public calendar includes a link to the search criteria selected in the search form when performing the search. This link allows users to bookmark the search, or share their search by copying the link.

Additionally, custom search results links can be constructed using the supported URL arguments. [Click here for more information about building custom search links.](./Publish-Custom-Links)
