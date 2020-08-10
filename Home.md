## Components

- This repo is the code base for my coin organizer program.  The database that supports the site has every coin minted from 1797 to present, along with varieties of every coin.  The site is written in PHP, (currently 7.4) with the Laravel framework and MySQL as the supporting database.  The web server is Laravel Homestead (VirtualBox), for development and the live server holds code from the master branch.

|Name|Version|Repo|Description|
|--------|-------|----|-----------|
|Laravel             |6.0|laravel/laravel|Laravel Framework
|Linux             |16.04|Ubuntu|Xenial64
|Apache             |2.x|Ubuntu|Mounts the ./public dir to webroot, installs Apache
|PHP                |7.4.x|ppa:ondrej/php|Installs PHP 7.4, restarts Apache
|Xdebug extension   |-|PECL|Install Xdebug extension for debugging purposes.
|Composer|1.4.2|getcomposer.org|Installs PHP's composer package manager
|Internal|1.0.0|-|MySQL and PHPMyAdmin tasks
