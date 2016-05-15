Plugin lets you to control files integrity by comparing current file version (its md5 sum) with its saved one. 
After installing the plugin, you will see new menu in your wp-admin directory:

![](http://storage1.static.itmages.ru/i/16/0515/h_1463301314_5501610_678385db26.png)

Plugin automaticly gets main settings from database (email, url etc) and server (real path), but you may change any of them on settings page.

**SETTINGS PAGE**

![part 1](http://storage1.static.itmages.ru/i/16/0515/h_1463301314_1507767_a50903e12d.png)
![part 2](http://storage2.static.itmages.ru/i/16/0515/h_1463301315_3757426_051ed877fb.png)

Lets explain some of these settings:
- file_checker password. Defined inside the index.php script:

`// password for plugin, lets launch it from cron job or change settings via admin panel (wp-admin)
define('FS_password', 'your_pass');`

You have to change it for any password you want by yourself, using any FTP client or in any other way.

- button "rescan" creates data file that contains md5 sum for all files with extensions (see "Files with extensions to be scanned"). Use this button first after installing the plugin and later after any changing site`s files (updating plugins/core/theme etc).

- directory for scan. By default its equal $_SERVER['DOCUMENT_ROOT']. If you have some sites on the server, you may set any real path and all files inside it will be scanned.

- directories to be excluded from scan. You must understand that setting /var/www/site/cache/ directory to be excluded from scan will NOT exclude deeper directories like /var/www/site/cache/dir1, /var/www/site/cache/dir2 or any other.

- "update" button. To update settings. Don`t forget to set the password at the top of the page.


**BACKUP PAGE**

![backup page](http://storage1.static.itmages.ru/i/16/0515/h_1463301314_7848595_fdfc8e32e4.png)

This page lets you manage you file/DB backup.
This option will work if PHP functions such as "system", "exec", "shell_exec" or "passthru" are enabled (any one of them).
For creating/restoring file backup plugin uses "tar -zcf|-zxf" command. For mysql backup plugin uses mysqldump.
Path for backup better to be set out of web directory for better safety. It would accessible and writable for PHP.

You can create either file or database backup just by clicking one button. Also you can create full backup, including files and DB. After creating, you will see available backups, time of creating and file size. If backups are accessible directly from web (saved inside web directory), you also will get the link to download it. If not accessible, you may download it using your FTP access.
Restoring of backups is also available by one click.
