The nGinx configuration with Passenger is standard except for:
* Rails assets serving
* SemiStatic system assets (currently Paperclip) serving (images, documents, etc.)
* Pagination (when used) is dynamic and needs to be directed to the Rails app. 
    
      server {
        listen 80;

        # Add locale directory to the root directory
        root /home/my-app/public/en;
        passenger_app_root /home/my-app;

        location ~ ^/assets/  {
          expires 1y;
          add_header Cache-Control public;
          break;
        }

        # Paperclip will upload assets to /public/system... without a cache busting string
        # so we simply set a reasonable expiry date on them
        location ~ ^/system/  {
          expires 1y;
          add_header Cache-Control public;
          break;
        }

        # Check for query strings specifying pagination. eg http://my-add.com/features/stuff?page=2 will
        # be caught and directed to the Rails app instead of the static pages.
        location / {
          if ( $arg_page ) { root /home/my-app; }
          if ( $arg_per ) { root /home/my-app; }
        }
      }