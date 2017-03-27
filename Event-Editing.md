## Event Search

- **Search Dates** - Required. The date range to be searched.
- **Search Keywords** - Optional. Supports [Event Search](./Event-Search) operators. Results will be limited to only events having the search criteria in their Title or Description.
- **Location Options** - Optional. Filter search results by Location (individual), City, Region (State/Province/Localized Equivalent) or Zip Code (Postal Code/Postcode/Localized Equivalent).
- **Categories** - Required. Filter search results by category. Only events assigned to selected categories will be returned.
- **Users** - Optional. Search for events by [Public User](./Admin-Manage-Users).
- **Search Event Series** - Selecting this option will limit returned results to only [Event Series](./Event-Series). Results will include the next active occurrence of each series present in the results.

## Event Edit Search Results

Search results are sorted by date and event time. The tools provided with search results will vary depending on the **Search Event Series** setting chosen when conducting the search.

### All Event Search (Search Event Series Disabled)

- **Edit Event** - Click this icon to edit the event.
- **Edit Event in New Window** - Click this icon to edit the event in a new window. This will preserve your search results so you can close the new window when done editing the event and return to the search results.
- **Recycle Event** - Click this icon to [recycle the event](./Event-Recycle) and create a new event, or event series, from the event.
- **Checkbox** - To edit a group of events together select the checkbox beside each event you wish to edit and click the “Edit Selected Events As A Group” button at the bottom of the screen. This will allow you to make the same change(s) to multiple events at one time.

> **Note:** When events are edited as a group all events will contain the same information, the only field not edited will be the Event Date. Use caution when editing events as a group to avoid overwriting an event incorrectly.

### Event Series Search (Search Event Series Enabled)

- **Edit Event Series** - Click this icon to edit the full event series.
- **View Event Series** - Click this icon to view a list of events the event series (presented in an all event search format w/edit tools).

## Editing Events

Once you have made your selection for the event(s) you wish to edit you can edit any of the following event information.

## Follow-Up

To flag the event for follow-up, and add it to the [Follow-Up Items Report](./Admin-Reports), click the *Flag for Follow-Up* Quick Link. When an event is flagged for follow-up admin users can, optionally, include a notes for reference when editing the event in the future.

## Event Details

- **Title** - The title of the event. This is displayed in event browse as the link users will click to read the full event listing.
- **Description** - A description of the event. This can include HTML source, media (images/video) and formatting created using the tools available in TinyMCE.
- **Cost** - A plain text description of the cost to attend the event. Examples of valid input include:
 - *$5.00* - A standard (USD) price description.
 - *$5.00 in Advance $10.00 Day of Event* - A custom (variable) price description.
 - *1 Paperback Book Donation* - A custom donation fee.
- **Image URL:** - URL of dedicated event image. Requires theme support.

## Date & Time

- **Event Date** - The date on which the event occurs. (Serves as the Start Date for a recurring event [Event Series](./Event-Series)).
- **Start Time & End Time** Time when the event begins and ends. Event time is optional and may include Start Time and End Time, Start Time Only, No Times (All Day Event) and No Times (Time To Be Determined).
 - **No End Time:** Optional setting, disables End Time. Start Time will be listed for the event.
 - **Override Times:** Optional setting, disables Start & End Times (All Day or TBA selection required).

## Registration

Helios Calendar supports two types of event registration. Depending on which setting you select for “Registration” additional options will be available.

- **Registration** - Activate registration for the event by selecting the type you wish to use.
 - **Use Helios Calendar RSVP** - Use Helios' native RSVP system for the event.
 - **Use Eventbrite for Registration** - Enables Eventbrite API submission for the event. (Additional input required for Eventbrite submission, see notes below).

### Helios Calendar RSVP

When Registration is set to RSVP for an event users will have the option of completing a form to “register” for the event. After completing the RSVP form their contact information will be stored for review/editing within the Helios Calendar admin console (accessible by admin users when [editing the event](./Event-Edit)). Additionally an email RSVP, containing their submitted contact information, can be emailed to the Event Contact and a full roster of RSVPs, in CSV format, can be downloaded from within the user's public calendar account (when the user is signed in while submitting the event).

- **Limit** - Spaces available for the event.
- **Allow Between** - The “open” and “close” dates for RSVP window. Between these dates RSVPs will be accepted.
- **RSVP Type** - The type of RSVP to accept.
 - **Events** - RSVP for each event individually (default for single date events).
 - **Series** - RSVP submitted for any event in the series will apply to the entire series.
- **Email Notices** - Turn email notices for new RSVPs on/off for the event/series.

### Managing Event RSVPs

- **Send Roster to Contact** - When enabled the Event Contact will receive an email each time a new user RSVPs for an event from the public calendar, however, they will not receive an email for registrants added, edited or deleted by an administrator. Click this button to sent an up-to-date list, in CSV format, of all RSVPs to the Event Contact.
- **Add Registrant** - To manually create a new RSVP for the event click this button.

Within the RSVP list each registrant has two icons displayed with their entry.

- **Edit RSVP** - Click this icon to edit the RSVP.
- **Delete RSVP** - Click this icon to delete the RSVP.

## Settings

- **Status** - Controls the event's visibility within the public calendar.
 - **Approved** - Adds the event immediately to the public calendar once the event is saved.
 - **Pending** - Holds event in the [Pending Events Queue](./Event-Pending) so it can be reviewed and updated to Approved at a later time.
- **Billboard** - The [Billboard](./Event-Billboard) is Helios' list of featured events. This setting will allow you to add the event(s) to the billboard list of featured events.
- **Featured** - Features the event within the public calendar event browse list for the day the event occurs.
- **Hide After** - Number of days after the event occurs for it's details page expires metadata to “hide” the event from search engines.
- **Categories** - Event Categories are used to organize events of similar type. An event's category assignment will impact how users access events through RSS Feeds, the Public Calendar Filter, Newsletter and Event Search. Available categories can be edited in the admin console [Category Management](./Admin-Category-Manage).

## Location Information

If the event is currently assigned to a [Saved Location](./Location-Types) the location details will be displayed and the custom location fields will be hidden. To change the location click the “Change Location” link and the Location Search and Custom Location fields will be displayed.

The available location selection option will depend on the current Location Selection setting within the admin console [Preferences](./Customize-Preferences).

> **Note:** Saved Location selection options consist of all locations available within the [Location Manager](./Location-Edit). When a [Saved Location](./Location-Types) is selected the Custom Location fields within this form will be hidden. To reset the Location Search and restore the Custom Location Fields click the “Clear Search” link (Name Search) or select the blank location option (Select List).

### Saved Location Selection

- **Name Search** - Enter the name of the location you are searching for. Results will appear after four (4) or more characters have been entered.
 <div style="clear:both;padding:7px 0 7px 0;">
 OR

 </div>
- **Select List** - Select the event location from the provided list of locations.

### Custom Location Fields

- **Name** - Name of the location.
- **Address (Two Fields)** - Street address of the location, including optional second line for Apt, Suite, etc.
- **City** - City the location is in.
- **State** - Region the location is in. (State/Province/Localized Equivalent).
- **Zip Code** - Zip code the location is in. (Postal Code/Postcode/Localized Equivalent)
- **Country** - Country the location is in.

> **Note:** Depending on the active language pack settings these fields may be labeled and ordered differently. The list above is for the default format. [More information about Localization is available here.](./Customize-Localization)

## Contact Info

- **Name** - Full name of the event contact.
- **Email** - Email address of the event contact. (RSVP Details Sent Here).
- **Phone** - Phone number to reach the event contact.
- **Website** - Website URL (link) of the event contact.

The Event Contact is the recipient of RSVP contact information when Helios Calendar RSVP is turned on for the event.


## API Publishing Options

When their API settings have been configured this section will contain options to use various third party APIs.

- Reference [API Publishing](./Publishing-API) for a detailed overview of how third party APIs are used in publishing events.
- Reference [API Settings](./Customize-APIs) for more information about configuring third party API settings.

## Saving Your Changes

When you have finished editing your event(s) click the “Save Event” button to save your changes.
