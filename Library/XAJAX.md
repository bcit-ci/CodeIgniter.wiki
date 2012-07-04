[[Category:Libraries]]
[[Category:Libraries::AJAX]]


[b]Nov 6, 2007.  For updated references:[/b]
See forum topic: [url=http://codeigniter.com/forums/viewthread/59808/]Xajax 0.5.3 in Code Igniter 1.5.4[/url]
Wiki Entry: [[Xajax perfect setup]]


Note: This doc is obsolete

(Originally at [url=http://www.codeigniter.com/forums/viewthread/493/]http://www.codeigniter.com/forums/viewthread/493/[/url] and [url=http://www.codeigniter.com/forums/viewthread/248/]http://www.codeigniter.com/forums/viewthread/248/[/url])

[url=http://xajax.sourceforge.net]Xajax[/url] is an AJAX library for PHP that allows you to create AJAX functionality without writing javascript. It's very functional and fairly simple to use.

To set this up, put xajax.php (originally called xajax.inc.php - removed the .inc to be more Codeigniter-like) and xajaxResponse.inc.php (I left the .inc in here, since it’s included by xajax.php) in your application/libraries/ folder. Create an application/init/init_xajax.php file:

[code]&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

if ( ! class_exists('xajax'))
{
     require_once(APPPATH.'libraries/xajax'.EXT);
}

$obj =& get_instance();
$obj->xajax = new xajax();
$obj->ci_is_loaded[] = 'xajax';

?&gt;[/code]

You also need to put xajax.js somewhere web-accessable, I used a top-level folder called "/js". You'll need to reference this file when called xajax::getjavascript()

[b]Note: if you want to put this in your core codeigniter libraries path (ie, system/libraries and system/init), you should change [em]APPPATH[/em] to [em]BASEPATH[/em] in the above code.[/b]

[h3]Example of use[/h3]

Here’s an example controller method showing it working:

[code]class testxajax extends controller {
  function index() {
    function test_function($number) {
      $objResponse = new xajaxResponse();
      $objResponse->addAssign("SomeElementId","innerHTML", "Xajax is working. Lets add: ".($number+3));
      return $objResponse->getXML();
    }

    $this->load->library('xajax');

    $this->xajax->registerFunction("test_function");

    $this->xajax->processRequests();

    $template['xajax_js'] = $this->xajax->getjavascript(null, '/js/xajax.js');

    $template['content'] = '&lt;div id="SomeElementId">&lt;/div>&lt;input type="button" value="test" onclick="xajax_test_function(2);"&gt;';

    $this-&gt;load-&gt;view('template', $template);
  }
}[/code]

For this example, you also need view called ‘template’ that echos $xajax_js in the head, and $content in the body. You'll have to modify the path in the getjavascript() call if you put xajax.js somewhere else.

[h3]For those of you who don't want to define the function within the code..[/h3]
If you tried the example above but didn't like how you have to define the function "test_function" within the
index() function, you can do that as well by just changing the line:
[code]
    $this->xajax->registerFunction("test_function");
[/code]
to:
[code]
$this->xajax->registerFunction(array('test_function',&$this,'test_function'));
[/code]

Here's the example above, with slightly altered (and cleaner) code:

[code]

Class Testajax Extends Controller 
{
    function Testajax()
    {
      parent::controller();
          $this->xajax->registerFunction(array('test_function',&$this,'test_function'));
          $this->xajax->processRequests();
    }
    
    function test_function($number) 
    {
              $objResponse = new xajaxResponse();
          $objResponse->addAssign("SomeElementId","innerHTML", "Xajax is working. Lets add: ".($number+3));
                  return $objResponse->getXML();
    }
    function index() 
    {
        $template['xajax_js'] = $this->xajax->getjavascript(null, '/js/xajax.js');

        $template['content'] = '&lt;div id="SomeElementId">&lt;/div>&lt;input type="button" value="test" onclick="xajax_test_function(2);"&gt;';

        $this-&gt;load-&gt;view('template', $template);
    
    }
   

}

[/code]

[b]Couple of caveats:[/b]

You have to define the function before you call xajax->registerFunction(), and you have to register all the functions before calling xajax->processRequests(). I was hoping to build processRequests into the init file, but unfortunately it wasn’t possible.