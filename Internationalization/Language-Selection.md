There is a new version of the Language Selection that exhibits a slightly different behavior. Please see [[Language Selection 2]] for details.

[b]Overview[/b]
This package allows you to select the national language of your web site. The initial language is determined from the browser's language list as available to PHP as the $_SERVER['HTTP_ACCEPT_LANGUAGE'] value. This list should reflect the language preferences of the user.

The entries of the browser's list usually are predefined by the language variant of the browser, but the user can modify this list if he or she likes to read web content in various languages.

In general your web site will not support all languages of the world. So you configure the supported languages and the directories that contain the necessary CodeIgniter language files. The language detection tries to find a supported language that is in the browswer's list. If that fails, a configured default language is used.

Additionally you can insert a view element for language selection at some position of your web page that allows to override the initial setting. To persist this overridden language selection a cookie is used. For this selection a flashdata supporting CodeIgniter Session library is necessary, e.g. [[DB Session]], [[OB Session]], etc.

The language selection results in a change of the standard Code Igniter language configuration ($config['language']), so no further modifications of your web application is necessary.

[b]Requirements[/b]
  * CodeIgniter 1.5.2, 1.5.3
  * [[DB Session]], [[OB Session]], etc.
  * PHP of course - I have tested it on PHP [url=http://roland.blochberger.us/]4.4.4[/url], 5.1.6, and [url=http://php5ci.blochberger.us/]5.2.1[/url].

[b]See It Run[/b]
You can find a demo site [url=http://lang_select.blochberger.us/]here[/url].

[b]Download[/b]
All files necessary for the Language Selection are here:
- [[File:lang_select_20090114.zip]] Release 2, 2009-01-14, 
    fixed cookie_prefix bug.
- [url=http://roland.blochberger.us/dl/lang_select_20070401.zip]lang_select_20070401.zip[/url] Release 1, 2007-04-01,
    original release.

[b]Installation and Configuration[/b]
  1. Unzip the downloaded archive into your Code Igniter installation. The archive contains subdirectories that show where the files have to go.

  2. Modify your 'application/config/autoload.php' file:
[code]...
$autoload['libraries'] = array('session','lang_detect');
...
$autoload['config'] = array('lang_detect');[/code]

  3. Modify your [b]'application/config/lang_detect.php'[/b] file:
Assign the standard ISO language code and optionally the ISO country code (that the browser sends) to the name of the respective language directory in the array [b]$config['lang_avail'][/b].
And set one of the language-country codes as default value to [b]$config['lang_default'][/b].

  4. Provide language flag images for each of the supported languages in your site's [b]'img/lang'[/b] directory. The images need to have the names [b]<language>.gif[/b] for the unselected and [b]<language>_sel.gif[/b] for the selected language, e.g. en-uk.gif and en-uk_sel.gif.

  5. Modify all [b]'application/language/<language>/lang_lang.php[/b] files of the supported languages so that the tool tips of the flag image buttons show up correctly.

  6. Insert the language selection view element into your view file:
[code]...
&lt;?=$this->load->view('elements/language');?&gt;
...[/code]

  7. Ensure that your web page is rendered in [b]UTF-8[/b] character encoding:
[code]&lt;?php
// get selected language
$_lang = $this->config->item('lang_selected');
// send raw HTTP headers to set the content type for MS IE
$this->output->set_header('Content-Type: text/html; charset=UTF-8');
?&gt;
...
&lt;head&gt;
  &lt;meta http-equiv='Content-Type' content='text/html; charset=UTF-8'/&gt;
  &lt;meta http-equiv='content-language' content='&lt;?=$_lang;?&gt;'/&gt;
...[/code]

  8. And last but not least - write the texts in your language files in [b]UTF-8[/b] character encoding.


[b]Inspired by[/b]
  * CakePHP Locale Package, by Andy Dawson
  * Code Igniter Mini-App, Language Detect Library by George Dunlop


[b]Further Documentation[/b]
Please find more documentation [url=http://roland.blochberger.us/index.php/pages/packdesc/lang_select]on my web site[/url].


[[Category:Internationalization]]