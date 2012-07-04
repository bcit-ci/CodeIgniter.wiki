[[Category:Library]] | [[Category:Library::External]] | [[Category:Library::Charts]]

[h3]Introduction[/h3]
This is a brief summary of how to integrate the JpGraph charting library with CodeIgniter. JpGraph is a comprehensive charting package with support for over 15 chart types. The [url=http://www.aditus.nu/jpgraph/]source code is available[/url] for download (there are separate versions for PHP4 and PHP5).  Keep in mind that JpGraph has a very large codebase, so be sure to include only the specific libraries you need for each chart.

[i]Note: This example was tested using Windows, Apache 2 w/mod_rewrite, PHP 5.1, CodeIgniter 1.5.2[/i]
[h3]Installation[/h3]
[h4]Setup[/h4]
[b]1)[/b] Download JpGraph (I used version 2.14 for PHP5) and copy the contents of the "src" folder to the "system/plugins/jpgraph" directory.
[b]2)[/b] Create a directory "temp" in your document root (same directory as your index.php) to store the generated charts.  Make sure this directory is writable by Apache.
[b]3)[/b] If you use mod_rewrite, add the "temp" directory to your .htaccess exclusion list.  My .htaccess file now looks like the following:
[code]RewriteEngine on
RewriteRule ^$ /index.php [L]
RewriteCond $1 !^(index\.php|img|css|temp|js|video_files|robots\.txt|favicon\.ico)
RewriteRule ^(.*)$ /index.php/$1 [L][/code]
[h4]Create the CI Files[/h4]
[b]1)[/b] Create the Plugin “jpgraph_pi.php” in “system/plugins” with a function for each of your required chart types (only use the libraries you need for any given chart to reduce overhead).  The charting code is from the example0.php file included with the JpGraph download.

[code]&lt;?php
function linechart($ydata, $title='Line Chart')
{
    require_once("jpgraph/jpgraph.php");
    require_once("jpgraph/jpgraph_line.php");    
    
    // Create the graph. These two calls are always required
    $graph = new Graph(350,250,"auto",60);
    $graph->SetScale("textlin");
    
    // Setup title
    $graph->title->Set($title);
    
    // Create the linear plot
    $lineplot=new LinePlot($ydata);
    $lineplot->SetColor("blue");
    
    // Add the plot to the graph
    $graph->Add($lineplot);
    
    return $graph; // does PHP5 return a reference automatically?
}
?&gt;[/code]

[b]2)[/b] Create the Controller (system/application/controllers/chart.php):
[code]&lt;?php

class Chart extends Controller {

    function Chart()
    {
        parent::Controller();
        $this->load->helper('url');
        $this->load->plugin('jpgraph');    
    }
    
    function index()
    {
        $data['title'] = "Using JpGraph from CodeIgniter 1.5";        
        $data['heading'] = "Example 0 in JpGraph 2.1.4";        
            
        // Setup Chart
        $ydata = array(11,3,8,12,5,1,9,13,5,7); // this should come from the model        
        $graph = linechart($ydata, 'This is a Line Chart');  // add more parameters to plugin function as required
        
        // File locations
        // Could possibly add to config file if necessary
        $graph_temp_directory = 'temp';  // in the webroot (add directory to .htaccess exclude)
        $graph_file_name = 'test.png';    
        
        $graph_file_location = $graph_temp_directory . '/' . $graph_file_name;
                
        $graph->Stroke('./'.$graph_file_location);  // create the graph and write to file
        
        $data['graph'] = $graph_file_location;
        
        $this->load->view('chart_view', $data);
    }
}
?&gt;[/code]

[b]3)[/b] Create the View (system/application/views/chart_view.php):
[code]&lt;html&gt;
&lt;body&gt;
&lt;head&gt;
&lt;title&gt;&lt;?=$title?&gt;&lt;/title&gt;
&lt;/head&gt;
<h1>&lt;?=$heading?&gt;</h1>
<img src="&lt;?= base_url(). "/>
&lt;/body&gt;
&lt;/html&gt;[/code]

That’s it!  On my configuration, I run the file as http://charting/chart (using an apache virtual host, mod_rewrite, and $config[’base_url’] = “http://charting”; and $config[’index_page’] = “”;

There are clearly many improvements that can be made to the code (e.g. models, more dynamic plugin structure, etc.).

[h3]Update for Codeigniter 2+[/h3]
This tutorial was useful but some updates had to be made for the changes in codeigniter 2+ with the removal of the plugins folder.
• copied contents of the src folder to "application/libraries/jpgraph"
• created a file "application/libraries/Jpgraph.php"

[code]
&lt;?php
class Jpgraph {
    function linechart($ydata, $title='Line Chart')
    {
        require_once("jpgraph/jpgraph.php");
        require_once("jpgraph/jpgraph_line.php");    
        
        // Create the graph. These two calls are always required
        $graph = new Graph(350,250,"auto",60);
        $graph->SetScale("textlin");
        
        // Setup title
        $graph->title->Set($title);
        
        // Create the linear plot
        $lineplot=new LinePlot($ydata);
        $lineplot->SetColor("blue");
        
        // Add the plot to the graph
        $graph->Add($lineplot);
        
        return $graph; // does PHP5 return a reference automatically?
    }
}
[/code]
• in my controller construct
[code]$this->load->library('jpgraph');[/code]
• and instead of

[code]$graph = linechart($ydata, 'This is a Line Chart');  // add more parameters to plugin function as required[/code]

call the function as so:

[code]$graph = $this->jpgraph->linechart($ydata, 'This is a Line Chart');  // add more parameters to plugin function as required[/code]