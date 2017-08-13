Getting Started
---
SolderPlus is a PHP application intended to be ran on a server. SolderPlus is a continuation of the Technic Team's, TechnicSolder. SolderPlus/TechnicSolder allows a user to send more information to the TechnicLauncher allowing the end-user able to choose between different versions, and allows individual mods to be updated, rather than the entire modpack.

# Warning!
This is meant for more advanced users. Work has begun on simplifying the process for the end user, but there are still several complexities! This documentation should provide assistance during the installation process.

# Before you begin
The developer of SolderPlus recommends that you setup your service on a web hosting provider. Examples of providers include A2 Hosting, BlueHost, or 000webhost (the latter has some limitations so be careful!).

# Depdencies
- PHP 5.4 or later
- PHP MCrypt Extension
- PHP Curl Extension
- PHP CLI Extension
- Curl

# Optional Dependencies
- PHP5-SQLite if using the sqlite setup (easier)

We recommend using an Debian-based Linux server such as Debian, or Ubuntu.

# Setting Up
1. Download the latest version of SolderPlus found [here](https://github.com/stazio/SolderPlus/releases/latest).
2. Extract these files to the directory before the front-facing directory of your server. **NOTE:** The folder called *public* should be the only directory accessible by the public. On some installations this folder can be called *public_html* or *htdocs*, if so, rename the folder accordingly.
3. Finally view the website for which your installation is found.

# Installation - Stage 1 of 5
This is where you connect SolderPlus with your database.

There are several choices you can choose from. A file based database (easiest), MySQL (or equiveleant such as MariaDB), PostgreSQL, and Microsoft SQL Server. **NOTE:** Microsoft SQL Server and SQlite are not officially supported by Staz.IO yet!

## SQLite (File based) Installation
Make sure you have installed the PHP SQlite extension.

That's it! It's quite simple. There is an empty database located in the app/database directory and the installer will automatically use Laravel's migrate feature to fill the database.

## MySQL (or equivalent), PostgreSQL, or Microsoft SQL Server
### Prerequisites
You need to have an installation of the mentioned databases. And you need to setup a user, and a database for it.

### The Fields
**Database Host** is a valid URL for the database. It can be either a domain or an IP address. On some web hosts it could be localhost, on other it might not be.

**Database Name** This is the name of the database you setup during which was mentioned in the prerequisites.

**Database Username** and **Database Password* This is the user information you created during the prerequisite stage.

**Database Prefix** If you are running multiple installations out of one database, use this to differentiate between installations. **Make sure** that this is different from any other installation (or table) in that database.

### Installation - Stage 2 of 5
This stage is information about paths and the location of the application and mod folder.

**Application URL** This is the URL for the application itself. The root URL. Usually you can leave it what it is.

**Mod Repository Location** This is the file path for the location of your mods folder. This is where each mod file (jar file) will be located. This is relative to the **public** folder of your installation. **NOTE:** This will automatically append **/mods/** to it.

**Mirror Location** This is the URL equivalent of the above field. **NOTE:** This will automatically append **/mods/** to it.

### Installation - Stage 3 of 5
This is the user creation page. This is what the admin account info will be (and your login).

**Email Address** This is the username field you will use to login to SolderPlus. This does not have to be an email address but is recommended for a possible future use.

**Password** This is the password you will use to login to SolderPlus.

**Password Confirmation** Type in the same password you used in the previous field. This is to confirm the password you wanted to use.

### Installation - Stage 4 of 5
This is the first of two steps in order to hook your SolderPlus installation with the Technic Platform.

1. Login to the Technic Platform [here](https://www.technicpack.net/login).
2. In the top right click on your name, followed by `Edit My Profile`
3. On the left hand side toward the middle click `Solder Configuration`
4. From the following page, towards the bottom, copy the long string of letters and numbers in the `API Key` field. Paste this value in the first field in your Solder installer.
5. In the second field, type in a name for this key. We recommend using your username in the Technic Platform. This field has no purpose other than for your convenience.

### Installation - Stage 5 of 5
This is the second of the two stages.

Copy the URL provided to you from the installer, and paste that in the Technic Platform and press `Link Solder`. DO NOT press the `Remove Solder Link` button.

### Congratulations
You are now ready to link your modpacks!