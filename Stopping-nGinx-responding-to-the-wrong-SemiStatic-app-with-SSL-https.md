If you have more than one SemiStatic website on your server and you use SSL/HTTPS then you should take care to configure the nGinix webserver so that it does not serve pages from the wrong SemiStatic app. In general your nGinx configuration with English and German version websites will look something like this:

    # Route www. subdomain to domain for better SEO
    server {
      server_name  www.mywebsite.com;
      rewrite ^    https://mywebsite.com$request_uri?;
    }
    
    server {
      server_name  www.mywebsite.de;
      rewrite ^    https://mywebsite.de$request_uri?;
    }

    server {
      #
      # Required for SSL redirect
      #
      listen 80;
      server_name mywebsite.com;
      return  302 https://$server_name$request_uri;
    }

    server {
      #
      # Required for SSL redirect
      #
      listen 80;
      server_name mywebsite.de;
      return  302 https://$server_name$request_uri;
    }


    server {
      # mywebsite.com
      # listen 80;

      # Start of SSL
      listen 443 ssl;
      ssl on;
      ssl_certificate /etc/letsencrypt/live/mywebsite.com/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/mywebsite.com/privkey.pem;
      ssl_trusted_certificate /etc/letsencrypt/live/mywebsite.com/chain.pem;

      # Disable SSL v2
      # more here: https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html
      ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
      # end of ssl

      server_name mywebsite.com;

      # Gzip of favicon causes problems for some browsers, the following
      # will stop it being zipped
      gzip_min_length 8200;

      # Add locale directory to the root directory
      root /home/bl/mywebsite/public/en;
      passenger_app_root /home/bl/mywebsite;

      # Put a long expiry on assets as they have a cache bursting string anyway
      location ~ ^/(assets)/  {
        expires 1y;
        add_header Cache-Control public;
        break;
      }

      # Paperclip will upload assets to /public/system... without a cache busting string
      # so we simply set a reasonable expiry date on them
      location ~ ^/(system)/  {
        expires 1y;
        add_header Cache-Control public;
        break;
      }
    
      expires    modified 1s;
      add_header Cache-Control public;

      client_max_body_size 20m;

      rails_env production;
      passenger_enabled on;
    }

    server {
      # mywebsite.de
      # listen 80;

      # Start of SSL
      listen 443 ssl;
      ssl on;
      ssl_certificate /etc/letsencrypt/live/mywebsite.de/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/mywebsite.de/privkey.pem;
      ssl_trusted_certificate /etc/letsencrypt/live/mywebsite.de/chain.pem;

      # Disable SSL v2
      # more here: https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html
      ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
      # end of ssl

      server_name mywebsite.de;

      # Add locale directory to the root directory
      root /home/bl/mywebsite/public/de;
      passenger_app_root /home/bl/mywebsite;

      location ~ ^/(assets)/  {
        expires 1y;
        add_header Cache-Control public;
        break;
      }

      # Paperclip will upload assets to /public/system... without a cache busting string
      # so we simply set a reasonable expiry date on them
      location ~ ^/(system)/  {
        expires 1y;
        add_header Cache-Control public;
        break;
      }

      expires    modified 1s;
      add_header Cache-Control public;

      client_max_body_size 20m;

      rails_env production;
      passenger_enabled on;
    }

However, with this configuration nGinix would call passenger to accept requests for pages from one domain (e.g. the en domain mywebsite.com) on the other domain (eg. the 'de' domain mywebsite.de). For example, if this URL existed:

    https://mywebsite.com/entries/22-hello-to-english-readers
then nGinix will all passenger to respond to this URL as well:

    https://mywebsite.de/entries/22-hello-to-english-readers
This problem can get even worse if you have say another SemiStatic website say a-different-website.nl as it could happen that nGinix and passenger would respond to this URL:

    https://a-different-website.nl/entries/22-hello-to-english-readers
It should be noted that this is not a problem with SemiStatic, rather a problem in understanding how nGinix services requests. A detailed explanation can be found here: ["Why your nginx server is responding to the wrong page"](https://www.itworld.com/article/2987967/data-center/why-your-nginx-server-is-responding-with-content-from-the-wrong-site.html)

Adapt the following configuration depending on where your nGinx is located. If your nginix is situated in `/opt/nginx`, the error can be solved by creating a default https server at the top of your configuration:

    server {
        server_name _;
        listen       80  default_server;
        return       404;
    }
    
    server {
        listen 443 ssl;
        server_name _;
        ssl_certificate /usr/local/nginx/ssl/nginx.crt;
        ssl_certificate_key /usr/local/nginx/ssl/nginx.key;
        return       404;
    }

This nGinx server will now match to certificates that are not on `mywebsite.com`, `mywebsite.de` and `a-different-website.nl`. You will now correctly get 404 errors incorrect domain/website combinations.
 
The certificate for this page can be self generated as it will only return a 404 error. Generate your certificate with:

    sudo openssl req -x509 -nodes -days 1000 -newkey rsa:2048 -keyout /usr/local/nginx/ssl/nginx.key -out /usr/local/nginx/ssl/nginx.crt


