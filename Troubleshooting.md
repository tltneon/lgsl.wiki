## Server banners (userbar.php)
### Error while trying to display userbar: GD library not loaded (see php.ini)
You need to enable GD library in php.ini. How to: [Stackoverflow](https://stackoverflow.com/questions/33869521/how-can-i-enable-php-extension-intl)
<p>For PHP < 8.0 - <code>extension = php_gd2.dll</code></p>
<p>For PHP >= 8.0 - <code>extension = php_gd.dll</code></p>