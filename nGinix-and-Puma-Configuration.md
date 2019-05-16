The nGinx configuration with Puma is much the same as standard except for Rails assets serving and SemiStatic system assets serving (images, documents, etc.):

    upstream my-app {
      server unix:///home/bl/my-app/tmp/my-app.sock;
    }
    
    server {
      listen 80;
      server_name my-app.com;
      root /home/bl/my-app/public/en; # Or whatever your application location is
    
      location / {
        proxy_pass http://my-app; # match the name of upstream directive which is defined above
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      }
    
      location ~* ^/system/ {
        # reasonable expiry date
        expires 6m;
        add_header Cache-Control public;
    
        # Some browsers still send conditional-GET requests if there's a
        # Last-Modified header or an ETag header even if they haven't
        # reached the expiry date sent in the Expires header.
        add_header Last-Modified "";
        add_header ETag "";
        break;
      }
    
      location ~* ^/assets/ {
        # Per RFC2616 - 1 year maximum expiry
        expires 1y;
        add_header Cache-Control public;
    
        # Some browsers still send conditional-GET requests if there's a
        # Last-Modified header or an ETag header even if they haven't
        # reached the expiry date sent in the Expires header.
        add_header Last-Modified "";
        add_header ETag "";
        break;
      }
    }

You need some method to auto-start and/or restart Puma, but the basic command is:

    bundle exec puma -e production -b unix:///home/bl/my-app/tmp/my-app.sock

