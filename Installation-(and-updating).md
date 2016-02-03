# Requirements

1. At the time of writing (Feb 2, 2016), Engintron is compatible with EasyApache 3 only, as EasyApache 4 is still in beta and there's currently a bug with it that prevents Nginx from installing onto the system. The cPanel team have promised to fix this pretty soon (you can follow this thread in the cPanel forums: https://forums.cpanel.net/threads/why-does-easyapache4-block-nginx-installation-using-yum-official-nginx-repos.524241/)

2. Engintron has been fully tested and working in CentOS 6, the most popular & stable version of CentOS currently in use with cPanel. We are aware of certain installation issues with Cent OS 7 which should be resolved in v1.5.1 of Engintron to be released within the first days of Feb 2016.


# Installing Engintron for the first time

Installation is a process that lasts only a few minutes. You'll need root SSH access to your cPanel server. Also check the current requirements (listed lower). If everything is ok, log in as root and type the following commands, one at a time:

_$ cd /  
$ rm -f engintron.sh  
$ wget [https://raw.githubusercontent.com/nuevvo/engintron/master/engintron.sh](https://raw.githubusercontent.com/nuevvo/engintron/master/engintron.sh)  
$ bash engintron.sh install_

The process will take a couple of minutes to complete and after that, Engintron will be installed on your cPanel server. Engintron has a nice user interface which is activated inside WHM, under the Plugins section. After installation, refresh WHM in your browser and you should see Engintron in the Plugins section (that the absolute last section in WHM's sidebar).

In there, you'll find basic options to control Nginx, Apache and MySQL, all in one convenient place. Additionally, you can edit all of Nginx's configuration files (as well as some from Apache & MySQL) to get even more from Engintron (like enabling the micro-cache). If however all you want is to accelerate static content delivery, then Engintron is already setup for you and you don't need to do anything more.

Inside the Engintron app dashboard you'll also find some handy utilities to monitor things like your Nginx access & error logs, check processes on your server or see incoming traffic on port 80.


# Update Engintron

To re-install or update Engintron (so you get updates to the configurations in Nginx or the Engintron WHM app dashboard), simply follow the same process as described in the installation section above.

HOWEVER, if you have customized any of the 5 main Nginx configuration files (nginx.conf, the 3 proxy_params_* files & default.conf), please back up your changes, so you can paste them back after the update. Engintron will always override those upon re-installation or update to ensure things always work.

If for some reason you forget to do this, login as root and navigate to Nginx's files to retrieve the backups of the configuration files which are automatically created when you re-install/update Engintron:

_$ cd /etc/nginx  
$ cat nginx.conf.bak  
$ cat proxy_params_common.bak  
$ cat proxy_params_dynamic.bak  
$ cat proxy_params_static.bak  
$ cat conf.d/default.conf.bak_

This way you can view your previous changes so you can copy them to the new configuration files installed.