## Components

- This will run the default webserver with the default php modules we need installed.

|Script               |Name|Version|Repo|Description|
|---------------------|--------|-------|----|-----------|
|Vagrantfile            |Linux             |16.04|Ubuntu|Xenial64
|apache.sh            |Apache             |2.x|Ubuntu|Mounts the ./public dir to webroot, installs Apache
|php.sh            |PHP                |7.4.x|ppa:ondrej/php|Installs PHP 7.4, restarts Apache
|php-mcrypt.sh        |PHP Mcrypt extension|-|ppa:ondrej/php|Installs Mcrypt. Only needed for PHP 5.3.x as 5.5 has it built-in.
|xdebug.sh 		      |Xdebug extension   |-|PECL|Install Xdebug extension for debugging purposes.
|composer.sh          |Composer|1.4.2|getcomposer.org|Installs PHP's composer package manager
|database.sh         |Internal|1.0.0|-|MySQL and PHPMyAdmin tasks
