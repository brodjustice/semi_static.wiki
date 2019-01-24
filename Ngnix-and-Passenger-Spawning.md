If all goes well then your semi-static website will mainly be serving up cached pages from the 'public/en', 'public/de' etc. directories of your app. This is great but for the Ngnix and Passenger webserver/app server combination you may notice the following.

Since your pages are all cached after the first hit, the passenger process exits thinking there is nothing more to do. Now when the webserver must send a page which has not yet been cached, it has to restart passenger and this may take 20 seconds or more. The way to fix this is to play with the passenger settings, we recommend something like this:

`http {`
    `passenger_spawn_method smart;`
    `passenger_pool_idle_time 0;`
    `...`




