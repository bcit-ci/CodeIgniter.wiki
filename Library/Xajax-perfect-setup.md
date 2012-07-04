[[Category:Library::External]] | [[Category:Library::Xajax]]
[h3]Introduction[/h3]
How to install Xajax on codeigniter in 9 steps.

After trying to install Xajax newest version in CI and found a view articles here and on other website that described the process and I did find it a little confusing, so I decide to document my step and tried it a few times before posting here. Also note that this is a combination of explanations that I found here and on other websites. So this is what I did.

[h3]Installation[/h3]
[b]1.[/b]Download the latest version on [url=http://www.xajaxproject.org/]Xajax[/url].
[b]2.[/b]After unzipping the downloaded folder, move all files and sub folders under folder [b]xajax_core/[/b] to [b]/application/libraries[/b]
[b]3.[/b]Rename the file [b]xajax.inc.php[/b] to [b]xajax.php[/b] to look more like a codeigniter file.
[b]4.[/b]Create the folder [b]/application/init[/b] and place a newly created that you should call: init_ajax.php
[code]//example of init_ajax file
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');
if ( ! class_exists('xajax'))
{
    require_once(APPPATH.'libraries/xajax'.EXT);
}

$obj =& get_instance();
$obj->xajax = new xajax();
$obj->ci_is_loaded[] = 'xajax';

?&gt;[/code]
[b]5.[/b] Copy the folder [b]xajax_js/[/b] and all its contents to the main root folder of your web application ([em]example httpdocs/[/em]), and do not change the folder name.
[b]6.[/b] OPTIONAL - If you are using mod_rewrite which was my case, add the xajax_js in your .htaccess rule to look something like this:
[code]RewriteEngine on
RewriteBase /
RewriteCond $1 !^(index\.php|img|css|public|tmp|download|javascript|rte|document|xajax_js|robots\.txt)
RewriteRule ^(.*)$ /index.php/$1 [L] [/code]

[b]7.[/b] If you need to test it, create a controller testxajax and write this code inside[code]&lt;?php
class Testxajax extends Controller
{
 
    function Testxajax()
    {
      parent::controller();
            $this->load->library('xajax');
          $this->xajax->registerFunction(array('test_function',&$this,'test_function'));
          $this->xajax->processRequest();
    }
   
    function test_function($number)
    {
              $objResponse = new xajaxResponse();
          $objResponse->Assign("SomeElementId","innerHTML", "Xajax is working. Lets add: ".($number+3));
                  return $objResponse;
    }
    function index()
    {
        $template['xajax_js'] = $this->xajax->getJavascript(base_url());
 
        $template['content'] = '<div id="SomeElementId"></div>&lt;input type="button" value="test" onclick="xajax_test_function(2);"&gt;';
 
        $this->load->view('template/index', $template);
   
    }
   
 
}
?&gt;[/code]
[b]8.[/b] Then create a index file in the view folder and place this inside, in my case I place it under the template folder in my view folder.
[code]&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Xajax 0.5 test&lt;/title&gt;
    &lt;?=$xajax_js?&gt;
&lt;/head&gt;

&lt;body&gt;
  <h1>&lt;?=$content?&gt;</h1>
&lt;/body&gt;
&lt;/html&gt;[/code]     
[b]9.[/b] And you are done you should be able to view a working example of xajax.

[h3]Notes[/h3]
The other folders under the zip folder that you downloaded from the xajax website are optional. If you do decide to use them copy and place them under you root folder and do not forget to add them in your .htaccess rule if you use mod_rewrite.

If anyone has a better method please update this posting, try to keep in simple so replication under different environments can be done without a lot of hassle.