[h4]
So I was checking out some of the assets extensions people have made and though they were useful and served their purpose, I had some additions I wanted to make and so I went off to make my own asset system.  Here is the scoop:
[/h4]

[h4]
So I wanted to be able to use the CodeIgnitor system in my javascript and css files and I wanted a simple way to incorporate this as well as load images, js, css, swf, flv, etc...  So my system is as follows.
[/h4]

[h3]
The files used are:
[/h3]

[code]
-> [b]application[/b]
--&gt; controllers
---&gt; asset_controller.php
--&gt; config
---&gt; assets.php
--&gt; libraries
---&gt; Assets.php
[/code]

[h4]
and a simple adjustment to our application>config>routes.php file:
[/h4]

[code]$route["asset/:any"] = "loader/load_files";[/code]