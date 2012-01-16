This is the VCL that rule34.paheal.net is using, which copes with 1500 hits/second pretty easily

```vcl
backend default {
    .host = "127.0.0.1";
    .port = "81";
}

sub vcl_recv {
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

        # ignore the UI settings cookies
        if(req.http.Cookie) {
                set req.http.Cookie = regsuball(req.http.Cookie, "(^|;\s*)([a-zA-Z_]+-hidden)=[^;]*", "");
        }

        if (req.http.Accept-Encoding) {
                if (req.url ~ "\.(jpg|jpeg|png|gif)$") {
                        # No point in compressing these
                        remove req.http.Accept-Encoding;
                } elsif (req.http.Accept-Encoding ~ "gzip") {
                        set req.http.Accept-Encoding = "gzip";
                } elsif (req.http.Accept-Encoding ~ "deflate" && req.http.user-agent !~ "Internet Explorer") {
                        set req.http.Accept-Encoding = "deflate";
                } else {
                        # unkown algorithm
                        remove req.http.Accept-Encoding;
                }
        }

        # images and thumbs never change; in both cases these should be
        # cachable, but on the core server memory is tight so don't
        # cache full size images
        if (req.url ~ "/_images/.*") {
                return (pass);
        }
        if (req.url ~ "/_thumbs/.*") {
                return (lookup);
        }
}

sub vcl_fetch {
        /*
         * if the above rules deem something cacheable, and it doesn't have a TTL
         * set in the HTTP headers, it will have a default ttl of 120s; here we
         * override that
         */
        if (beresp.ttl == 120s && req.http.host == "rule34.paheal.net") {
                # for users who don't take part in tagging or discussion,
                # view pages are essentially static
                if(req.url ~ "^/post/view/\d+") {
                        set beresp.ttl = 3h;
                }

                # front page is most popular for anons, update it often
                elseif(req.url ~ "^/post/list$") {
                        set beresp.ttl = 1m;
                }
                # first few pages are slightly less popular
                elseif(req.url ~ "^/post/list/[1-5]$") {
                        set beresp.ttl = 5m;
                }
                # historical lists change rarely
                elseif(req.url ~ "^/post/list/\d+") {
                        set beresp.ttl = 30m;
                }
                # search results change very rarely
                elseif(req.url ~ "^/post/list/.*/\d+") {
                        set beresp.ttl = 3h;
                }

                # everything else, default to 1h
                else {
                        set beresp.ttl = 1h;
                }
        }

        if (
                beresp.ttl <= 0s ||
                beresp.http.Set-Cookie ||
                beresp.http.Vary == "*"
        ) {
                /*
                 * Mark as "Hit-For-Pass" for the next 2 minutes
                 */
                set beresp.ttl = 120 s;
                return (hit_for_pass);
        }

        set beresp.http.X-Cache-TTL = beresp.ttl;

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
```