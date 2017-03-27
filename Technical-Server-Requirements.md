Helios Calendar is written in PHP, uses a MySQL database and will run on any OS that both PHP and MySQL are available for. Helios Calendar is developed and tested with Windows(IIS), Linux(Apache) and Mac(Apache) Operating Systems.

## Minimum Versions


### Required

- [PHP](http://www.php.net) (5.2.17+)
- [MySQL](http://www.mysql.com) (5.0.x+)

### Recommended

- PHP (5.5.x+)
- MySQL (5.6.x+)

### What's the Difference?

- **Required** - Minimum for basic Helios Calendar functionality.
- **Recommended** - Recommended for the best experience.

> **Note:** API integration for Facebook, Twitter & Google introduced in Helios Calendar 2.1 requires PHP 5.3 or newer.

## PHP

### PHP 4, 5.0 & 5.1

Helios Calendar will not work on these older versions of PHP.

### PHP 5.2

Support for this version of PHP has been discontinued. While most functionality is compatible with this release it's use is not recommended.

### PHP 5.3, 5.4 & 5.5

These versions are currently supported.

### Libraries

For complete functionality, support for the following libraries is required.

- [APC](http://en.wikipedia.org/wiki/Alternative_PHP_Cache#Alternative_PHP_Cache_.28APC.29) (Version 3.1.1+)
- [CURL](http://en.wikipedia.org/wiki/CURL)
- [GD Graphics](http://en.wikipedia.org/wiki/GD_Graphics_Library)
- [OpenSSL](http://en.wikipedia.org/wiki/OpenSSL)

## MySQL

Through version 2.0 Helios Calendar did **not** support MySQL running in ONLY\_FULL\_GROUP\_BY mode. Users requiring support for this MySQL configuration should upgrade to version 2.0.1 (or newer).

### MySQL 4.0, 4.1

Helios Calendar utilizes features not available on these older versions of MySQL.

### MySQL 5.0 & 5.1

Support for these version of MySQL has been discontinued. While there are currently no known performance issues on these platforms their use is not recommended.

### MySQL 5.5 & 5.6

Both versions are currently supported.

### Additional Resources

- [MySQL Lifecycle Policy](http://www.mysql.com/about/legal/lifecycle/)
- [MySQL Support EOL Announcements](http://www.mysql.com/support/eol-notice.html)

## PHP & Hosting Settings/Requirements

### Required

- **fsockopen & Internet Connection** - If fsockopen is disabled, or your server is not connected to the internet (or it's outgoing connection is restricted by a firewall), Helios will not install or upgrade successfully.
- **Directory Permissions** - Helios Calendar requires the ability to write files to a limited number of directories for caching & image upload. Without the ability to write these files Helios Calendar will not function. Contact your web host support or system administrator to confirm PHP write privileges in your environment and to discuss the best practice for configuring PHP application write access on your server.
- **Facebook API Support** - PHP 5.3+ with both CURL & OpenSSL libraries is required for Facebook API integration to work.

### Unnecessary

- **register\_globals** - Helios Calendar has no dependence on register\_globals. It may remain in it's default “off” setting. (Note: This has been deprecated in PHP 5.3 and removed as of 5.4.)
- **short\_open\_tag** - Helios Calendar offers full support for the default PHP5 setting of short\_open\_tag = off.

## Sending Email

Helios Calendar supports authenticated & secure SMTP server connections. Email settings can be configured, and tested, within the admin console [Preferences](./Customize-Preferences)

## Timezone Configuration

In some instances, dependent on PHP install configuration, users may see an error similar to:

*date() \[function.date\]: It is not safe to rely on the system's timezone settings.*

This error requires Helios Calendar users to:

1. Identify their timezone. ([List of PHP Timezones.](http://www.php.net/manual/en/timezones.php))
2. Add the following code to their config.php file.

`ini_set('date.timezone','Your_Timezone');`

Where *Your\_Timezone* is the PHP supported timezone setting appropriate for your timezone.

## Session Save Path Configuration

Some hosts require users to configure PHP applications to write session data to a temporary directory assigned to their hosting account. This process requires Helios Calendar users to:

1. Identify their temporary directory path
2. Add the following code into their config.php file.

To make this change add the following code to your Helios Calendar's */inc/config.php* file.

`session_save_path("YOUR_HOME_DIRECTORY_PATH/cgi-bin/tmp");`

> **Note:** Insert the above code, updated for your unique server path, to your config.php file below line 11.