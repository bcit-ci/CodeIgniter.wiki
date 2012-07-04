[[Categories:Help::ApacheConfig]]

Create a new file named .htaccess and put it in your web directory

<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php/$1 [L]
</IfModule>

Notes for Windows User:
To create this file you must go to command prompt and type:
copy con .htaccess [Enter]
[Press CTRL + Z]
The blank file .htaccess will be created. Now you can edit it using Notepad or something and copy the script above.

[h3]How does it work ?[/h3]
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
Define the part of the URL that won't change nor be used for rewriting. In fact, this part will be removed before processing, and prepended after processing. This's a good way to use subfolder-independant rewrite rules. For example, if your CodeIgniter index.php is placed in /tests/, set RewriteBase to /tests/.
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