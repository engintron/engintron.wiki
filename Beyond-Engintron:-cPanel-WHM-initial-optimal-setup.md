Engintron will make your cPanel based server fly, but it's important to have cPanel/WHM properly configured already.

Here are some basic configuration steps that we generally follow in cPanel server deployments of all sizes.

_(These steps are generally recommended for newly launched cPanel servers)_


### Configure your cPanel/WHM server
- Set the server time under: Home » Server Configuration » Server Time
- If you're using Google Analytics or don't care about statistics gathering, disable all statistics software under: Home » Server Configuration » Statistics Software Configuration
- Set this if it's not already setup by your hosting company: Home » Networking Setup » Resolver Configuration
- Disable unneeded services (e.g. DNS or mail services or spamd)
- Enable shell fork bomb protection under: Home » Security Center » Shell Fork Bomb Protection
- Enable: Home » Security Center » cPHulk Brute Force Protection - make sure to whitelist the IPs through which you'll be logging into your server as root.
- Install CSF (an IPTables frontend & more) and make sure ports 8080 & 8443 are open. More info at: http://www.configserver.com/free/csf/install.txt - If you're wondering why these ports, well, these are used by Apache (8080) when you have Nginx installed via Engintron and port 8443 is to be used in the future by Engintron.
- Update MySQL under Software » MySQL Upgrade
- If you are (still) using EasyApache 3, you can install this EasyApache build https://engintron.com/files/cpanel/engintron.dtd under Software » EasyApache (Apache Update) - make sure you select FCGI in the PHP Handler option (if it's not already selected) and definitely go for Apache 2.4.
- If you are using EasyApache 4, a great start is the profile named "All PHP Options + OpCache".
- Follow the rest of the "Beyond Engintron" guides in this wiki to optimize Apache, MySQL, PHP/FastCGI, CentOS and also install APC(u) for PHP.
- Install Engintron (of course) :)
- Finally, setup your user accounts and domains in cPanel/WHM
