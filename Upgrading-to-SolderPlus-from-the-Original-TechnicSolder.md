0.) **BACK UP EVERYTHING (the folder, and the database)! Do this! It's important!**

1.) Update to the latest version of the Original Solder using the [http://docs.solder.io/docs/updating-solder](solder documentation).

2.) Download the latest version of SolderPlus [here](https://github.com/stazio/SolderPlus/releases/latest). Extract it to the directory of your solder installation (Do not override the `app/config` folder).

3.) Run composer's update command (`php composer.phar update` or `composer update` or equivalent).

4.) Run `php artisan migrate`

5.) Delete all the files in the following folders: `app/storage/cache` and `app/storage/views` (not the folders themselves.)
