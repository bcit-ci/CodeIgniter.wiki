[url=http://htmlpurifier.org/download]Download[/url] the distribution. Save in Application/helpers directory. Create file and name to htmlpurifier_helper.php 


[h4]CREDITS:[/h4]
[b]Author: [url=http://pinoytech.org/]Thorpe Obazee[/url]
Updated for 2.0.x: Coccodrillo
The original HTML Purifier package [url=http://htmlpurifier.org/]http://htmlpurifier.org/[/url][/b]

htmlpurifier_helper.php

[code]
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

function purify($dirty_html)
{

     if (is_array($dirty_html))
    {
        foreach ($dirty_html as $key => $val)
        {
            $dirty_html[$key] = purify($val);
        }

        return $dirty_html;
    }

    if (trim($dirty_html) === '')
    {
        return $dirty_html;
    }

    require_once(APPPATH."helpers/library/htmlpurifier/HTMLPurifier.auto.php"); 
    require_once(APPPATH."helpers/library/htmlpurifier/HTMLPurifier.func.php");

    $config = HTMLPurifier_Config::createDefault();

    $config->set('HTML.Doctype', 'XHTML 1.0 Strict');

    return HTMLPurifier($dirty_html, $config);

}
?&gt;
[/code]
From the controller:

[code]
&lt;?php
    public function cleanmyhtml()
    {
           $this->load->helper('htmlpurifier');
           $dirty_html = '<a >ds</a><p>test<br /><img src="noalt.jpg">';
           $clean_html = purify($dirty_html);
           echo $clean_html;
    }

?&gt;
[/code]