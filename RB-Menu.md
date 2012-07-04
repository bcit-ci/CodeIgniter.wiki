[b]Overview[/b]

The RB-Menu handles one or more menu bars on your web pages. It supports [i]horizontally[/i] or [i]vertically[/i] oriented menus optionally showing [i]one level of sub menu items[/i]. RB-Menu selects one menu item according to the current request URI. The selected menu item can be highlighted.

The RB-Menu package allows you to setup the menu items and sub items independently from the visual appearance attributes. The loaded instance of the Rb_menu library class stores all these setup data and uses them as soon as menu rendering is requested - usually within a view class.

During rendering RB-Menu checks for each menu item whether it is allowed to be rendered by calling a method of an acl (access control list) library class if such a class is available. Thus the acl library class can control at runtime the visibility of menu items - for example according to a logged-in status of the user.

[url=http://roland.blochberger.us/index.php/pages/packdesc/rb_menu]Further information[/url]


[b]Requirements[/b]
  * CodeIgniter  - I have tested it on 1.7.0 and now 2.1.0 but other versions should work fine too.
  * PHP of course - I have tested it on PHP 4.4.9, 5.2.1, and now 5.3.8 (XAMPP).

[b]See It Run[/b]
[url=http://rb_menu.blochberger.us/]Here you can find a demo site (not yet updated)[/url].

[b]Download[/b]
All files necessary for the RB Menu are here:

- [[File:rb_menu_20120417.zip]] Release 2, 2012-04-17,
     adapted to CodeIgniter 2.1.0 and PHP 5.3.
- [[File:rb_menu_20090121.zip]] Release 1, 2009-01-21,
     original release.

- [[File:rb_menu_demo_20120417.zip]] Demo application for Release 2, 2012-04-17.


[b]Installation and Configuration[/b]

  * Unzip the downloaded archive into your CodeIgniter installation. The archive contains sub directories that show where the files have to go.

  * The archive contains example files that show how to implement: 

    - an [b]access control library[/b] class (libraries/acl.php) that - in this example - distinguishes menu items for users or administrators. Please adapt this for your application.

    - a [b]helper[/b] (helpers/menu_helper.php) that configures the menu items for your web site. Please adapt this for your application.

    - a [b]controller[/b] (controllers/welcome.php) with RB-Menu support - its constructor loads the [i]url_helper[/i], the [i]menu_helper[/i], the [i]acl library[/i], and defines the [i]menu items[/i]. This file shows how to integrate RB Menu.

    - a page header [b]view[/b] (views/pageheader.php) that renders the menu.  This file shows how to integrate RB Menu.

  * For a detailed description of the methods of the [i]Rb_menu[/i] library class please refer to the inline documentation inside the file [b]libraries/Rb_menu.php[/b].

  * The archive also contains an example [i]RB-Menu configuration file[/i] (config/Rb_menu.php) that shows which values you can modify to adapt RB-Menu to your web application's visual appearance.

  * If you plan to use sub menu items, you need to load a [b]CodeIgniter Session[/b] class since the name of the open parent menu item is stored in the session's user data. Please note, that the standard CodeIgniter Session needs a non-empty 'encryption_key' value (in config/config.php).

  * Parent menu items are marked with a [i]small arrow icon[/i]. The associated image files are located in the [i]img[/i] directory of the archive. Feel free to choose other icons appropriate to your web design. The names of both icons for the selected and the unselected parent menu item can be configured in [i]config/Rb_menu.php[/i].