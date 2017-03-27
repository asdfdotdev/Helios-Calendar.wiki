##Event Search

- **Search Dates** - Required. The date range to be searched.
- **Search Keywords** - Optional. Supports [Event Search](./Event-Search) operators. Results will be limited to only events having the search criteria in their Title or Description.
- **Location Options** - Optional. Filter search results by Location (individual), City, Region (State/Province/Localized Equivalent) or Zip Code (Postal Code/Postcode/Localized Equivalent).
- **Categories** - Required. Filter search results by category. Only events assigned to selected categories will be returned.
- **Users** - Optional. Search for events by [Public User](./Admin-Manage-Users).

## Delete Event Search Results

Search results are sorted by date and event time. Beside each event is a checkbox.

- **Checkbox** - Select the event(s) to delete by checking the checkbox beside each event you wish to delete.

## Deleting Events

Once you have selected the events to delete click the “Delete Selected Events” button at the bottom of the page to delete them.

Deleting events will also process removal/withdraw requests for any third party sites you've submitted the event to, however, Tweets posted to your Twitter timeline about the event(s), and bit.ly URLs downloaded for the event(s), will not be deleted from these services by deleting the event.

**Note:** Deleting events removes them from the public calendar but does not purge their data from the database. To permanently remove deleted data from the database use the [Database Management](./Admin-Manage-Database) tool to purge deleted data and optimize tables.
