**Available: 12 August 2013**

- New: Helios Calendar API
 - Added API Call Count/Key to User Edit (Admin)
 - Added API Access Setting to User Edit
 - Added API Credentials & Key (Re)Generation to Public User Accounts
 - Added API Description to Public Calendar Tools
- New: API Settings
 - Global On/Off
 - Cache Type (None, File, APC)
 - Cache Settings (User List Size/Write Time)
 - Event Feed Size
 - Newsletter Feed Size
- New: Improved Admin Console CSRF Protection
- New: Event Series Display Layout
 - Added Series Overview (Begins, Ends, \# Events, \# Venues)
 - Added Map w/Pushpins for All Series Venues
 - Pushpins Link to Venue Profile
 - List Events by Title (w/Venue Name)
 - Option to Show All/Current Only By Theme Customization
- New: CSV Download to Event Activity Report
- New: Featured Event Status (Highlighted Per Day)
- New: Event Visibility Setting (Search Engines)
 - “Hide” After X Days
 - Adds Meta Expires Tag
 - Adds rel=“nofollow” to past event links in event browse.
 - Manual Setting Per-Event (Override Default)
- New: RSVP Options
 - RSVP Type = All Events Individually, Full Series Only
 - RSVP Open/Start Date
 - RSVP Close/Deadline Date
 - Email Notices On/Off Setting
- New: Admin Send RSVP Roster Sends RSVPs as CSV Email Attachment
- New: RSVP Download in CSV Format (Public User Accounts)
- Added: Date(s) & Occurrence Count for New Event Submission Notice Emails
- Added: Users & Event RSVP tables to Database Management
- Updated: PHPMailer Class to 5.2.6
- Updated: Facebook SDK to 3.2.2
- Updated: TinyMCE
 - Admin WYSIWYG Editor Setting Option to Use v3 or v4
 - Updated v3 Editor to 3.5.8
 - Added v4 Support
 - Added MoxieManager Plug-in to v4 Editor
- Updated: Facebook API Support
 - ISO Date Format
- Updated Venue Sitemaps
 - Split Venues Into Multiple Pages (Matches Event Sitemaps)
 - Added All Active Venues to Sitemaps, Even with 0 Events
- Updated Eventbrite API Timezones
- Fixed: Event Description Truncation for Eventbrite/Facebook API (Submission Failures on Long Descriptions)
- Fixed: Added Billboard Status to Event Recycle
- Fixed: No past events, no current events, with future events, infinite loop.
- Fixed: Unique Meta Title for Event Series View
- Fixed: Unique Page Title (Using Event Title) For Send to Friend & RSVP Forms
- Fixed: Event Update Submission Validation JS (Signed In)
- Fixed: RSVP Link disabled for Past Events
- Fixed: JavaScript Syndication Dropping Current Day Events
- Fixed: City & Postal Output Location Edit for ID 1
- Maintenance: Continuing Shared Code Compartmentalization

**API Version 1.0**

- Initial Release

**SDK Version 1.0**

- Initial Release

