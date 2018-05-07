# Version 1.50.0 (in release candidate)

In *application.yml* :

* Remove the following key : 

>     kernel.maxUserMembershipsPerPage

* Add the following key :

>     application.importPassword

The page `/my/network` no longer exists and is automatically redirected to `/my/organization`. Please update your links to this page.

# Version 1.49.0 (in production)

You should add secret, siteKey and account_uri in *application.yml* for the reCaptcha Google API
```
// application.yml
kernel:
  account_uri: 
captcha:
  secret: 
  sitekey: 
```
# Version 1.48.0 (current)

In *application.yml* : 

* Remove the following keys : 

>     application.imageBlacklistTtl
>     application.installedStatusTtl
>     application.catalogCacheTtl

* Update mail configuration

# Version 1.44.0

Before restarting the application, clean up the `sitemap` and `sitemapheader` collections.

In *application.yml*, add the following keys :

    spring.output.ansi.enabled: DETECT

    server:
      compression.enabled: true

    # only for 64x64 pngs which should be mostly below 5000B
    multipart.max-file-size: 20KB

And remove the `web.maxUploadSize` key.

# Version 1.43.0

In *application.yml*, apply the following changes : 
* Remove *spring.thymeleaf.cache* property (automatically managed by Spring Boot)

# Version 1.37

In *application.yml*, apply the following changes : 
* Change Kernel's URL to https (instead of http)
