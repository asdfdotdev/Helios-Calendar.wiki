Locations are listed alphabetically by status with admin only locations first. Along side each location are two icons.

- **Edit Location** - Click this icon to edit the location.
- **Delete Location** - Click this icon to delete the location (see note below about deleting locations).

To filter the list to locate specific location(s) faster enter your search criteria and click “Search Locations”.

Once you have made your selection for the location to edit you can alter the following location information. [For information about merging locations click here.](./Location-Merge)

## Follow-Up

To flag the location for follow-up, and add it to the [Follow-Up Items Report](./Admin-Reports), click the *Flag for Follow-Up* Quick Link. When a location is flagged for follow-up admin users can, optionally, include a notes for reference when editing the location in the future.

## Location Details

- **Name** - Name of the location.
- **Profile Description** - Description for the location, displayed within it's profile page. Optionally the TinyMCE WYSIWYG editor can be used to add HTML content, including media, to the description.
- **Status** - Controls who can add/submit events for the location.
 - **Admin Only** - Location will be available in admin console event management forms but will not appear in the public event submission form.
 - **Public** - Location will be available in both the admin console event management and public calendar submission form.
- **Image URL:** - URL of dedicated location image. Requires theme support.

> **Note:** Admin Only locations will still be available in the public event search form.

## Address

- **Address** - Address of the location, with optional second line.
- **City** - City the location is in, used for public and admin forms.
- **State** - Region the location is in. (State/Province/Localized Equivalent).
- **Zip Code** - Postal code the location is in.
- **Country** - Country the location is in.
- **Map Data** - The Latitude and Longitude coordinates (Geocode) for the location.
 - **Download Map Data** - If checked when the location is saved Helios Calendar will attempt to download the locations geocode data from Google using the Google Geocode API.

**Note:** Depending on the active language pack settings these fields may be labeled and ordered differently. The list above is for the default format. [More information about Localization is available here.](./Customize-Localization)

## Contact

- **Email** - Email contact for the location.
- **Phone** - Phone number for the location.
- **Website** - Website of the location.

Contact information is displayed both within the location's profile and the event details of events it is assigned to.

## API Publishing Options

When their API settings have been configured this section will contain options to use various third party APIs.

- Reference [API Publishing](./Publishing-API) for a detailed overview of how third party APIs are used in publishing with Helios.
- Reference [API Settings](./Customize-APIs) for more information about configuring third party API settings.

## Troubleshooting

Deleting a location, [like deleting a category](./Admin-Category-Management), affects event data. When a location is deleted any events assigned to it will be updated to a [Custom Location](./Location-Types) of “Unknown”. Because the event search Keywords are matched against Custom Locations any events affected by deleting a Saved Location can be easily identified and updated.

To confirm if any events have been affected by deleting a location, and update their location setting, enter “Unknown” in the Keywords section when [searching to edit events](./Event-Editing). This will locate any events that have been affected by deleting the location.

> **Note:** It is important to use a wide date range when conducting the search to ensure all affected events are located.
