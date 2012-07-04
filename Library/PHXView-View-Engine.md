[[Category:Libraries]]
[[Category:Libraries::TEMPLATE_ENGINES]]

This is a View engine that wraps the built in CI engine and allows the use of components and layouts.  Components can be used to create pieces of the site that are common to many areas of your site/application.  Layouts allow you to define a single file as a shell for your site to work inside of.

[h2]Installation:[/h2]
1. Download [url=[[File:PHXView.zip]]]PHXView[/url] zip and unpack.
2. Copy PHXView.php to your application/libraries folder.
3. Create the following folders: application/components, application/layouts, application/views/components, application/views/layouts
4. Add PHXView to your autoloads.

[h2]Usage:[/h2]
[h3]Simple Usage:[/h3]
[b]Create a layout file:[/b]

File name: application/views/layouts/default.php
[code]
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;

&lt;?=$view ?&gt;

&lt;/body&gt;
&lt;/html&gt;
[/code]

[b]Create a view file:[/b]

File name: application/views/testphxview.php
[code]
Hi, I'm the rendered view file.
[/code]

[b]Create a controller:[/b]

File name: application/controller/test.php
[code]
&lt;?php

class Test extends Controller
{
    function index()
    {
        $this->load->phxview->RenderView('testphxview');
        $this->load->phxview->RenderLayout('default.php');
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

[h3]More Complicated Usage:[/h3]
[b]Create a layout class:[/b]
Notes: Layout and component classes have one requirement.  They must implement a Render method that accepts a data array as the first parameter and an engine array as the second parameter by reference.  The engine array is used to reference back to the phxview engine for the final rendering. Also the file name and class name should be the same.

File name: application/layouts/default.php
[code]
&lt;?php

class default
{
    function Render($data, &$engine)
    {
        $data['layoutData'] = 'Hi, I am data added from the layout class!';
        
        $engine->RenderLayoutView('default', $data);
    }
}

?&gt;
[/code]

[b]Create a layout file:[/b]

File name: application/views/layouts/default.php
[code]
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;

<p>&lt;?=$layoutData ?&gt;</p>

<p>&lt;?=$view ?&gt;</p>

&lt;/body&gt;
&lt;/html&gt;
[/code]

[b]Create a view file:[/b]

File name: application/views/testphxview.php
[code]
Hi, I'm the rendered view file.
[/code]

[b]Create a controller:[/b]

File name: application/controller/test.php
[code]
&lt;?php

class Test extends Controller
{
    function index()
    {
        $this->load->phxview->RenderView('testphxview');
        $this->load->phxview->RenderLayout('default.php');
    }
}

?&gt;
[/code]

When visiting /test you should receive the following output.
[code]
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;

<p>Hi, I am data added from the layout class!</p>

<p>Hi, I'm the rendered view file.</p>

&lt;/body&gt;
&lt;/html&gt; 
[/code]