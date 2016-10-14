There are times when you'll want to exclude specific domains or domains paths from micro-caching. For example a forum website that it's not easy to make cookie-based exclusions for or custom apps that require a full path exclusion only.

Since the magic of micro-caching happens inside the file "proxy_params_dynamic" (which you can modify directly within Engintron's WHM app), here's a nice example of how to exclude specific domains and domain paths.

Open up the file "proxy_params_dynamic" in Engintron's WHM app and right after:
```
set $CACHE_BYPASS_FOR_DYNAMIC 0;
set $EXPIRES_FOR_DYNAMIC "1s";
```

add the following configuration blocks:
```
# Disable micro-caching for specific paths
set $SITE_URI "$host$request_uri";
if ($SITE_URI ~* "domain1.tld|forum.domain2.tld|domain3.tld/community|domain4.tld/path/to/some/form") {
    set $CACHE_BYPASS_FOR_DYNAMIC 1;
    set $EXPIRES_FOR_DYNAMIC 0;
}
```

Let's see what happens here.

First we create a variable for Nginx to hold the entire current URL as served to your site visitors. Then, inside the if statement's condition, we execute domain-only and domain path exclusions based on simple regular expressions. Each exclusion is separated from the next using the colon (|) character.

So in the example above, we exclude:
* The domain "domain1.tld" and all its subdomains ENTIRELY. This is because "www.domain1.tld" and "subdomain.domain1.tld" both include "domain1.tld" in them and since this is a regular expression, the exclusion is matched for both.
* The subdomain "forum.domain2.tld" and all its contents are excluded entirely from caching. However "domain2.tld" and of course "www.domain2.tld" (if the latter exists in your DNS setup) are both NOT excluded.
* The domain path "domain3.tld/community" and all URLs including that path are completely excluded from caching. So "www.domain3.tld/community/login" and "www.domain3.tld/community/latest-posts" are both excluded entirely from caching.
* The domain path (probably to a single page) "domain4.tld/path/to/some/form" is entirely excluded from caching.

Remember that after you do any such changes to your "proxy_params_dynamic" file you have to:
a) First check if Nginx's configuration is valid - you may have mistyped something
b) Restart Apache & Nginx afterwards
c) Finally note down your changes as when Engintron is updated, you will lose these changes and you'll have to re-apply them. However the plan for Engintron v1.8.x+ is to allow you to move such changes into your "custom_rules" file so they are left intact on subsequent Engintron updates.