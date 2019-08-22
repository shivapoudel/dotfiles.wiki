This post will guide you through clean (non-polluting) Windows 10 installations of PHP 7, Composer and PHP CodeSniffer and will show you how to integrate it all with Visual Studio Code as a bonus.

- Download one of the suitable [PHP x64 NTS binaries](https://windows.php.net/download/) and extract the zip content to `C:\Program Files\php-x64`
- Run the Composer [Windows installer](https://getcomposer.org/download/) and make sure it detects your PHP installation before completing the installation.
- Open a Command Prompt (without admin permissions) and execute the below commands to install PHP CodeSniffer with additional Coding Standards for WPEverest and WooCommerce:

```
composer config --global repos.packagist composer https://packagist.org
composer global require wpeverest/wpeverest-sniffs
phpcs --version
```
