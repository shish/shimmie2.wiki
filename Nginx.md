```nginx
server {

    ####################
    # General Settings #
    ####################

    listen 443 default ssl spdy;

    root        /var/www/html;
    access_log  /var/www/html/logs/access.log;
    error_log   /var/www/html/logs/error.log;

    server_name    DOMAINNAME;

    ################
    # TLS Settings #
    ################

    ssl_prefer_server_ciphers on;
    ssl_certificate /etc/nginx/ssl/unified.crt;
    ssl_certificate_key /etc/nginx/ssl/ssl.key;
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    ssl_ciphers 'ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_dhparam /etc/nginx/ssl/dhparams.pem;
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/nginx/ssl/ca-certs.pem;
    ssl_session_cache shared:SSL:10m;

    ########################
    # PHP/FastCGI Settings #
    ########################

    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME /var/www/html/$fastcgi_script_name;
    fastcgi_param  SCRIPT_NAME     $fastcgi_script_name;
    fastcgi_buffer_size 8k;
    fastcgi_buffers 16 128k;
    fastcgi_read_timeout 600;
    include        fastcgi_params;

    #################
    # Rewrite Rules #
    #################

    rewrite "^(.*)/_images/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" /$1/images/$2/$2$3$4 break;
    rewrite "^(.*)/_thumbs/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" /$1/thumbs/$2/$2$3$4 break;
    rewrite "^(.*)/(.*)\.(php|css|js|gif|png|jpg|ico|html|manifest|appcache|txt|jar|zip)$" /$1/$2.$3 break;
    rewrite "^(.*)/(.*)\?(.*)$ /$1/index.php?q=$2&$3" last;
    rewrite "^(.*)/(.*)$ /$1/index.php?q=$2" last;
    rewrite ^/(.*)$ /index.php?q=$1 last;

    ##################
    # Cache settings #
    ##################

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
server {

       ##################
       # HTTPS Redirect #
       ##################

       listen         80;
       server_name    DOMAINNAME;
       return         301 https://$server_name$request_uri;
}
```

Replace DOMAINNAME with your server's fully qualified domain name(FQDN). If you do not wish to use TLS, comment out the TLS Settings area, and change "listen 443 default ssl spdy;" to "listen 80 default", and either comment out or remove the HTTPS redirect server block.