`server {`
    `listen   80 default;`
    `listen   [::]:80 default ipv6only=on;`

    `listen 443 ssl;`
    `#Change this if you are using default nginx folders`
    `root        /var/www/html;`
    `access_log  /var/www/html/logs/access.log;`
    `error_log   /var/www/html/logs/error.log;`

    `index index.html index.htm index.php;`
    `#Put your site name here`
    `server_name SITENAME.DOMAIN;`
    `#Change these locations based on the location of your SSL certs, if you are not using any, comment these lines out`
    `ssl_certificate /etc/nginx/ssl/unified.crt;`
    `ssl_certificate_key /etc/nginx/ssl/ssl.key;`

    `fastcgi_index  index.php;`
    `fastcgi_param  SCRIPT_FILENAME /var/www/html/$fastcgi_script_name;`
    `fastcgi_param  SCRIPT_NAME     $fastcgi_script_name;`
    `fastcgi_buffer_size 8k;`
    `fastcgi_buffers 16 128k;`
    `fastcgi_read_timeout 600;`
    `include        fastcgi_params;`

    `rewrite "^(.*)/_images/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" //images// break;`
    `rewrite "^(.*)/_thumbs/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28}).*$" //thumbs// break;`
    `rewrite "^(.*)/(.*)\.(php|css|js|gif|png|jpg|ico|html|manifest|appcache|txt|jar)$" //. break;`
    `rewrite "^(.*)/(.*)\?(.*)$ //index.php?q=&" last;`
    `rewrite "^(.*)/(.*)$ //index.php?q=" last;`
    `rewrite ^/(.*)$ /index.php?q= last;`

        `location ~ /_?(images|thumbs)/ {`
                `default_type image/jpeg;`
                `expires         30d;`
        `}`

        `location ~ /data\/cache/ {`
                `expires         10d;`
        `}`
        `location ~ \.php$ {`
                `try_files $uri =404;`
                `fastcgi_pass unix:/var/run/php5-fpm.sock;`
                `fastcgi_index index.php;`
                `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
                `include fastcgi_params;`
    `}`
`}`