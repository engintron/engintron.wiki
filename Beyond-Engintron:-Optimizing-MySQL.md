cPanel ships with MySQL un-optimized by default. This is not to ensure compatibility, it's just a process that requires some manual intervention, which is out of the scope of let-cPanel-do-everything that cPanel follows :)

If you use Engintron, you'll notice there's an option to directly edit MySQL's my.cnf file - which is the main configuration file for MySQL. If you don't use Engintron (really?), then simply edit that file (it's located under /etc/my.cnf) using "nano" or an SFTP connection to the root directory of your server, so you can download, edit and then re-upload this file.

Let's assume you use Engintron (the easy way). First copy the optimized MySQL configuration which you can find here: https://gist.github.com/fevangelou/0da9941e67a9c9bb2596

Now paste that into the editor window you see when you click on "Edit my.cnf" in Engintron's WHM app.

Depending on your CPU count and RAM, adapt the configuration based on the comments it has next to each value. if there is no comment beside a value, you don't need to change it.

Once you're ready, save your edits and check the box to restart MySQL. After that, MySQL will use the new configuration.

Now, check your sites. They should work. If they don't, you'll have to check the MySQL error log located at /var/lib/mysql/mysql_error.log

Also consult the my.cnf comments at the top for additional troubleshooting.

If you can't make sense of any issues logged in there, simply revert to the default my.cnf configuration for cPanel which is the following (as of April 2018):

``` 
[mysqld]
innodb_file_per_table=1
default-storage-engine=MyISAM
performance-schema=0
```