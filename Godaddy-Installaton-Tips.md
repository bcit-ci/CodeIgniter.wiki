Thank you to everyone who's posted on Godaddy installation issues.

Having just struggled with this issue myself, this seems to be the shortest path to proper performance on Godaddy.  This is entirely based on other people's posts but, I didn't really see this all in one place so I thought I do just that.

In config.php:
[code]$config['index_page'] = "index.php?";
$config['uri_protocol'] = "QUERY_STRING";[/code]

[em]I've successfully implemented this on GoDaddy without using "index.php?" as the index page.  This is helpful when using anchor() in the URL helper to create links. Even with htaccess removing the index.php, anchor() will still put in what you have set as an index page.[/em]

You should now be able to access everything as such:
[code]http://yourdomain.com/index.php?controller/action/etc[/code]

Once you get to a point where you want to hide the 'index.php?' paste this into your .htaccess file:

[code]RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /index.php?$1 [L][/code]

You should now be able to access everything as such:
[code]http://yourdomain.com/controller/action/etc[/code]

The .htaccess file must be in Unix LF only style. If you use Notepad or Wordpad and upload an .htaccess file in CR/LF style it won't work.

Hope this is helpful.

NOTE: many people have issues getting various 'GoDaddy fixes' to work. This is most likely due to the fact that GoDaddy only processes new htaccess files once every hour. Existing htaccess files are processed immediately:
[code]Changes made to an existing .htaccess file will be seen immediately. When a new .htaccess file is created or an existing .htaccess file is deleted, however, these changes will not be seen until the htaccess cache is cleared. This occurs every hour.[/code]