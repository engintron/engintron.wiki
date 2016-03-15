_(Last updated: Feb 2016)_

This is a first draft of the new features to include in upcoming updates of Engintron, starting from version 1.5.1.


### Features to consider for versions 1.5.x+ but before v2.0.0

* Allow engintron.sh to auto-update itself whenever executed.
* Add port 8080 exclusion in CSF (if it exists and it's enabled).
* Add APC(u) & Opcache GUIs for globally monitoring and controlling APC(u) & Opcache respectively
* Generate free SSL certificates for all your server's domains using the newly founded SSL certificate authority "Let's Encrypt" (https://letsencrypt.org/)
* If there is no need for SSL certificates, include a universal definition in Nginx for HTTS traffic as well, using a self signed certificate. When combined with a UCC/SAN SSL certificate (aka multi domain SSL certificate), it can directly provide SSL support for all domains on your cPanel server without setting up individual SSL certificates per domain. If you don't want to use a UCC/SAN SSL certificate and CloudFlare is an option for you, if you hook up all your cPanel server's domain to CloudFlare, you can use the "strict SSL" option in CloudFlare to provide a valid SSL certificate to all your domains by using an SSL connection between CloudFlare and your server.
* If you use CloudFlare, add an option to define domains to be excluded from switching to SSL mode. This will be a textarea form field to list domains to exclude and this will simply generate the appropriate Nginx rules.
* New "optimize" option along with "install" and "remove" for engintron.sh. This option will identify the system's CPU and RAM and depending on your cPanel's server setup, it will install & configure APC(u) and it will optimize Apache, MySQL, FastCGI's php.conf and /etc/sysctl.conf (system wide tweaks). It's essentially what the "Beyond Engintron" guides describe in the Engintron Wiki, only the entire process will be automated.
* Update the Engintron WHM app dashboard with a new configuration page that will automate tasks like enabling micro-cache or enabling CloudFlare support, without the need to modify any configuration files directly.
* Add controls in the Engintron WHM app dashboard to directly update Engintron (or remove it should you ever want to do that)
* Add a more "controlled" caching option for popular CMSs like WordPress (and others I presume), in order to provide further performance improvements with a cache the expires after minutes, not just a 1 second micro-cache. The point is to apply rules specific to these CMSs so user generated content is properly excluded from caching.
* Utilities: add option to purge all Apache logs with a single command in the Engintron WHM app dashboard - especially useful when your logs grow fast consuming GBs of disk space.
* Utilities: integrate MySQL diagnostics tools like tuning-primer.sh or MySQLTuner.pl,
* Utilities: integrate the MySQL Frag Finder (& Fixer) tool to easily optimize all the server's databases, either manually or via a cron job.
* Utilities: crontab editor for the root user to easily add/edit custom system-wide cron jobs.
* Utilities: add option to purge all Nginx logs with a single command in the Engintron WHM app.


### Features to consider for v2.0.0

* Redesigned WHM app dashboard for Engintron - the purpose is to make Engintron your go-to dashboard when logged in WHM
![Engintron v2](https://engintron.com/assets/screenshots/2.0.0_mockup.png)


### COMPLETED

* Enable IPv6 support [added in v1.5.1]
* CentOS 5 compatibility [added in v1.5.1]
* Added option to enable/disable Engintron without completely uninstalling it. Nginx switches to port 8080 and Apache switches to port 80 when you run "$ bash /engintron.sh disable". If you run "$ bash /engintron.sh enable" Nginx reclaims port 80 and Apache takes port 8080.
