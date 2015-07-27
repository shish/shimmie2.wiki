```nginx
vcl 4.0;

backend default {
    .host = "127.0.0.1";
    .port = "81";
}

acl purgers {
    "127.0.0.1";
}

sub vcl_recv {
    if (req.method == "PURGE") {
        if (!client.ip ~ purgers) {
            return (synth(405, "Method not allowed"));
        }
        return (purge);
    }

    # normalise inputs
    if (req.http.host == "www.rule34.paheal.net") {
        set req.http.host = "rule34.paheal.net";
    }
    if (req.http.host ~ "rule34-data-\d+\.paheal\.net") {
        set req.http.host = "rule34-data-000.paheal.net";
    }
    if (req.url ~ "^/(_images|_thumbs)/") {
        # the image name doesn't matter, but there needs to be one. Since thumbs are always
        # thumb.jpg and images are frequently changing, let's use thumb.jpg for both
        set req.url = regsub(req.url, "^/(_images|_thumbs)/([0-9a-f]{32})/.*", "/\1/\2/thumb.jpg");
    }
    if (req.url ~ "\.(jpg|jpeg|png|gif|css|js)$") {
        unset req.http.Cookie;
    }
    if (req.http.Accept-Encoding) {
        if (req.url ~ "\.(jpg|jpeg|png|gif)$") {
            # No point in compressing these
            unset req.http.Accept-Encoding;
        } elsif (req.http.Accept-Encoding ~ "gzip") {
            set req.http.Accept-Encoding = "gzip";
        } elsif (req.http.Accept-Encoding ~ "deflate" && req.http.user-agent !~ "Internet Explorer") {
            set req.http.Accept-Encoding = "deflate";
        } else {
            # unknown algorithm
            unset req.http.Accept-Encoding;
        }
    }
    if(req.http.Cookie) {
        # ignore UI cookies
        set req.http.Cookie = regsuball(req.http.Cookie, "(^|;\s*)(ui-[a-z-]+)=[^;]*", "");
        # ignore ad cookies
        set req.http.Cookie = regsuball(req.http.Cookie, "(^|;\s*)(juicy-[a-z-]+)=[^;]*", "");
        # ignore google cookies
        set req.http.Cookie = regsuball(req.http.Cookie, "(^|;\s*)(__[a-z]+|has_js)=[^;]*", "");
        # Remove a ";" prefix, if present.
        set req.http.Cookie = regsub(req.http.Cookie, "^;\s*", "");
        # Remove empty cookies.
        if (req.http.Cookie ~ "^\s*$") {
            unset req.http.Cookie;
        }
    }

    # images and thumbs never change; in both cases these should be
    # cachable, but on the core server memory is tight so don't
    # cache full size images
    if (req.url ~ "/_images/.*") {
        return (pass);
    }
    if (req.url ~ "/_thumbs/.*") {
        return (hash);
    }
}

sub vcl_backend_response {
    if (beresp.status >= 400) {
        set beresp.uncacheable = true;
        set beresp.http.X-Cacheable = "NO: beresp.status";
        set beresp.http.X-Cacheable-status = beresp.status;
        set beresp.ttl = 0s;
        return (deliver);
    }

    if (bereq.http.Cookie ~ "shm_") {
        set beresp.uncacheable = true;
            set beresp.http.X-Cacheable = "NO: Got Shimmie Cookie";
        set beresp.ttl = 0s;
        return (deliver);
    }

    if (beresp.http.Set-Cookie) {
        set beresp.uncacheable = true;
        set beresp.http.X-Cacheable = "NO: Sets cookie";
        set beresp.ttl = 0s;
        return (deliver);
    }

    if (beresp.http.Vary == "*") {
        set beresp.uncacheable = true;
        set beresp.http.X-Cacheable = "NO: Variable content";
        set beresp.ttl = 0s;
        return (deliver);
    }

    # if the above rules deem something cacheable, and it doesn't have a TTL
    # set in the HTTP headers, it will have a default ttl of 120s; here we
    # override that
    if (beresp.ttl == 120s && bereq.http.host == "rule34.paheal.net") {
        set beresp.grace = 1h;

        # These pages are manually PURGEd when tags are updated
        # or a comment is added
        if(bereq.url ~ "^/post/view/\d+") {
            set beresp.ttl = 7d;
        }

        # front page is most popular for anons, update it often
        elseif(bereq.url ~ "^/post/list$") {
            set beresp.ttl = 3m;
        }
        elseif(bereq.url ~ "^/comment/list$") {
            set beresp.ttl = 3m;
        }
        # first few pages are slightly less popular
        elseif(bereq.url ~ "^/post/list/[1-5]$") {
            set beresp.ttl = 5m;
        }
        # historical lists change rarely
        elseif(bereq.url ~ "^/post/list/\d+") {
            set beresp.ttl = 30m;
        }
        # search results change very rarely
        elseif(bereq.url ~ "^/post/list/.*/\d+") {
            set beresp.ttl = 3h;
        }

        # everything else, default to 1h
        else {
            set beresp.ttl = 1h;
        }
    }

    if (bereq.url ~ "/_thumbs/.*") {
        set beresp.ttl = 10y;
    }
    if (bereq.url ~ "/_images/.*") {
        set beresp.ttl = 10y;
    }

    set beresp.http.X-Cache-TTL = beresp.ttl;

    if (beresp.ttl == 0s) {
        set beresp.http.X-Cacheable = "NO: yes, but TTL = 0s";
    }
    else {
        set beresp.http.X-Cacheable = "YES: all good";
    }

    return (deliver);
}

sub vcl_deliver {
    if (obj.hits > 0) {
        set resp.http.X-Cache = "HIT";
        set resp.http.X-Cache-Hits = obj.hits;
    }
    else {
        set resp.http.X-Cache = "MISS";
    }
}

sub vcl_backend_error {
    return (retry);
}
```