Removing index.php in codeigniter xampp for Windows

### STEP 1: Create .htaccess using command prompt
To create .htaccess file in windows:

1. Open Command Prompt.
2. In the command line, navigate the directory where you placed your root folder or CodeIgniter directory.

    Example in Command Prompt console:
    C:\xampp\htdocs\site_folder

3. Type copy con .htaccess to create a .htaccess file in the folder

    Example in Command Prompt console:
    C:\xampp\htdocs\site_folder copy con .htaccess

4. Press [ENTER]. A blank line after the command line appears

    Example in Command Prompt console:
    C:\xampp\htdocs\site_folder copy con .htaccess

5. Type the following  code:
    ```
    RewriteEngine On
    # Put your installation directory here:
    # If your URL is www.example.com/, use /
    # If your URL is www.example.com/site_folder/, use /site_folder/
    RewriteBase /

    # Do not enable rewriting for files or directories that exist
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f

    # For requests that aren't actually files or directories,
    # Rewrite to index.php/URL_PATH
    RewriteRule ^(.*)$ index.php/$1 [PT,L]
    ```

6. After typing the code above press:
    ```[CTRL] + [Z]``` ^Z will append the command

7. Press [ENTER]. The .htaccess file is now saved in your site_folder not as a text file but as a .htaccess file.

## STEP 2: Configure mod_rewrite in httpd.conf 

1. Locate your httpd.conf

    Example:
    ```C:\xampp\apache\conf\httpd.conf```

2. Search for the line

    ```#LoadModule rewrite_module modules/mod_rewrite.so```

3. Uncomment the line, into:

    ```LoadModule rewrite_module modules/mod_rewrite.so```

4. Save Changes.

    STEP 3: Configure config in you site_folder (CodeIgniter) folder

1. Locate your config.php

    Example:
    ```C:\xampp\htdocs\site_folder\system\application\config```

2. Change 

    ```$config['index_page'] = 'index.php';```

    to

    ```$config['index_page'] = '';```