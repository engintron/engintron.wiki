Starting from version 1.6.0, we have made the option to integrate CloudFlare with Engintron a little simpler.

With the introduction of the "custom_rules" Nginx configuration file, you have a fully documented way to setup CloudFlare for use with Engintron.

What you essentially need to do is set your server's IP addresses (the shared IP as well as any dedicated IPs pointing to certain domains) and then restart Nginx. All this process can be done entirely via the Engintron app in WHM.

And we even include a few handy redirect tools for HTTPS to HTTP (with exclusions of course) so you don't have to create page rules in CloudFlare for each domain or add .htaccess rules in Apache.

There are a few important things to remember though:

- If you use SSL via CloudFlare, make sure you choose "Flexible SSL" inside "Crypto" settings. This way all HTTPS traffic from CloudFlare will be proxied to your Nginx HTTP port and thus you'll benefit both in terms of caching and overall performance.
- If you have domains on CloudFlare that use or don't use CloudFlare's SSL features, but they DO have dedicated IP addresses on your server, then you will have to apply separate definitions for each such domain inside your "custom_rules" file. HTTPS or HTTP traffic being proxied to your server will now always be served from Nginx.
- If you have domains on CloudFlare that use or don't use CloudFlare's SSL features, but they DO have dedicated SSL certificates on your server and you wish to make use of these certificates as well (for extra security), then inside each domain's "Crypto" settings in CloudFlare, choose "Strict SSL", so all HTTPS traffic from CloudFlare will be proxied to your Apache's HTTPS port. In this case you won't benefit from Engintron's caching. This is something that we'll address when we integrate Let's Encrypt to Engintron. However, it is possible to have Nginx respond for these domains as well, but that requires additional configuration which is part of our premium services (as it's a custom tailored solution, really). If you want help with that, you can contact us at: engintron [at] gmail [dot] com