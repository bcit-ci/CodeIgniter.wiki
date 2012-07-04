[h1]This is a cake-like layout/view system...[/h1]

[h2]The Class File: (/application/libraries/Layout.php)[/h2]

[code]
&lt;?php  
if (!defined('BASEPATH')) exit('No direct script access allowed');

class Layout
{
    
    var $obj;
    var $layout;
    
    function Layout($layout = "layout_main")
    {
        $this->obj =& get_instance();
        $this->layout = $layout;
    }

    function setLayout($layout)
    {
      $this->layout = $layout;
    }
    
    function view($view, $data=null, $return=false)
    {
        $data['content_for_layout'] = $this->obj->load->view($view,$data,true);
        
        if($return)
        {
            $output = $this->obj->load->view($this->layout,$data, true);
            return $output;
        }
        else
        {
            $this->obj->load->view($this->layout,$data, false);
        }
    }
}
?&gt; 
[/code]

[h2]In Your Controller:[/h2]

<u>Place this in the Controllers Constructor:</u>
[code]
$this->load->library('layout', 'layout_main');
[/code]

<u>~or~</ul>

<u>Autoloading the library in your (/application/config/autoload.php) file:</u>
[code]
$autoload['libraries'] = array('layout');
[/code]


<u>Place this in the Controllers Methods:</u>
[code]
$this->layout->view('/shop/view_cart', $data);
[/code]



[h2]Master Layout Files: (/application/views/layout_main.php)[/h2]

Your View file must use $content_for_layout. For example:

[code]
&lt;html&gt;
&lt;head&gt;
&lt;title&gt;&lt;?=$title_for_layout?&gt;&lt;/title&gt;
&lt;meta http-equiv="content-type" content="text/html;charset=utf-8" /&gt;
&lt;link rel="stylesheet" href="/css/main.css" type="text/css" /&gt;
&lt;/head&gt;
&lt;body&gt;
<div id="pagewidth" >
  <div id="header" ><img src="/images/header.jpg" width="700" height="200"></div>
  <div id="wrapper" class="clearfix" >
    <div id="twocols" class="clearfix">
    &lt;?=$content_for_layout?&gt;
    </div>
  </div>
  <div id="footer" > Footer </div>
</div>
&lt;/body&gt;
&lt;/html&gt;
[/code]