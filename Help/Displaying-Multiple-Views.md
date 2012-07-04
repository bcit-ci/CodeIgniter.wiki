[[Category:Help::Views]] | [[Category:Help::TipsAndTricks]]
[b]NOTE: This article was written before version 1.6. Version 1.6 of CI allows multiple views to be loaded in same controller function.[/b]
[h3]Introduction[/h3]
When you try and load more than one View (for whatever reason) in one function, you see that it simply just won't work. There are a bunch of ways to do this

See also [[Displaying Multiple Templates]]

[h3]Method 1 - Concatenating views[/h3]
This method combines the output of all your views sequentially, so for example, you might have a view that sets up your headers, then your content, then your footers.

Find your function (or functions) where you have more than one view call ($this->load->view('', '', '');), and replace them with:

[code]$output  = $this->load->view('your_view', 'your_data', true);
$output .= $this->load->view('your_other_view', 'your_other_data', true);
$output .= $this->load->view('your_last_view', 'your_last_data', true);

$this->output->set_output($output);[/code]

As you can see, all the View calls are assigned to the $output variable. Also, *every* View call must have that last bit of TRUE at the end, like so:

Correct:

[code]$output  = $this->load->view('your_view', 'your_data', true);
$output .= $this->load->view('your_other_view', 'your_other_data', true);
$output .= $this->load->view('your_last_view', 'your_last_data', true);

$this->output->set_output($output);[/code]

Incorrect:

[code]$output  = $this->load->view('your_view', 'your_data');
$output .= $this->load->view('your_other_view', 'your_other_data');
$output .= $this->load->view('your_last_view', 'your_last_data');

$this->output->set_output($output);[/code]

Also, the first View call must have [code]$output = [/code] before it. Then the View calls after the first one, have to have [code]$output .=[/code] before them.

You can also, alternatively, pass the $output variable to the Output Class that CodeIgniter has (for caching or things like that), like so:

[code]$output  = $this->load->view('your_view', 'your_data', true);
$output .= $this->load->view('your_other_view', 'your_other_data', true);
$output .= $this->load->view('your_last_view', 'your_last_data', true);

$this->output->set_output($output);

... your output parsing, caching, etc code here ...[/code]

[h3]Method 2 - Embedding views[/h3]
This method embeds a view within another view.

You can have a view that formats a menu, one that displays the contents of an article, and one that contains the overall template.

[b]views/menu.php:[/b]
[code]<ul>
&lt;?php foreach ($items as $url=>$item) {
   echo '<li><a href="'.$url.'">'.$item.'</a></li>';
}
?&gt;
</ul>[/code]

[b]views/article.php:[/b]
[code]<div id="article">
<h1>&lt;?= $title ?&gt;</h1>
<span class="date">&lt;?= $date ?&gt;</span>
<span class="author">&lt;?= $author ?&gt;</span>
<p>&lt;?php echo nl2br( str_replace("\n\n","</p><p>", $body )); ?&gt;</p>
</div>[/code]

[b]views/maintemplate.php:[/b]
[code]&lt;html&gt;
&lt;head&gt;
&lt;title&gt;&lt;?= $title ?&gt; - My Site&lt;/title&gt;
&lt;link rel="stylesheet" type="text/css" href="/css/main.css" /&gt;
&lt;/head&gt;
&lt;body&gt;
   <div id="wrapper">
      <div id="header">My Embedded-View Site</div>
      <div id="menu">&lt;?= $menu ?&gt;</div>
      <div id="content">&lt;?= $content ?&gt;</div>
      <div id="footer">&copy; 2006&lt;?php $endyear = date("Y"); if ($endyear != 2006) echo '-'.$endyear; ?&gt; Me</div>
   </div>
&lt;/body&gt;
&lt;/html&gt;[/code]

To use this in your controller (let's pretend $row is the contents of some article pulled from a database):

[code]$menu['items'] = array("/articles" => "Articles", "/authors" => "Authors");

$template['title'] = $row['title'];
$template['menu'] = $this->load->view('menu', $menu, true);
$article['title'] = $row['title'];
$article['author'] = $row['author'];
$article['date'] = $row['date'];
$article['body'] = $row['body_text'];
$template['content'] = $this->load->view('article', $article, true);

$this->load->view('maintemplate', $template);[/code]

How this works is the first two views return output, which is added to our $template array. This array is then passed to the final template, where all the rendering happens.

The benefit of this over method #1 above is that each view contains a more-or-less standalone and relevant chunk of HTML (ie, you don't need a seperate header and footer that have &lt;body&gt; and &lt;/body&gt;, respectively). This makes adding things like the wrapper <div> much easier, as there's only one file to edit, and thus minimizes the possibility of unmatched elements and other HTML errors. To make things even easier to read, you can put HTML comments in your views at the start and end, like &lt;!-- START of menu view --&gt;. When debugging, these will make the resulting HTML very simple to read.