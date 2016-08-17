_(Last updated: Aug 2016)_

### Features to consider for Engintron v1.7.0 or newer (but before v2.0.0)

* Refactor codebase, group all files under /usr/local/src/engintron/ & /etc/nginx/ with symlinks to everywhere else.
* Update the Engintron WHM app dashboard with a new configuration page that will automate tasks like enabling micro-cache or enabling CloudFlare support, without the need to modify any configuration files directly.
* Add a more "controlled" caching option for popular CMSs like WordPress (and others I presume), in order to provide further performance improvements with a cache the expires after minutes, not just a 1 second micro-cache. The point is to apply rules specific to these CMSs so user generated content is properly excluded from caching.
* Generate free SSL certificates for all your server's domains using the newly founded SSL certificate authority "Let's Encrypt" (https://letsencrypt.org/)
* If there is no need for SSL certificates, include a universal definition in Nginx for HTTS traffic as well, using a self signed certificate. When combined with a UCC/SAN SSL certificate (aka multi domain SSL certificate), it can directly provide SSL support for all domains on your cPanel server without setting up individual SSL certificates per domain. If you don't want to use a UCC/SAN SSL certificate and CloudFlare is an option for you, if you hook up all your cPanel server's domain to CloudFlare, you can use the "strict SSL" option in CloudFlare to provide a valid SSL certificate to all your domains by using an SSL connection between CloudFlare and your server.
* Add port 8080 exclusion in CSF (if it exists and it's enabled).
* If you use CloudFlare, add an option to define domains to be excluded from switching to SSL mode. This will be a textarea form field to list domains to exclude and this will simply generate the appropriate Nginx rules.
* New "optimize" option along with "install" and "remove" for engintron.sh. This option will identify the system's CPU and RAM and depending on your cPanel's server setup, it will install & configure APC(u) and it will optimize Apache, MySQL, FastCGI's php.conf and /etc/sysctl.conf (system wide tweaks). It's essentially what the "Beyond Engintron" guides describe in the Engintron Wiki, only the entire process will be automated.
* Utilities: add option to purge all Apache logs with a single command in the Engintron WHM app dashboard - especially useful when your logs grow fast consuming GBs of disk space.
* Utilities: integrate MySQL diagnostics tools like tuning-primer.sh or MySQLTuner.pl,
* Utilities: integrate the MySQL Frag Finder (& Fixer) tool to easily optimize all the server's databases, either manually or via a cron job.
* Utilities: Add APC(u) & Opcache GUIs for globally monitoring and controlling APC(u) & Opcache respectively
* User cPanel option to enable/disable Nginx per domain or per account.
* Proper proxying for webmail.*, cpanel.* etc. subdomains.
* Proper AWStats logging.


### Features to consider for Engintron v2.0.0 or newer

* Redesigned WHM app dashboard for Engintron - the purpose is to make Engintron your go-to dashboard when logged in WHM
![Engintron v2](https://engintron.com/assets/screenshots/2.0.0_mockup.png)
