# Upgrading between versions of SolderPlus

**NOTE:** An automatic updater is planned but not yet implemented. This will have to do for now.

1. Back up both your solder installation, and your database! This is just in case something was to break.
2. Download the latest version of the installation [here](https://github.com/stazio/SolderPlus/releases/latest).
3. Extract this file to the root directory of your installation.
4. For this step you need access to a command line. Run the following command: `php artisan migrate`.

Congrats! You are now up to date!