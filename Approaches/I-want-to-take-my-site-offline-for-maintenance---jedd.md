[[Category:Approaches::I want to take my site offline for maintenance]]


[h2]Overview:[/h2]

This approach relies on a) comfort with the command and b) CLI access to your web server.


[h2]Approach[/h2]

ssh into your web host.

(If you don't have SSH, get a new web host.  If this is beyond your competence, then it's feasible to modify your local copy of the relevant file, and upload it, and then repeat that to undo the change - but it's a bit more faffing around.)

Rename the [b]index.php[/b] file in the application's root directory - to, say, [b]index.foo[/b].

This alone will take you off the air.  For added points, you can pop in a temporary file - either index.php or index.html (both should work equally well), with contents like this (adjust to taste)

[code]
&lt;html&gt;
&lt;head&gt;
&lt;title&gt;
Site off air temporarily
&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
The site is off the air temporarily - please try again in an hour.
&lt;/body&gt;
&lt;/html&gt;
[/code]