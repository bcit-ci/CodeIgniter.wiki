[[Category:Single CI for Multiple sites]]

Okey you want one CI system and multiple sites with it or multiple subdomains and thats also with different/same applications .. heres how to do that...
take this naming convention:
[code]
[root]=http://www.yoursite.com or http://localhost or http://localhost/trysite
[/code]

make some folders as follows
[code]
1- [root] / CommonCI : here you copy all system folder's content here. can remove application folder from here
[/code]

[code]
2- [root] / Application_1 : This is your one application you want for any domain or for root. this directory contains the data of your application folder ie controllers, models, views etc. 
[/code]

[code]
3- [root] / Application_2 : This is your one application you want for any domain or for root. this directory contains the data of your application folder ie controllers, models, views etc. 
[/code]

[code]
4- [root] / index.php : this is the file which is available in system folder. place it here.
[/code]

[code]
5- [root] / subdomain_folder(s) : this is what you want as multiple subdomains sharing one CI.
[/code]

[code]
6- [root] / subdomain_folder / index.php : the same index.php from system folder to be here.
[/code]

Changes in index.php file

for [root]/index.php
[code]
    1- change value of $systemfolder="CommonCI"
    2- change value of $application="./Application_1"
[/code]

for [root]/subdomain_folder/index.php
[code]
    1- change value of $systemfolder="../CommonCI"
    2- change value of $application="../Application_2"
               or
[code]
       $application ="./" if you want every subdomains to have their application not common or if your subdomains contains the data of the application folder in itself.
[/code]
[/code]
by this relative path (from the index.php) you can use any application being common in all or in certain while different for any other.

bythis method you even can have site address as
[code]
http://www.yoursite.com/yourclientsubdomains/index.php/controller/function
[/code]

Enjoy

Gowrav vishwakarma
www.digitalvish.com