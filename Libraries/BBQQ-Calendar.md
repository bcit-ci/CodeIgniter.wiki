You can find many php classes at <a href="http://www.phpclasses.org/">http://www.phpclasses.org/</a>.
This time I'd like to add a new class called <a href="http://www.phpclasses.org/browse/package/5743.html">BBQQ calendar</a> to library. I know that there is <a href="http://codeigniter.com/user_guide/libraries/calendar.html">a calendar class</a> for CodeIgniter, but this will show you how simple is to add a third party php class to CI.

<h3>Files</h3>
Download a zip file from <a href="http://www.phpclasses.org/browse/package/5743.html#download">http://www.phpclasses.org/browse/package/5743.html#download</a>. You need to register and sign-in in order to see a download link. Unzip it somewhere in your desktop.
Open calendar.php and replace &lt;?php with the following code at the top and save it as BBQQ_Calendar.php in application/libraries/ directory.

<code>
&lt;?php if ( ! defined('BASEPATH')) exit('No direct script access allowed'); 
</code>

<h3>Controller</h3>

Copy, paste the following code and save it as calendar.php in controllers directory.

<code>
&lt;?php
class calendar extends Controller {

    function __construct() {
        parent::__construct();
        $this->load->library('BBQQ_Calendar');
    }
    
    function index()
    {
        
        $this->load->view('calendar_view');
    }    
}
</code>

<h3>View</h3>
Copy, paste the following code and save it as calendar_view.php in views directory.
Please note that I added &lt;base href="&lt;?=base_url();?&gt;" /> in head section.
This allows us to link a css (and javascript if you are using) file with &lt;link href="css/example.css" media="screen" rel="stylesheet" type="text/css" > 

<code>
<!DOCTYPE html>&lt;html&gt;
&lt;head&gt;
&lt;title&gt;BBQQ CALENDAR&lt;/title&gt;
&lt;base href="&lt;?=base_url();?&gt;" /&gt;
&lt;meta http-equiv="Content-Type" content="text/html; charset=utf-8" &gt;
&lt;link href="css/example.css" media="screen" rel="stylesheet" type="text/css" &gt;
&lt;body&gt;
<h3>A plain calendar with all default settings</h3>
&lt;?php
$cal = new BBQQ_Calendar();
$cal->render(0);
?&gt;

<h3>A plain calenar with raw output, for geektool</h3>
<pre style="background:#333;width:420px;padding:12px;">
&lt;?php
$cal->render(0, 1);
?&gt;
</pre>

<h3>Customised Week Day Titles</h3>
<p>change sun/sat to sunday/saturday</p>
&lt;?php
$cal->setWeekDayTitle(array(
    'sun' => 'Sunday',
    'sat' => 'Saturday'
));
$cal->render(0);
?&gt;

<h3>Customised header</h3>
&lt;?php
$cal->render(0, 0,
    '<tr><th colspan="7" style="background:#69c;">simple calendar</th></tr>' .
    '<tr><th>s</th><th>m</th><th>t</th><th>w</th><th>t</th><th>f</th><th>s</th></tr>'
);
?&gt;

<h3>Hightlight Days With Customised Templates (Advanced Usage)</h3>
&lt;?php
$days = array(
            // custom template for today
            $cal->getToday('j') => array(
                'template' => '<b>TODAY: :num</b>'
            ),
            // highlight day: 5 with custom template/scripts and wrapper tag
            5 => array(
                'template' => '<a href="event?id=event_:timestamp">:num</a>',
                'wrapper' => array(
                   'tag' => 'td',
                   'id'    => null,
                   'class' => 'cal-thu',
                   'format' => 'j F, Y',
                   'style' => 'color:red;background:yellow',
                   'onclick' => "alert&#40;'Title: ' + this.title&#41;;return false;",
                   'title' => ':title'
                )
            ),
            // highlight day: 12 with custom template and wrapper tag
            12 => array(
                'template' => '<a href="?id=event_:title">:num</a>',
                'wrapper' => array(
                   'tag' => 'td',
                   'id'    => null,
                   'class' => 'cal-thu',
                   'format' => 'j F, Y',
                   'style' => 'color:red;background:green',
                   'title' => 'some :title'
                )
            )
        );

$cal->highlightDays($days);
$cal->render(0);
?&gt;
&lt;/body&gt;
&lt;/html&gt;
</code>
<h3>CSS</h3>
Create a css folder as the same level as sytem, application and img folder.
Find a file called example.css in the unzipped folder. Move this file to css folder.

<h3>Results</h3>
<a href="http://www.okadadesign.no/blog/img/BBQQ-CALENDAR.jpg"><img src="http://www.okadadesign.no/blog/wp-content/uploads/2009/10/BBQQ-CALENDAR-151x300.jpg" alt="BBQQ-CALENDAR" title="BBQQ-CALENDAR" width="151" height="300" class="alignleft size-medium wp-image-352" /></a>

<a href="http://www.okadadesign.no/blog/?p=340">http://www.okadadesign.no/blog/?p=340</a>