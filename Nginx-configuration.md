## Using a reverse proxy
The following are barebones examples of an nginx proxy for liteshort, meaning it doesn't have SSL or anything fancy. Security changes too often for it to be documented here. You may also use a non-nginx webserver by making a config equivalent for it based upon the following configurations. Make sure your webserver is serving the /static/ folder. While liteshort can serve the folder, webservers are much more efficient at serving static files.

### On domain root


```
server {

    listen 80;

    server_name example.com;
    
    location ^~ /static/  {
         include  /etc/nginx/mime.types;
         root /usr/lib/python3/dist-packages/liteshort; # path of liteshort install, this is the default on Ubuntu/Debian
    }

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/run/liteshort.sock;
    }
}
```

### On a subdomain
First, make sure `site_domain` and `subdomain` options are set in config.yml. If you want the web interface on a subdomain, but the actual shortlinks on the main domain, as seen on the [demo site](https://ls.ikl.sh), use a configuration akin to the following. Make sure that anything you want to happen before liteshort, like a homepage on /, has its location block BEFORE the rewrite block. Nginx goes in numerical order of location blocks, so the rewrite location block will redirect everything on / to liteshort if not the last block.

```
server {

    listen 80;

    server_name subdomain.example.com;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/run/liteshort.sock;
    }
}

server {

    listen 80;
 
    server_name example.com;
    
    location ^~ /static/  {
         include  /etc/nginx/mime.types;
         root /usr/lib/python3/dist-packages/liteshort; # path of liteshort install, this is the default on Ubuntu/Debian
    }
    
    location / {
        rewrite /example/subdomain.example(.+) /$1 break;
        include uwsgi_params;
        uwsgi_pass unix:/run/liteshort.sock;
    }
}
```
