[[Category:Help::ApacheConfig]]

This article explains how to take away "index.php" from your CI application URLs. However, it does NOT remove the need for Index.php, which is the CI front controller i.e. even though Index.php will not appear in the URL, it still needs to be present at the top level of your site (above the /system/ directory).  To quote the User Guide,

[quote]You can easily remove this file by using a .htaccess file with some simple rules.[/quote]

You need to perform the following steps to get this working:

[b]1. Create a .htaccess file to configure the rewrite engine[/b]

[b]2. Set $config['index_page'] to an empty string[/b]

[b]3. Make sure your apache uses the mod_rewrite module[/b]

[b]4. Make sure apache is configured to accept needed .htaccess directives[/b]

[b]5. Restart apache and test[/b]


[h3]1. Create your .htaccess file[/h3]

Create a new file named .htaccess and put it in your web directory

[code]
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /

    #Removes access to the system folder by users.
    #Additionally this will allow you to create a System.php controller,
    #previously this would not have been possible.
    #'system' can be replaced if you have renamed your system folder.
    RewriteCond %{REQUEST_URI} ^system.*
    RewriteRule ^(.*)$ /index.php?/$1 [L]
    
    #When your application folder isn't in the system folder
    #This snippet prevents user access to the application folder
    #Submitted by: Fabdrol
    #Rename 'application' to your applications folder name.
    RewriteCond %{REQUEST_URI} ^application.*
    RewriteRule ^(.*)$ /index.php?/$1 [L]

    #Checks to see if the user is attempting to access a valid file,
    #such as an image or css document, if this isn't true it sends the
    #request to index.php
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php?/$1 [L]
</IfModule>

<IfModule !mod_rewrite.c>
    # If we don't have mod_rewrite installed, all 404's
    # can be sent to index.php, and everything works as normal.
    # Submitted by: ElliotHaughin

    ErrorDocument 404 /index.php
</IfModule>
[/code]

The above configuration behaves as follows:

1. If your installation is not in the server root you will need to amend the RewriteBase line from "RewriteBase /" to "RewriteBase /folder/"

2. Checks to see if someone has entered a URL starting with "system", all requests like this get routed to index.php, this is a security feature that removes the possibility of anyone directly accessing your system folder. You can use the same syntax to hide other folders inside your root if you want.

3. If the URL doesn't start with "system", the web server will check to see if there is a corresponding physical resource matching the URL, such as an image, script file, or directory.

4. If such a resource exists, that resource is returned by the webserver with no rewriting performed. If no such resource exists the url is rewritten to index.php (passed to codeigniter)

Notes for Windows users:
To create this file you must open Command Prompt and type:
copy con .htaccess [Enter]
[Press CTRL + Z]
A blank .htaccess file will be created. Now you can edit it using Notepad or your favorite text editor and copy the script above.

Note: Most Windows editors will assume that you are attempting to save an .htaccess file as a file with an extension and no filename. The Crimson Editor can be used to create and save .htaccess files and other files that have no filename. 

Note: If your site is placed in subfolder specify the path in the "RewriteBase /subfolder/" line.

Note: When using the above example on some systems it may be necessary to specify the uri_protocol configuration value to achieve reliable results. (Otherwise values with periods that are passed via URI will be converted to underscores in CodeIgniter 1.7.1 eg: some.value becomes some_value)
[code]$config['uri_protocol'] = 'QUERY_STRING';[/code]

[h3]2. Set $config['index_page']  to an empty string[/h3]
Open your [code]system/application/config/config.php[/code] and find the line that assigns $config['index_page'] a value, usually:
[code]$config['index_page'] = "index.php";[/code]

and change it to:

[code]$config['index_page'] = '';[/code]

Save the file.

[h3]3. Make sure your apache has mod_rewrite activated[/h3]
This means that the apache must be configured to load the mod_rewrite module (or it might have it compiled-in). For module inclusion, usually you have to look for a line like this in httpd.conf or a file loaded by it (hint: use some quick file search utility to grep files with lines containing 'rewrite' string):

[code]LoadModule rewrite_module /usr/lib/apache2/modules/mod_rewrite.so[/code]

If you're running Apache2 type
[code]a2enmod[/code] in the console and when prompted [code]rewrite[/code] to enable mod_rewrite.

On a Windows machine this line might look this way:

[code]LoadModule rewrite_module modules/mod_rewrite.so[/code]

If it is commented out (# in front), make sure to uncomment it and save the file. Checking if the corresponding module exists may be a good idea as well (but it usually does).

[h3]4. Make sure apache accepts needed .htaccess directives[/h3]
This means that apache is explicitly configured to allow .htaccess files to override those directives that you use in your .htaccess file from step 1. above.

It seems to be sufficient if you add these two lines to your <Directory> section where you configure the document root for your CI application:

[code]
<Directory "/some/absolute/path/htdocs">
...
Options FollowSymLinks
AllowOverride FileInfo
...  
</Directory>
[/code]

There might be other Options listed, just make sure you have [b]FollowSymLinks[/b] as well.

Should you get a 500 Internal Server Error, try the following syntax:
[code]
<Directory "/some/absolute/path/htdocs">
Options Indexes Includes FollowSymLinks MultiViews
AllowOverride AuthConfig FileInfo
Order allow,deny
Allow from all
</Directory>
[/code]

[h3]5. Restart apache and test your application[/h3]

[b]Works? Congratulations![/b]

Doesn't work? Ehrrr... well, do not give up; equip yourself with patience, double check all steps above and if it still does not work, post on the forum giving all details of your setup.

[h3]How does URL rewriting work?[/h3]
[code]
<IfModule mod_rewrite.c>
...
</IfModule>
[/code]
Do what is inside only if Apache has the mod_rewrite feature (by in place compilation, or loaded module).
[code]
RewriteEngine On
[/code]
Activate the URL rewriting engine, if not already done (in main Apache configuration file.
[code]
RewriteBase /
[/code]
Define the part of the URL that won't change nor be used for rewriting. In fact, this part will be removed before processing, and prepended after processing. This's a good way to use subfolder-independent rewrite rules. For example, if your CodeIgniter index.php is placed in a virtual host directory, like /tests/, set RewriteBase to /tests/.
[code]
RewriteCond %{REQUEST_FILENAME} !-f
[/code]
Condition to meet for RewriteRule activation. Here, we test if the requested filename does not exist.
[code]
RewriteCond %{REQUEST_FILENAME} !-d
[/code]
Same as above, but we test for directory existence.
[code]
RewriteRule ^(.*)$ index.php/$1 [L]
[/code]
If RewriteCond conditions are met, this rule will be applied. It inserts index.php before the requested URI. The $1 represents the part of string enclosed by parentheses in left expression. The [L] means that this rule is the last one if rule is applied (thus stopping rewriting).

[h2]Configuring mod_rewrite in the httpd.conf file[/h2]

The Apache mod_rewrite docs say [quote]While URL manipulations in per-server context are really fast and efficient, per-directory rewrites are slow and inefficient...[/quote]. If you have access to your httpd.conf file, you'll have better performance if you configure the rewrite rules in there.

You can add something like this to your httpd.conf:

[code]<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{REQUEST_URI} !^(/index\.php|/img|/js|/css|/robots\.txt|/favicon\.ico)
RewriteRule ^(.*)$ /index.php/$1 [L]
</IfModule>[/code]

[h2]Configuring mod_rewrite and virtual hosting with Apache 2.2[/h2]

[code]<VirtualHost *>
        ServerName www.mydomain.com
        DocumentRoot /path/to/ci/directory
        <Directory /path/to/ci/directory>
                RewriteEngine On
                RewriteBase /
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteCond %{REQUEST_FILENAME} !-d
                RewriteRule ^(.*)$ index.php/$1 [L]
        </Directory>
</VirtualHost>[/code]

[h2]Apache 2.2 Shared Host .htaccess to protect application and system folders[/h2]

First, you will need to remove all .htaccess files from the system and application directories ( back them up just in case your hosting solution doesn't accept this method )

Second, place an .htaccess file with the following code in it.

[code]
<IfModule mod_rewrite.c>
 
 # Enable URI Rewriting
 RewriteEngine On
 RewriteBase /

 # Protect special folders from access
 RewriteCond %{REQUEST_URI} ^/(application|system)/(.*)$
 RewriteRule ^(.*)$ index.php/$1 [L]

 # If object does not exist, process through index.php
 RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php/$1 [L] 

</IfModule>
[/code]

If all is well, requests to the server should treat the application and system directories as if they don't exist and process all requests through index.php.
Use this method only if you can not edit your virtual host settings directly.