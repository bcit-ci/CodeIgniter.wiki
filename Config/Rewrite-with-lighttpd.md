[[Category:Lighttpd]]

This is a draft. But should work. I'll test it later.

[code]
url.rewrite-once = (
 "/(.*)\.(.*)" => "$0",
 "/(css|files|img|js|stats)/" => "$0",
 "^/([^.]+)$" => "/index.php/$1"
)
[/code]