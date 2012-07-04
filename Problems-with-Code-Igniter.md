List problems with solutions for Code Igniter here.

[size=4]Headers already sent[/size]
Problems occurs when you try sent headers after there has been output somewhere. Check all files for spaces before &lt;? and after ?&gt;, make sure to remove them all. Other problem could be that your editor is saving in unicode or whatever where it shouldn't, consult the manual of the editor to fix this.

[size=4].htaccess doesn't work[/size]
Check [url=http://codeigniter.com/wiki/Dreamhost_.htaccess/][/url], or [url=http://codeigniter.com/wiki/mod_rewrite/]here[/url]

[size=4]Safe mode problem with email[/size]
Check this [url=http://codeigniter.com/forums/viewthread/47511/]thread[/url].