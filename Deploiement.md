# Deploiement Django app with websockets

nginx.conf :

```
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

server {
    listen 80;
    server_name culdechouette.srvz-webapp.he-arc.ch;

    client_max_body_size 4G;

    root /var/www/app/public;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    # Provide access to static folder
    location /static { 
        autoindex on;
        alias /var/www/static/;    
    }

    # WebSocket
    location /ws {
        proxy_pass http://127.0.0.1:6999/ws; # Redirect /ws to daphne adress
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;
        proxy_redirect off;

        # WebSocket proxy.
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    }

    # Serves the uwsgi files
    location / {
        proxy_pass http://127.0.0.1:7020; # Redirect / to uwsgi server
        proxy_redirect off; 

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }

    location @wsgi {
        proxy_pass http://127.0.0.1:7020;
    }
}
```

uwsgi.ini :

```
[uwsgi]
plugin=python3

; Use http sockets to allow websockets
;socket=/tmp/uwsgi.sock
http-socket=127.0.0.1:7020
chmod-socket=777
uid=www-data
gid=www-data


; Environment variables from the container.
envdir=/etc/container_environment
; Application should exist within a virtualenv.
chdir=/var/www/culdechouette/current/culdechouette/
virtualenv=/var/www/culdechouette/shared/env
module=culdechouette.wsgi:application

http-websockets = true
; Autostart daphne with the uwsgi server on port 6999 to serve the websockets with asgi module
attach-daemon =/var/www/culdechouette/shared/env/bin/daphne -p 6999 culdechouette.asgi:application
; Specify the settings file on the server, allow different settings on deployment and local
env=DJANGO_SETTINGS_MODULE=culdechouette.settings-deploy


; Logging
logto=/var/www/logs/uwsgi.log
```