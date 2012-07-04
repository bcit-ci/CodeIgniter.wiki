[[Category:Libraries]]
[[Category:Libraries::TEMPLATE_ENGINES]]

This is a View engine that wraps the built in CI engine and allows the use of components and layouts.  Components can be used to create pieces of the site that are common to many areas of your site/application.  Layouts allow you to define a single file as a shell for your site to work inside of.

Installation:
1. Download PHXView zip and unpack.
2. Copy PHXView.php to your application/libraries folder.
3. Create the following folders: application/components, application/layouts, application/views/components, application/views/layouts
4. Add PHXView to your autoloads.

Usage:

Simple Usage:
Create a layout file:

File name: application/views/layouts/default.php
[code]
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;

&lt;?=$view ?&gt;

&lt;/body&gt;
&lt;/html&gt;
[/code]

Create a view file:

File name: application/views/testphxview.php
[code]
Hi, I'm the rendered view file.
[/code]

Create a controller:

File name: application/controller/test.php
[code]
&lt;?php

class Test extends Controller
{
    function index()
    {
        $this->load->phxview->RenderView('testphxview');
        $this->load->phxview->RenderLayout('deafult.php');
    }
}

?&gt;
[/code]

What you should receive as output when you visit /test is:
[code]
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;

Hi, I'm the rendered view file.

&lt;/body&gt;
&lt;/html&gt;
[/code]