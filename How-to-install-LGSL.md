## Youtube video: [How to install LGSL](https://youtu.be/uT2mfsECUrA)
**Note that your hosting have to be able to send queries to gameservers!**
# Install with Composer:
```javascript
composer require tltneon/lgsl
```

After that you can use LGSL as regular or as library.
Include `lgsl_class.php` and query data from server using `lgsl_query_live(protocol, ip, connect_port, query_port, software_port, flags)` function, where:<br /><br />
**protocol** - _server query protocol_, <br />
**ip** - _your server ip_, <br />
**connect_port** - _server connection port_, <br />
**query_port** - _server query port_, <br />
**software_port** - _server software port (mostly equal to 0)_, <br />
**flags** - _"s" for main info, "e" for extra data and settings, "p" for players data_.<br /><br />
### Example 1:
```php
include('../vendor/tltneon/lgsl/lgsl_files/lgsl_class.php');
$result = lgsl_query_live('urbanterror', '176.9.28.206', 27971, 27971, 0, "sep");
// print_r($result); // show full info
echo('Status:  '. ($result['b']['status'] == 1 ? 'ONLINE' : 'OFFLINE') . '<br />');
echo('Name:    '.  $result['s']['name'] . '<br />');
echo('Map:     '.  $result['s']['map'] . '<br />');
echo('Players: '.  $result['s']['players'] . '/' . $result['s']['playersmax'] . '<br />');
```

### Example 2:

```php
include('../vendor/tltneon/lgsl/lgsl_files/lgsl_class.php');
$result = lgsl_query_live('discord', 'nDuNTC6', 1, 1, 0, "sep");
// print_r($result); // show full info
echo('Status:  '. ($result['b']['status'] == 1 ? 'ONLINE' : 'OFFLINE') . '<br />');
echo('Name:    '.  $result['s']['name'] . '<br />');
echo('Map:     '.  $result['s']['map'] . '<br />');
echo('Players: '.  $result['s']['players'] . '/' . $result['s']['playersmax'] . '<br />');
```


# Default install:
### If you want to setup on your PC
* Download and Setup WebServer ([NginX](https://nginx.org/en/download.html) or [Apache](http://httpd.apache.org/download.cgi))
* Download and Setup PHP ([PHP](https://www.php.net/downloads))

* Download and Setup prefered database: [MySQL](https://dev.mysql.com/downloads/mysql/) or [MariaDB](https://mariadb.org/download/).
> Create empty database (for example: **lgsl**)

_Note: For easiest way you may use [WinNMP](https://sourceforge.net/projects/wtnmp/) or [XAMPP](https://www.apachefriends.org/download.html) or [AMMPS](http://www.ampps.com/downloads)_

### Installation
1. Download [stable version](https://github.com/tltneon/lgsl/releases) or [latest commit](https://github.com/tltneon/lgsl/archive/master.zip).   of LGSL. _(*Note that commit can have any bugs)_
2. Unzip on your website. (for example to: **//wwwroot/lgsl**)

![](https://i.imgur.com/91fj3ve.png)

3. Open your LGSL (for example: **http://**_your.awesome.website.com_**/lgsl/**)

![](https://i.imgur.com/xj0knDu.png)

4. Go to **Installation page** and fill inputs with your database credentials (db server ip, db username, db password, database name)

![](https://i.imgur.com/PCn9one.png)

5. Choose LGSL table name and click on "**Create table**".
6. Fill remaining inputs (lgsl admin name, password), choose LGSL style, language and other options.
7. Click on "**Generate config**"
8. Copy entire text to **lgsl_files/lgsl_config.php** and save.
9. !! **Delete install.php**

### Adding servers
1. Go to **http://**_your.awesome.website.com_**/lgsl/admin.php**
2. Use your admin login and password.
3. On the next page add IP and connection port, choose game type (protocol) and click on "**Save - Clear cache**"


***

### If you need, you can create the table manually using that SQL query:
```sql
CREATE TABLE `lgsl` ( \
  `id`         INT     (11)  NOT NULL auto_increment,\
  `type`       VARCHAR (50)  NOT NULL DEFAULT '',\
  `ip`         VARCHAR (255) NOT NULL DEFAULT '',\
  `c_port`     VARCHAR (5)   NOT NULL DEFAULT '0',\
  `q_port`     VARCHAR (5)   NOT NULL DEFAULT '0',\
  `s_port`     VARCHAR (5)   NOT NULL DEFAULT '0',\
  `zone`       VARCHAR (255) NOT NULL DEFAULT '',\
  `disabled`   TINYINT (1)   NOT NULL DEFAULT '0',\
  `comment`    VARCHAR (255) NOT NULL DEFAULT '',\
  `status`     TINYINT (1)   NOT NULL DEFAULT '0',\
  `cache`      MEDIUMTEXT    NOT NULL,\
  `cache_time` TEXT          NOT NULL,\
  PRIMARY KEY (`id`)\
) ENGINE=MyISAM CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

***

## Troubleshooting
### Fatal error: Uncaught Error: Call to undefined function mysqli_connect() in ***\html\lgsl\lgsl_files\lgsl_class.php:109
To solve that problem you need to uncomment next line into **php.ini**:

`;extension=mysqli`

turn into:

`extension=mysqli`

_If it doesn't help you, you should find **php\ext** folder and set absolute path to mysqli lib like for example_

`extension=C:\nginx\php\ext\php_mysqli.dll`
### Unknown database 'lgsl'
Your LGSL is not installed. First you need to create database and after it create a lgsl table. _Or you just have wrong configuration settings in config.php._