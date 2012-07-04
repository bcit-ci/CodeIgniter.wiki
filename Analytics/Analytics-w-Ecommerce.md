[[Category:Analytics]]

I have created a library based on the Analytics helper posted by manilodisan. I made this into a library and added support for ecommerce tracking.

[[File:Analytics_Lib.zip]]

Usage:
In your controller.php
[code]

    $this->load->library('Analytics_Lib');
    
    //Add transaction detail to code
    //add_trans('order_id','Company Name','Order Total','Tax','Shipping','City','State','Country');
    $this->analytics_lib->add_trans('1234','Test Company','200','0','0','City','State','USA');

    //Add order line item detail to code
    //add_item('order_id','SKU','Product Name','Category','Price','Quantity');
    $this->analytics_lib->add_item('1234','16-10','Test Product','Category','100','1');

    //Generate entire Analytics javascript code
    // @trackpage (optional)
    // @UA-Account can be set in config $config['google_uacct']
    //generate('trackpage','UA-Account');
    $data['analytics'] = $this->analytics_lib->generate();

    $this->load->view('page',$data);
[/code]

In your view ie page.php
[code]
    &lt;html&gt;
        &lt;head&gt;
        &lt;title&gt;Site Name&lt;/title&gt;
        &lt;?php echo $analytics;?&gt;
        &lt;/head&gt;
        &lt;body&gt;
        Body Goes Here
        &lt;/body&gt;
    &lt;html&gt;
[/code]

If you already copied and pasted the Analytics code from your Dashboard, you can add just the ecommerce snippets by the method show below:

In your controller.php
[code]
    $this->load->library('Analytics_Lib');
    
    //Add transaction detail to code
    //add_trans('order_id','Company Name','Order Total','Tax','Shipping','City','State','Country');
    $this->analytics_lib->add_trans('1234','Test Company','200','0','0','City','State','USA');

    //Add order line item detail to code
    //add_item('order_id','SKU','Product Name','Category','Price','Quantity');
    $this->analytics_lib->add_item('1234','16-10','Test Product','Category','100','1');
    
    //Generate only pageTracker._addTrans & pageTracker._addItem
    $data['addTrans'] = $this->analytics_lib->getTrans();
    $data['addItem'] = $this->analytics_lib->getItem();

    $this->load->view('page',$data);
[/code]

In your view page.php
[code]
    &lt;html&gt;
        &lt;head&gt;
        &lt;title&gt;Site Name&lt;/title&gt;
        &lt; script type="text/javascript"&gt;
var gaJsHost = (("https:" == document.location.protocol) ? "https://ssl." : "http://www.");
[removed](unescape("[removed][removed]"));
[removed]
&lt; script type="text/javascript"&gt;
try {
var pageTracker = _gat._getTracker("UA-XXXXXX-X");
pageTracker._trackPageview();
&lt;?php echo $addTrans;?&gt;
&lt;?php echo $addItem;?&gt;
} catch(err) {}[removed]
        &lt;/head&gt;
        &lt;body&gt;
        Body Goes Here
        &lt;/body&gt;
    &lt;html&gt;
[/code]