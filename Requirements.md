A few things to keep in mind before installing Engintron.

a) As of v1.8.0, Engintron has to perform constant file operations within cPanel to make sure HTTPS works smoothly. Since Engintron is built in Bash & PHP, it's mandatory that open_basedir protection is disabled in your system. If you're using the right build mode for PHP (aka you DON'T use mod_dso), the file system's restrictions in access rights and file ownership will prevent you from having any issues.

b) If you use a firewall like CSF (or similar), please make sure ports 8080 and 8443 are enabled. Apache will use these when Nginx binds to ports 80 and 443 to handle HTTP and HTTPS traffic respectively.

c) If you already had some other Nginx for cPanel plugin installed on your system, please make sure you've uninstalled it first.