```nginx
server {
    #listen   80 default;

    #comment this line out and uncomment the line above if you're not using ssl
    listen 443 ssl;
    #change these based on where your html folders are located, nginx 1.4.1 on Ubuntu is in /usr/share/nginx/html
    root        /var/www/html;
    access_log  /var/www/html/logs/access.log;
    error_log   /var/www/html/logs/error.log;

    index index.html index.htm index.php;
    #make sure you put your server's fully qualified domain name in the server_name
    server_name DOMAINNAME;
    #If you aren't using SSL on your site, comment the next two lines out
    ssl_certificate /etc/nginx/ssl/unified.crt;
    ssl_certificate_key /etc/nginx/ssl/ssl.key;

    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME /var/www/html/$fastcgi_script_name;
    fastcgi_param  SCRIPT_NAME     $fastcgi_script_name;
    fastcgi_buffer_size 8k;
    fastcgi_buffers 16 128k;
    fastcgi_read_timeout 600;
    include        fastcgi_params;
    #Comment or remove all the rewrites out if you don't want to use nice URLs
    rewrite "^(.*)/_images/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" /$1/images/$2/$2$3$4 break;
    rewrite "^(.*)/_thumbs/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" /$1/thumbs/$2/$2$3$4 break;
    rewrite "^(.*)/(.*)\.(php|css|js|gif|png|jpg|ico|html|manifest|appcache|txt|jar)$" /$1/$2.$3 break;
    rewrite "^(.*)/(.*)\?(.*)$ /$1/index.php?q=$2&$3" last;
    rewrite "^(.*)/(.*)$ /$1/index.php?q=$2" last;
    rewrite ^/(.*)$ /index.php?q=$1 last;

        location ~ /_?(images|thumbs)/ {
                default_type image/jpeg;
                expires         30d;
        }

        location ~ /data\/cache/ {
                expires         10d;
        }

        location ~ \.php$ {
                try_files $uri =404;
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
    }
}
#comment or delete everything after this if you're not using ssl
server {
       listen         80;
       server_name    SERVERNAME;
       return         301 https://$server_name$request_uri;
}
```