[[Category:Library::View]] | [[Category:Library::Community]]

[h3]Introduction[/h3]This is a cake-like layout/view system... 

[h3]Source[/h3][b]/application/libraries/Layout.php[/b]
[code]&lt;?php  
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
        $loadedData = array();
        $loadedData['content_for_layout'] = $this->obj->load->view($view,$data,true);
        
        if($return)
        {
            $output = $this->obj->load->view($this->layout, $loadedData, true);
            return $output;
        }
        else
        {
            $this->obj->load->view($this->layout, $loadedData, false);
        }
    }
}
?&gt; [/code]
[h3]Usage[/h3]
[h4]Loading the library[/h4]
You can use it in two ways. First and obvious is to place the following line in the controller's constructor function.
[code]$this->load->library('layout', 'layout_main');[/code]
The second is by enabling codeIgniter to autoload the library by editing [b]/application/config/autoload.php[/b][code]$autoload['libraries'] = array('layout');[/code]After you do either of the above, and the library is loaded, in your controller you may do this: [code]$this->layout->view('/shop/view_cart', $data);[/code]
[h4]Master layout[/h2]
[b]/application/views/layout_main.php[/b]
Your view file must use $content_for_layout. For example:[code]&lt;html&gt;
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
      &lt;?php echo $content_for_layout?&gt;
    </div>
  </div>
  <div id="footer" > Footer </div>
</div>
&lt;/body&gt;
&lt;/html&gt;[/code]