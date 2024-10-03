To redirect non-https request to https website and fix domain:

```
# BEGIN Redirect any domain to https and to correct domain #
  RewriteCond %{HTTP:X-Forwarded-Proto} !https
  RewriteCond %{HTTPS} off
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
  RewriteCond %{HTTP_HOST} !^pad.vg$ [NC]
  RewriteRule ^(.*)$ https://pad.vg/$1 [L,R=301]
# END Redirect any domain to correct domain #
```

To block WordPress login from invalid referer on wp-login.php/wp-admin:

```
### Block login from invalid referer wp-login.php/wp-admin block ###
RewriteEngine on
  RewriteCond %{REQUEST_METHOD} =POST
  RewriteCond %{HTTP_REFERER} !pad\.vg [NC]
  RewriteCond %{REQUEST_URI} ^(.*)?wp-login\.php(.*)$ [OR]
  RewriteCond %{REQUEST_URI} ^(.*)?wp-admin$
RewriteRule ^(.*)$ - [R=403,L]
################################################################ END
```

To block xmlrpc.php access completely (recommended usage of a plugin instead of this)

```### Block xmlrpc.php access completely ###
<Files xmlrpc.php>
  order deny,allow
  deny from all
</Files>
###################################### END
```
