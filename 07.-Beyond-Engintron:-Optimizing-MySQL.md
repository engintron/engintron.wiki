cPanel ships with MySQL un-optimized by default. This is not to ensure compatibility, it's just a process that requires some manual intervention, which is out of the scope of let-cPanel-do-everything that cPanel follows :)

If you use Engintron, you'll notice there's an option to directly edit MySQL's my.cnf file - which is the main configuration file for MySQL. If you don't use Engintron (really?), then simply edit that file (it's located under /etc/my.cnf) using "nano" or an SFTP connection to the root directory of your server, so you can download, edit and then re-upload this file.

Let's assume you use Engintron (the easy way). Open up (to edit) my.cnf via Engintron's WHM app dashboard.

Select all the contents of the my.cnf file and delete them.

Now paste back in, the contents of the my.cnf file you'll find here:

https://gist.github.com/fevangelou/0da9941e67a9c9bb2596 (updated July 2016 - now includes a full troubleshooting section)

Depending on your CPU count and RAM, adapt the configuration based on the comments it has next to each value. if there is no comment beside a value, you don't need to change it.

Once you're ready, save your edits and DO NOT check the box to restart MySQL. my.cnf has been saved but unless you execute the following commands ONLY the first time you apply this configuration, MySQL won't restart.

Login via SSH as root user and execute the following commands, line by line:

```
$ rm -rvf /var/lib/mysql/ib_logfile*
$ touch /var/lib/mysql/mysql.sock
$ touch /var/lib/mysql/mysql.pid
$ chown -R mysql:mysql /var/lib/mysql/*
$ mkdir -p /var/run/mysqld
$ touch /var/run/mysqld/mysqld.pid
$ /scripts/restartsrv_mysql
```

MySQL should have restarted by now.

If you have Engintron on, make sure you also restart Nginx.

Now, check your sites. They should work. If they don't, you'll have to check the MySQL error log located at /var/lib/mysql/mysql_error.log

Also consult the my.cnf comments at the top for additional troubleshooting.

If you can't make sense of any issues logged in there, simply revert to the default my.cnf configuration for cPanel which is the following:

```
[mysqld]  
default-storage-engine=MyISAM  
innodb_file_per_table=1  
max_allowed_packet=268435456  
open_files_limit=10000
```