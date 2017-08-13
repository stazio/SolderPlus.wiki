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