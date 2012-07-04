[size=large][color=red]This has been rolled into CodeIgniter Reactor 2.0.1 so is no longer necessary. 
For more info visit [url=http://codeigniter.com/user_guide/general/cli.html] http://codeigniter.com/user_guide/general/cli.html
[/url]
[/color][/size]

I have been working on a few random things in spare time at work, one of them is getting CI to work on the command line. Getting it to accept parameters was much easier than I expected, all it requires is a simple extension to the URI class.

[h3]Installation[/h3]

Copy the file to application/libraries/

[h3]Set-up[/h3]

In your config, set one of the following values for uri_protocol.

[code]$config['uri_protocol']    = "AUTO"; // Works for web and command line
$config['uri_protocol']    = "CLI"; // Command line only[/code]

Or to have it working on web with a specific uri type and command line at the same time,  change path info to any of the normal CI uri types.

[code]$config['uri_protocol']    = isset($_SERVER['REQUEST_URI']) ? 'PATH_INFO' : 'CLI';[/code]


cd into your CI set-up and run index.php like below.

[quote]php index.php controller method param1 etc[/quote]

For easier interaction with command line input/output/prompts etc try this [url=http://github.com/philsturgeon/codeigniter-cli]CLI library[/url]