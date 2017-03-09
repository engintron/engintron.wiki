Engintron ships with a "Custom Rules" configuration file to allow you to set (you guessed right) your own custom Nginx rules.

Some examples include:
- HTTP to HTTPS redirects when using CloudFlare
- Specifying domains with dedicated IPs on the system
- Any other global rule (redirect or process)
- Cache exclusions per domain, subdomain or even directory

The "Custom Rules" file is constantly updated with every release of Engintron to include new examples of what's possible. Be sure to check it our here: https://github.com/engintron/engintron/blob/master/nginx/custom_rules

Below we cover a few use cases for such custom rules in Nginx. Remember that you should edit the "Custom Rules" file via Engintron's WHM app. Engintron will NEVER overwrite that file and it will always allow you to peak at the default rules in case you wish to see what's been added/enabled or in case you mess up and wish to revert changes.


## FOR USE WITH CLOUDFLARE

a) If you wish to use CloudFlare for any (or all) of your sites that use your server's SHARED IP address, you will have to provide this shared IP address below otherwise you'll get errors from CloudFlare. Uncomment the following line if all your sites on the shared (main) IP of your server are on CloudFlare:

    set $PROXY_DOMAIN_OR_IP "XXX.XXX.XXX.XXX"; # Use your cPanel's share IP address here

b) If you utilize CloudFlare for domains with dedicated IPs on your cPanel server, you will also have to set the IP for each such domain at the "Domain Exclusions" section lower in this file.

c) It is possible to force-redirect all your domains on CloudFlare to HTTPS if you have SSL enabled in CloudFlare's "Crypto" settings page. Make sure you use "Flexible SSL" there so CloudFlare proxies traffic from HTTPS to Nginx's HTTP port (80). This way you can utilize Nginx's caching & performance benefits to the fullest. If you use "Strict SSL" in CloudFlare's "Crypto" settings page, then CloudFlare will proxy all HTTPS requests to your Apache's HTTPS port (443) and therefore you will miss any benefits from Nginx's caching & overall performance features. To redirect to HTTPS, simply remove ONLY the FIRST # character from each line of the following block and make sure you set the domains you DO NOT want to automatically redirect to HTTPS.

    # === Protocol redirect handling when using CloudFlare [start] ===
    set $redirToSSL "";
    if ($http_cf_visitor ~ '{"scheme":"http"}') {
        set $redirToSSL "on";
    }
    
    # Set each domain you DO NOT want to automatically redirect to HTTPS when using CloudFlare only below
    # and repeat the process with additional "if" blocks for more domains
    if ($host ~ 'domain-to-exclude-from-redirect.com') {
        set $redirToSSL "off";
    }
    if ($redirToSSL = "on") {
        return 301 https://$host$request_uri;
    }
    # === Protocol redirect handling when using CloudFlare [finish] ===



## DOMAIN EXCLUSIONS
By default, Nginx will redirect requests to the right domain IP.

However there are cases where you want to enter a dedicated IP for use with Nginx:

- When you use CloudFlare and sites with dedicated IPs
- When you are working on a domain which does not yet resolve to your server, but you want to access it by modifying your computer's "hosts" file.

To use such domain exclusions, simply enter a domain or subdomain in an "if" block (as shown below) and inside that block set the right shared or dedicated IP to point to.

To exclude domain "example.com", uncomment the following 3 lines and make sure you replace example.com with your actual domain or subdomain and also replace XXX.XXX.XXX.XXX with your actual dedicated or shared IP (depending on the exclusion scenario). Repeat the process for more domains.

    if ($host ~ "example.com") {
        set $PROXY_DOMAIN_OR_IP "XXX.XXX.XXX.XXX";
    }

