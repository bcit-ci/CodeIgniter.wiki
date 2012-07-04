[b]Current version:[/b] [[File:Matchbox-0.98.zip | 0.98]]
[b]Forum Thread:[/b] [url]http://codeigniter.com/forums/viewthread/65749/[/url]
[b]Last update:[/b] 2009-09-02

Matchbox is a set of extended libraries that lets you organize your application in small components (modules). These modules have several advantages, the main one being portability. Modules are stored in their own folders and so they can be reused in other applications or shared between users by copying just that one folder.

[h3]Installation[/h3]
If you can run CodeIgniter, you've already met the server requirements, thus all you have to do is download and unzip the latest version of Matchbox right into your application directory.
[[File:Matchbox-0.98.zip | Download Matchbox 0.98]]

To test your installation, open up your browser and test the uri [b]http://yoursite.com/pathto/index.php/matchbox/[/b].

If you see the Matchbox dashboard, you've successfully installed Matchbox!

If it's not working see [b]Troubleshooting[/b] further down this page, or if that doesn't answer your questions, ask them in the [url=argh]forum thread[/url].

[h3]Usage[/h3]
[code]$this->load->module_helper('module', 'helper');[/code]

[[Category:Contributions::Libraries::Miscallenous]]