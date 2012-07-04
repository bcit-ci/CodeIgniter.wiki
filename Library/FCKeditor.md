The following explains how to incorporate FCKeditor using Code Igniter's 1.4x Libraries.

Place your FCKeditor files in your CI base directory (in this example I've put the files under a folder called plugins). 

Copy FCKeditor's PHP connector class &#40;/FCKeditor/fckeditor.php&#41; to your application's libraries folder (/system/application/libraries), edit 'fckeditor.php' and add the following line to the top:

[code]
if (!defined('BASEPATH')) exit('No direct script access allowed');
[/code]

Now create an initialization file that corresponds to your FCKeditor PHP connector class. Your intialization file must be named identically to your class. In your 'application/init' folder create a file called 'init_fckeditor.php' and add the following code:

[code]
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

if ( ! class_exists('FCKeditor'))
{
     require_once(APPPATH.'libraries/fckeditor'.EXT);
}

$obj =& get_instance();
$obj->fckeditor = new FCKeditor('FCKEDITOR1');
$obj->ci_is_loaded[] = 'fckeditor';

?&gt;
[/code]

The FCKeditor connector class should now be available in CI. Now simply load the library from your controller using:

[code]
$this->load->library('fckeditor');
[/code]

And in your view file load the FCKeditor using the following:

[code]
&lt;?php        
    $this->fckeditor->BasePath = base_url() . '/plugins/fckeditor/';
    $this->fckeditor->Value        = 'This is some <strong>sample text</strong>. You are using <a href="http://www.fckeditor.net/">FCKeditor</a>.' ;
    $this->fckeditor->Create() ;
?&gt;

[/code]


That's it! Hope this helps.

-Ralph
The Seventh Letter