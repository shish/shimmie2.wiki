```nginx
# Updated lighttpd config snippet for enabling Pretty URLs.
# Adapted from .htaccess file.
# The old snippet is below, just in case.

server.modules += ( "mod_rewrite" )

url.rewrite-once = (
	"^/_(images|thumbs)/([0-9a-f]{2})([0-9a-f]{30})" => "/data/$1/$2/$2$3"
)

# For some reason mod_alias is not triggering BEFORE this rewrite so I had to filter the request out.
url.rewrite-if-not-file = (
	"^(?!/phpmyadmin)([^\?]+)(\?(.*))?" => "/index.php?q=$1&$3"
)

```

```nginx
# Example lighttpd config snippet for enabling Pretty URLs.
# You'll probably want to wrap this in a $HTTP["host"] block, so that it only
# applies to the host that you're running Shimmie on.

server.modules += ("mod_rewrite")

url.rewrite-repeat = (
	"^/_images/([0-9a-f]{2})([0-9a-f]{30}).*" => "images/$1/$1$2",
	"^/_thumbs/([0-9a-f]{2})([0-9a-f]{30}).*" => "thumbs/$1/$1$2"
)

url.rewrite-if-not-file = (
	"^([^\?]+)(\?(.*))?" => "/index.php?q=$1&$3"
)
```