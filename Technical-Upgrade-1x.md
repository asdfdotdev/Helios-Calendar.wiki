Upgrading from version 1.x requires a few additional steps and is a different process from previous 1.x upgrades. This process **will only be required once** when upgrading a 1.x install to 2.x.

To upgrade an existing 2.x install of Helios Calendar please reference the [upgrade instructions available here.](./Technical-Upgrade)

**Please Note:** Server requirements to host Helios Calendar may have changed since you first installed version 1.x. [Please review the current requirements before upgrading.](./Technical-Server-Requirements)

## Important Differences in 2.x

A variety of important changes have been made to Helios Calendar in version 2.

#### /events directory

The /events directory has been “removed”. In version 2.x Helios Calendar has been consolidated to occupy a single directory. The public calendar (contents of the former /events directory) and admin console (/admin) are now contained within the same directory (which can be located, and named, anything you like).

Because of this change the notation within the documentation has been changed. When you see a reference to a file path within Helios Calendar:

- /directory/file\_name

this assumes

- */url\_or\_path\_to/your/Helios/install*/directory/file\_name

### /admin directory

As part of the directory consolidation the /admin directory is now located within the unified “Helios Calendar directory”. Also new to version 2.x, the /admin directory can now be renamed to anything you prefer. Renaming the admin directory is a two step process

1. Rename the /admin directory to whatever you like. (Ex: /admincp, /admin\_cp, /cal\_admin, etc.)
2. Update the AdminRoot in your config.php file to match the new directory name. (config.php is discussed below).

### Zip File Structure

The distribution zip for 2.x has been restructured and contains the following files & directories.

- /do not upload \[dir\]
- /upload \[dir\]
- read\_me.txt

The /upload directory now contains the directories & files that should be uploaded to your web server. All other contents of the zip (/do not upload, read\_me.txt) should not be uploaded.

### globals.php

The globals.php file has been replaced by the config.php file. The global variables within the config.php file have been renamed and reorganized. Instructions for converting your globals.php file to a new config.php file are available below.

### upgrade.php file

The database upgrade script (upgrade.php) has been removed. In 2.x the upgrade process has been consolidated with the setup process and both are performed using the same utility, at the same URL (/setup).

### Calendar Template

Public calendar templates have been replaced with themes. 1.x template files are not compatible with 2.x themes, however, the HTML & CSS in your 1.x template can be repurposed for a 2.x theme and your existing site design can be fully recreated as a 2.x theme.

[Click here for an introduction to working with 2.x Themes.](./Themes-Overview)

### Settings

A number of new settings have been introduced in 2.x, including two of critical importance to admin users.

- Password Age
- Password Strength

It is strongly recommended that both of these settings be utilized. They can be configured within the admin console [Preferences](./Customize-Preferences) after completing the upgrade.

In addition admin accounts also provide a [detailed account summary](./Admin-Edit-Users) for each admin user.

## Step 1) Upgrade Preparation

Before you do anything, make a backup. Backup your site files & database (schema & data). Seriously. Make a backup. Do it.

### Convert globals.php to config.php

The following variable pairing identify how your globals.php file settings should be migrated to your new config.php file.

Within the 2.x distribution zip this file is named **config\_dist** and it must be renamed config.php when saving after editing. Your completed config.php file should be located at **/inc/config.php** when uploaded to your Helios install.

#### Variable Pairings

- **globals.php** =&gt; config.php

The following contents of your globals.php file should be migrated to your config.php file.

- **DATABASE\_HOST** =&gt; DB\_HOST
- **DATABASE\_NAME** =&gt; DB\_NAME
- **DATABASE\_USER** =&gt; DB\_USER
- **DATABASE\_PASS** =&gt; DB\_PASS
- **HC\_TblPrefix** =&gt; HC\_TblPrefix
- **$rootURL** =&gt; *Removed* This value should be manually added to your config.php file CalRoot & AdminRoot.
- **CalRoot** =&gt; CalRoot (Adjusted as needed for your 2.0 Install location)
- **CalAdminRoot** =&gt; AdminRoot (Adjusted as needed for your 2.0 Install location)
- **MobileRoot** =&gt; *Removed*
- **CalName** =&gt; CalName
- **HC\_Rando** =&gt; HC\_Rando (This is an excellent opportunity to regenerate your HC\_Rando string and we strongly recommend you do so.).

In addition your config.php file will also contain the new values:

- **HC\_Install** - This is a secret code you will use to perform this and future upgrades. Set the HC\_Install to any string you like, but make note of it as you will need it later.
- **HC\_APCPrefix** - This is a prefix value used to ensure APC cache contents is unique per Helios install (similar to the MySQL table prefix). This setting is configured by default to *hc\_*, however, any value can be used.

**Note:** (Seriously, this is important) **DO NOT** set HC\_Install to some password you use regularly - especially your Helios Calendar admin account password. You should also not use your license key. Just make something up.

### Delete Old Files

1.x files are not compatible with 2.x. As a result all existing 1.x files must be deleted.

### Deleting Old Datatables

In recent 1.x upgrades some older datatables were removed from Helios Calendar. Users of older 1.x releases upgrading to 2.0 may, if the following tables are present, need to manually drop these tables after running the database upgrade script. The upgrade script does NOT drop any tables present in the database.

#### Unneeded Tables

- hc\_comments
- hc\_commentsreportlog
- hc\_oidusers
- hc\_recomndslog

> **Note:** Deleting these tables before running the database upgrade script may result in upgrade steps affecting these tables to fail. Any failed notices for these tables can be ignored as they are no longer used by Version 2.0+

## Step 2) Uploading New Files

Your **local** Helios Calendar ROOT directory will contain the following directories & files:

- /do not upload \[dir\] Contains links to support resources, do not upload.
- /upload \[dir\]
- read\_me.txt

Upload the contents of the /upload directory, including the completed config.php file created in Step 1, to your server.

## Step 3) Performing the Database Upgrade

After uploading the new files to your server, in your web browser of choice, open your Helios Calendar URL with /setup added to the end.

**Example:**

- If your Helios Calendar is installed at: www.yourdomain.com, open: www.yourdomain.com/setup
- If your Helios Calendar is installed at: www.yourdomain.com/calendar, open: www.yourdomain.com/calendar/setup

### Enter Install Code

Enter the install code (HC\_Install) from your config.php file to begin the upgrade.

### Select Upgrade

Select the upgrade to run from the select list options. Helios will attempt to identify the current installed version (and output it for review), however, the selection must be performed manually.

When you have selected the upgrade to run click “Run Upgrade”.

### Upgrade Results

The upgrade results for each step performed will be output for review. Once each step is completed successfully with a status of “Finished” you can proceed with clean up to complete the upgrade. If any steps of the process are unsuccessful they will be identified with a status of “Failed”.

## Clean Up

Once the database upgrade is completed successfully delete the */setup* directory and your cache files (keep the directory and the index.html file, but delete all other files within the */cache* directory). Congratulations, your upgrade is complete.
