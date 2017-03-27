## Browsing Subscribers

Subscribers are listed alphabetically by last name, then first name. Beside each subscriber are two icons:

- **Edit Subscriber** - Click this icon to edit the subscriber.
- **Delete Subscriber** - Click this icon to delete the subscriber.

## Searching

To prune the list and locate specific subscriber(s) enter search criteria into the search textbox and click the “Search Subscribers” button.

> **Note:** Subscriber search supports the same MySQL Fulltext operators as [Event Search](./Event-Search) and matches against First Name, Last Name and Email Address.

## Managing Subscribers

When managing subscribers the following options are available.

> **Note:** The location and labeling of the admin subscriber edit form varies slightly from the public sign-up form. Specifically the location of the [Subscriber Groups](./Newsletter-Subscriber-Groups) settings.

### Opt-In Confirmation Email

When adding a new subscriber within the admin console administrators will have the option to send the subscriber an opt-in confirmation email. This email will contain a link where the subscriber can manually confirm (opt-in) that they authorize the subscription and choose to receive future mailings.

- **Opt-In** - Sends an opt-in email allows the subscriber to confirm their subscription.

> **Note:** In the public calendar sign-up form this step is required and subscribers who sign-up through the public form must confirm their subscription before they will begin receiving newsletters. While this step is optional for admin created subscribers it is **strongly recommended**.

### Subscriber Details

- **First Name** - Subscriber's first name.
- **Last Name** - Subscriber's last name.
- **Email** - Subscriber's email address.
- **Birth Year** - Subscriber's birth year.
- **Occupation** - Subscriber's occupation.
- **Gender** - Subscribers gender.
- **Referral** - How the subscriber came to find the site.
- **Zip Code** - Subscriber's zip code. (Localized equivalent: Postcode, Postal Code, etc.)

> **Note:** Birth year is not required within the admin console, however, it is required for public sign-up and public subscription sign-ups are restricted to persons 13 years of age or older. Reference [Email Guidelines](./Newsletter-Email-Guidelines) for more information.

### Newsletter Settings

- **Link Format** - Determines which default theme (full site or mobile) the newsletter events will link to. Allows mobile device subscribers to, optionally, view events in a format suited for mobile device display.
 - **Full Site** - Events will link to their listing on the public calendar using the default full site theme.
 - **Mobile** - Events will link to their listing on the public calendar using the default mobile theme.
 - **Adjust to Device** - Events will link to their listing on the public calendar with no preset theme. The theme used will be determined by the users device - using the [Mobile Redirect Filter](./Theme-Overview) setting.
- **Subscribe To** - The [Subscriber Groups](./Newsletter-Subscriber-Groups) that the subscriber should be added to.

### Event Settings

- **Categories** - Event categories to include in the newsletters sent to the subscriber.

## Unconfirmed Subscribers

To purge unconfirmed subscribers from the database click the “Delete Unconfirmed” link provided in the Quick Links menu.

## Subscriber List Download

To download a CSV list of subscribers click the “Download Subscribers” link provided in the Quick Links menu. CSV data includes: ID, FirstName, LastName, Email, Postal Code, Registered Date, Registered Time, Registered IP, Birth Year & Gender.
