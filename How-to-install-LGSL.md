**Note that your hosting have to be able to send queries to gameservers!**

### Preparation
1. Setup mysql (or mariadb).
2. Create database.

### Installation
1. Download [latest](https://github.com/tltneon/lgsl/archive/master.zip) version of LGSL.
2. Unzip on your website. For example to: //html/lgsl
3. Open http://your_website_.com/lgsl/install.php

*There's should be something like:* 
![Installation page](https://i.imgur.com/PDrlism.png)

4. Fill inputs with your mysql credentials (mysql server, mysql username, mysql password, database name)
5. Choose LGSL table name and click on "Install tables".
* * If everything goes right you shouldn't see any warning messages

6. Fill remaining inputs (lgsl admin name, password), choose LGSL style, language and other options.
7. Click on "Generate config"
8. Copy entire text to **lgsl_files/lgsl_config.php** and save.
9. !! **Delete install.php**

### Adding servers
1. Go to http://your_website_.com/lgsl/admin.php
2. Use your admin login and password.
3. On the next page add IP and connection port, choose game type (protocol) and click on "Save - Clear cache"