Create a new file named .htaccess and put it in your web directory

<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ /index.php/$1 [L]
</IfModule>

Notes for Windows User:
To create this file you must go to command prompt and type:
copy con .htaccess [Enter]
[Press CTRL + Z]
The blank file .htaccess will be created. Now you can edit it using Notepad or something and copy the script above.

EDIT:
How about explaining what this does, for the benefit of us lesser mortals?