this page contains few configurations which might help in developing and providing security to the applications:

<b>Security - disable directory listing</b>
I heard that one of the "must do's" on setting a secure apache webserver environment is to disable directory browsing. I want to do this. Do I carefully remove "Indexes" in my htpd.conf file and or change "Indexes" to "-Indexes":

<Directory "/www/vhosts/localhost">
    Options Indexes FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>

to:

<Directory "/www/vhosts/localhost">
    Options FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>

or:

<Directory "/www/vhosts/localhost">
    Options -Indexes FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>

Then restart the server?