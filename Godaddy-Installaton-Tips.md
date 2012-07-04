Thank you to everyone who’s posted godaddy installation issues.

Having just struggled with this issue myself, this seems to be the shortest path to proper performance on godaddy.  This is entirely based on other people’s posts but, I didn’t really see this all in one place so I thought I do just that.

In config.php:
$config['index_page'] = "index.php?";
$config['uri_protocol']    = "QUERY_STRING";

You should now be able to access everything as such:
http://yourdomain.com/index.php?controller/action/etc

Once you get to a point where you want to hide the ‘index.php?’ paste this into your .htaccess file:

RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /index.php?$1 [L]

You should now be able to access everything as such:
http://yourdomain.com/controller/action/etc

Hope this is helpful.