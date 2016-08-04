## Installation for WP-CLI pre v0.23

Prior to v0.23, the dotenv command is installed as a Composer package to the local user's wp-cli config.
 
Create the wp-cli user directory, if it doesn't already exist and change directory into it
```
mkdir ~/.wp-cli && cd ~/.wp-cli
```
Require the dotenv command package
```
composer require --prefer-dist aaemnnosttv/wp-cli-dotenv-command:"^0.1"
```
Create the wp-cli config file, if it doesn't exist yet
```
touch config.yml
```
Load composer.  Edit the `config.yml` file and make sure `vendor/autoload.php` is being loaded under `require` like so
```
require:
  - vendor/autoload.php
```