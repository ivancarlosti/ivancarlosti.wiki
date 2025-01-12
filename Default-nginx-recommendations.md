## These settings were developed for sites managed by CloudPanel, adjusts may be necessary to make them work in other environments

On WordPress installations, block full access to _xmlrpc.php_:

```
  ### BEGIN Block xmlrpc.php access completely
  location = /xmlrpc.php {
    deny all;
    return 403;
  }
  ### END Block xmlrpc.php access completely
```

In installations where _/.well-known_ may undergo unsolicited changes, save the files in _/.persistent/.well-known_ and search for the files in the folder:

```
  location ~ /.well-known {
    auth_basic off;
    allow all;
    ### BEGIN fixing .well-known deletion
    try_files $uri $uri/ /.persistent$uri =404;
    ### END fixing .well-known deletion
  }
```

In installations where _/.well-known_ may undergo unsolicited changes and nginx serves as a reverse proxy, save the files in _/.persistent/.well-known_ and search for the files in the folder:

```
  location ^~ /.well-known {
    auth_basic off;
    allow all;
    ### BEGIN fixing .well-known deletion
    try_files $uri $uri/ /.persistent$uri @reverse_proxy;
    # try_files $uri @reverse_proxy; #old record
    ### END fixing .well-known deletion
  }
```

In files where CORS is required and considering the correction where _/.well-known_ may undergo unsolicited changes, save the files in _/.persistent/.well-known_ and configure the CORS action:

```
  ### BEGIN Enabling Nostr domain validation and Lightning Address
  location ~.well-known/(nostr.json|lnurlp/*) {
    ### BEGIN fixing .well-known deletion
    try_files $uri $uri/ /.persistent$uri =404;
    ### END fixing .well-known deletion
    add_header Content-Type application/json;
    add_header Access-Control-Allow-Origin *;
  }
  ### END Enabling Nostr domain validation and Lightning Address
```

In YOURLS installations, where it is necessary to change the _index.php_ search to _yourls-loader.php_, change the entry:

```
  ### BEGIN custom entry for YOURLS
  try_files $uri $uri/ /yourls-loader.php$is_args$args;
  # try_files $uri $uri/ /index.php?$args; #old record
  ###  END custom entry for YOURLS
  index index.php index.html;
```

In any installation, you can improve security adding headers on your installation. On this case, it adds HSTS, refuses some permissions like microphone, camera, and add content policy to restrict images, scripts, styles, fonts, frames, objects. You can place these just before your `/.well-known` rules:

```
  ### BEGIN adding security header lines
  add_header Referrer-Policy "same-origin" always;
  add_header X-Content-Type-Options "nosniff" always;
  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";
  add_header Permissions-Policy "geolocation=(), microphone=(), accelerometer=(), camera=(), gyroscope=(), magnetometer=()";
  add_header Content-Security-Policy "img-src 'self' data: https://*.cdn.icc.gg/ https://*.amazonaws.com/ https://*.googleusercontent.com/ https://code.jquery.com/ https://s.w.org/ https://ps.w.org/ https://www.google.com/ https://i.ytimg.com/ https://secure.gravatar.com/; script-src 'unsafe-inline' 'unsafe-eval'; script-src-elem 'self' 'unsafe-inline' https://*.cdn.icc.gg/ https://*.zapwp.com/ https://*.cloudfront.net/ https://code.jquery.com/ https://cdn.jsdelivr.net/ https://plugin.handtalk.me/ https://optimizerwpc.b-cdn.net/ https://www.googletagmanager.com/ https://www.google.com/ https://www.gstatic.com/ https://www.youtube.com/ https://kit.fontawesome.com/ https://googleads.g.doubleclick.net/ https://www.google-analytics.com/ https://cdnjs.cloudflare.com/; style-src 'self' 'unsafe-inline'; style-src-elem 'self' 'unsafe-inline' https://*.cdn.icc.gg/ https://*.zapwp.com/ https://code.jquery.com/ https://cdn.jsdelivr.net/ https://p.typekit.net/ https://use.typekit.net/ https://cdnjs.cloudflare.com/ https://fonts.googleapis.com/ https://www.gstatic.com/; frame-src 'self' https://*.substack.com/ https://www.google.com/ https://www.youtube.com/ https://open.spotify.com/ https://td.doubleclick.net/ https://www.googletagmanager.com/; worker-src 'self' blob:; frame-ancestors 'self'; object-src 'none'; base-uri about:; upgrade-insecure-requests;";
  ### END adding security header lines
```

In any installation with long time caching, you can reduce these caching as suggested, CloudPanel add 1 year cache for some type of files:

```
    ### BEGIN ajust hard cache
    # expires max;
    expires 6h;
    add_header Cache-Control "public, no-transform";
    ### END ajust hard cache
```

You can make a static website server on nginx to act as forwarder without loosing /.well-know functionality. Just add it after .well-know rules:

```
  ### BEGIN Redirect all requests
  location / {
    return 301 https://ivancarlos.com.br/links/;
  }
  ### END Redirect all requests
```
