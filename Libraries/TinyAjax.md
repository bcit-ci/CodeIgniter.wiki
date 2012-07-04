[[Category:Libraries]]
[[Category:Libraries::AJAX]]

 [url=http://www.metz.se/tinyajax]TinyAjax[/url] is a small php5 library that allows you to easily add AJAX-functionality to existing [url=http://webspacehosting.com]pages[/url] and create new AJAX-enabled pages with just a few lines of code.

* Put the include/TinyAjax.php and TinyAjaxBehavior.php into system/application/libraries/
* Put the include/TinyAjax.js into the "top-level directory"/js directory
* Put the following code into system/application/init/init_tinyajax.php
[code]&lt;?php if(!defined('BASEPATH')) exit('No direct script access aellowed');

if (!class_exists('TinyAjax'))
{
    define('TINYAJAX_PATH', BASEPATH.'application/libraries/');
    require_once(TINYAJAX_PATH.'TinyAjax'.EXT);
}

$obj =& get_instance();
$obj->tinyajax = new TinyAjax();
$obj->tinyajax->setScriptPath('../../js');
$obj->tinyajax->setRequestType('post');

?&gt;[/code]

[h3]Example of use[/h3]
A simple multiplication example. Here is the Controller.
[code]&lt;?php
class Ajax extends Controller {
    
    function Ajax()
    {
        parent::Controller();
        $this->load->library('tinyajax');
    }    

    function ajax_multiply($x, $y)
    {
        return $x*$y;
    }        
           
    function multiply()
    {    
        $this->tinyajax->showLoading();
        $this->tinyajax->exportFunction("ajax_multiply", array("first_id", "second_id"), "#third_id", $this);
        
        $this->tinyajax->process();
        $this->load->view('ajax_multiply');
    }    
}
?&gt;[/code]

And here is the ajax_multiply.php views file:
[code]&lt;html&gt;
&lt;head&gt;
&lt;? $this->tinyajax->drawJavaScript(false,true); ?&gt;
&lt;/head&gt;
&lt;body&gt;
    Multiply:<br>
    &lt;input type="text" id="first_id" value="2"&gt; *
    &lt;input type="text" id="second_id" value="3"&gt; =
    &lt;input type="text" id="third_id" value=""&gt; 
    &lt;input type="button" value=" * " onclick="ajax_multiply()"&gt;
&lt;/body&gt;
&lt;/html&gt;[/code]

[h3]Example with Behavior[/h3]
Add this code to the controller:
[code]    
    function ajax_multiplyb($x, $y) 
    {
      $res = $x * $y;
      $res_text = "Multiplying $x and $y results in $res";
    
      $tab = new TinyAjaxBehavior();
      $tab->add(TabSetValue::getBehavior("third_id", $res));
      $tab->add(TabInnerHtml::getBehavior("result_div", $res_text));
      return $tab->getString(); 
   }

    function multiplyb()
    {    
        $this->tinyajax->showLoading();
        $this->tinyajax->exportFunction("ajax_multiplyb", array("first_id", "second_id"), null, $this);
        
        $this->tinyajax->process();
        $this->load->view('ajax_multiplyb');
    }
[/code]

And the views file ajax_multiplyb.php look  like this:
[code]&lt;html&gt;
&lt;head&gt;
&lt;? $this->tinyajax->drawJavaScript(false,true); ?&gt;
&lt;/head&gt;
&lt;body&gt;
    Multiply:<br>
    &lt;input type="text" id="first_id" value="2"&gt; *
    &lt;input type="text" id="second_id" value="3"&gt; =
    &lt;input type="text" id="third_id" value=""&gt; 
    &lt;input type="button" value=" * " onclick="ajax_multiplyb()"&gt;
    <br/>
    <div id="result_div">&nbsp;</div>
&lt;/body&gt;
&lt;/html&gt;[/code]