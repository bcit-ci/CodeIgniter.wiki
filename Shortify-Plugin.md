[[Category:Contributions::Plugins]]
Shortify is a simple CodeIgniter plugin that lets you turn a very long URL into a very small URL.

For example, you could turn this:

[code]
http://www.google.nl/search?hl=nl&q=Yorick+peterse&btnG=Zoeken&meta;=
[/code]

Into this:

[code]
http://tinyurl.com/crvzn8
[/code]

The plugin uses external API's from services such as TinyURL, Tr.im or Is.gd to achieve this. The plugin itself is only 4 KiloByte in size.

[h2]License information[/h2]

Shortify is licensed under the MIT license, this allows you to do whatever you want with the plugin, as long as you keep the copyright notice intact (you really can't miss it).

The MIT license states the following

[quote]
Copyright (c) 2009 Yorick Peterse

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

[/quote]

[h2]Supported services[/h2]

Currently shortify supports the following services:

  * TinyURL
  * Tr.im
  * U.nu
  * Is.gd

[h2]How to use[/h2]

Using Shortify is really simple, first of all you will need to download the plugin and put it in either your application's plugin directory, or CodeIgniter's plugin directory.

Once that's done, load it:

[code]
&lt;?php
//Load the Shortify plugin
$this->load->plugin('shortifyurl');
?&gt; 
[/code]

Now we can actually start using it. The plugin uses the following structure:

[code]
&lt;?php
echo shortify('long_url','service',html_hyperlink);
?&gt; 
[/code]

'long_url' is the URL that needs to be made shorter. 'Service' is the service you want to use. You can use the following names:

  * [b]TinyURL[/b] : 'tinyurl'
  * [b]Tr.im[/b] : 'tr.im'
  * [b]Is.gd[/b] : 'is.gd'
  * [b]U.nu[/b] : 'u.nu'

The last parameter is set to FALSE by default, changing this to TRUE will return the URL as an HTML hyperlink using the following format:

[code]
<a href="[short-url]" title="Shorter URL using [service-name]">[short-url]</a> 
[/code]

For example:

[code]
<a href="http://is.gd/2" title="Shorter URL using is.gd">http://is.gd/2</a>  
[/code]

A screenshot with an example on how to use the plugin can be seen here: 

http://i41.tinypic.com/8zqukw.jpg

[h2]Download[/h2]

The latest version of Shortify, which currently is version 1.0, can be downloaded at the following location: 

[url]http://www.yorickpeterse.com/downloads/codeigniter/Shortify/Shortify_v1.0.zip[/url]