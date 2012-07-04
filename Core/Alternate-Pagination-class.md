[[Category:Core]] | [[Category:Core::Community]] | [[Category:Core::Pagination]]

[h3]An Alternate CI Pagination Library[/h3]
This alternate pagination lib (Requires PHP5) uses page numbers in the URI as opposed to the offsets used by the stock class. Where the default CI class returns a html string, this class returns an array to be formatted by your own templates or views. 

[h3]The library init code[/h3]
This is the library init code

[b]application/init/init_altpage.php[/b]
[code]&lt;?php if (!defined('BASEPATH')) exit('Direct access not permitted!');

if (! class_exists('Altpage')){
  include_once(APPPATH.'libraries/Altpage'.EXT);
}

$obj =& get_instance();
$obj-&gt;altpage = new Altpage();
$obj-&gt;ci_is_loaded[] = 'altpage';

?&gt;[/code]

[h3]The Library[/h3]
This is the lib itself. 

[b]application/libraries/altpage.php[/b]
[code]&lt;?php
/* CI License & stuff */
class Altpage {

  public $page = 0;
  public $per_page = 20;
  public $total = 0;
  public $uri_segment;

  private $_link_uri = '';

  public function __construct($p=array()){
    if (count($p) &gt; 0) $this-&gt;init($p);
    log_message('debug', 'Altpage Class Initialized');
  }

  public function init($p){
    foreach($p as $k =&gt; $v){ $this-&gt;$k = $v; }
  }

  private function _setLinkURI(){
    $obj =& get_instance();
    $segs = $obj-&gt;uri-&gt;segment_array(); 
    if ($this-&gt;page &lt; 1){
      if (isset($segs[$this-&gt;uri_segment])){
        $this-&gt;page = (int) $segs[$this-&gt;uri_segment];
      } else {
        $this-&gt;page = 1;
      }
    }
    $segs[$this-&gt;uri_segment] = '%d';
    $this-&gt;_link_uri = $obj-&gt;config-&gt;item('base_url').implode('/', $segs);
  }

  private function _getLink($page){
    return (string) sprintf($this-&gt;_link_uri, $page);
  }

  public function create_links(){
    $num_pages = (int) ceil($this-&gt;total / $this-&gt;per_page);
    if ($this-&gt;total == 0 OR $this-&gt;per_page == 0 OR $num_pages &lt; 2) return '';
    $this-&gt;_setLinkURI();
    $pg=array();
    /* Upto 2 pages either side + current page */
    $pg['pages']=array();
    $t=(bool)($this-&gt;page &lt; 2);
    $pg['first'] =($t)? '': $this-&gt;_getLink(1);
    $pg['prev'] = ($t)? '': $this-&gt;_getLink($this-&gt;page - 1);
    if ($t===false){
      $i=2;
      while ($i&gt;0){
        if (($this-&gt;page - $i) &gt; 0){
          $pg['pages'][$this-&gt;page - $i] = $this-&gt;_getLink($this-&gt;page - $i);
        } 
        --$i;
      }
    }
    /* Current page should not be a clickable link! */
    $pg['pages'][$this-&gt;page]=$this-&gt;page;
    $t=(bool)($this-&gt;page &lt; $num_pages);
    if ($t===true){
      $i=1;
      while ($i&lt;=2){
        if (($this-&gt;page + $i) &lt;= $num_pages){
          $pg['pages'][$this-&gt;page + $i] = $this-&gt;_getLink($this-&gt;page + $i);
        }
        ++$i;
      }
    }    
    $pg['next'] = ($t)? $this-&gt;_getLink($this-&gt;page + 1): '';
    $pg['last'] = ($t)? $this-&gt;_getLink($num_pages): '';
    return $pg;
  }
}
  
?&gt;[/code]

[h3]Example Controller[/h3]
Here's the simple controller 

[b]application/controllers/testpagination.php[/b]
[code]&lt;?php

class Testpagination extends Controller {
  
  function index(){
    $this-&gt;load-&gt;library('altpage');
    $_p['total'] = 200; /* Total results */
    $_p['per_page'] = 20; /* Results Per Page */
    $_p['uri_segment']=2; /* Used to read and set pages */
    $this-&gt;altpage-&gt;init($_p);
    /* Pass pagination as array to the view */
    $this-&gt;load-&gt;view('pgtest', 
                      array('pagination'=&gt;$this-&gt;altpage-&gt;create_links()));
  }
}

?&gt;[/code]

[h3]Example View[/h3]

Here's the example view in [url=http://course-works.com/customized-paper]customized paper[/url], [http://customresearchpapers.co.uk/| academic writing] and [url=http://www.rushessay.com]custom essays[/url]  complete with example CSS, note how the current page is handled in the loop because you'll need to deal with this in your template or view. 

[url=http://www.unitransservice.org]English Translations[/url]

[b]application/views/pgtest.php[/b]
[code]&lt;html&gt;
 &lt;head&gt;
  &lt;title&gt;Alternate Pagination Class For CI&lt;/title&gt;
  &lt;style&gt;
   body { background-color: #000; font-family: Tahoma, Verdana; }
   #pagination { background-color: #eee; text-align: center; 
                 margin: 2em; padding: 0.75em; border: 4px solid #bad; }
   .currentpage,
   #pagination a:link,
   #pagination a:visited { color: #000; text-decoration: none; 
                            background-color: transparent;
                            padding: 2px; border: 1px solid #000; }
   #pagination a:hover { color: #fff; background-color: #bad; }
   #pagination a:focus,
   .currentpage { background-color: #fff; border: 1px solid #bad; 
                            font-weight: bold; }   
  &lt;/style&gt;
 &lt;/head&gt;
&lt;body&gt;
&lt;?php

if (isset($pagination)):

?&gt;

  &lt;div id="pagination"&gt;
    &lt;?php 
      if ($pagination['first']!=''){
        echo '   &lt;a href="'.$pagination['first'].'"&gt;&laquo; First&lt;/a&gt; ';
      }
      if ($pagination['prev']!=''){
        echo '   &lt;a href="'.$pagination['prev'].'"&gt;&#60;&lt;/a&gt; ';
      }
      foreach ($pagination['pages'] as $page=&gt;$link){

        /* NOTE: Current page should NOT be a clickable link */
        if ($page==$link){
          echo '   &lt;span class="currentpage"&gt;'.$page.'&lt;/span&gt; ';
        } else {
          echo '   &lt;a href="'.$link.'"&gt;'.$page.'&lt;/a&gt; ';
        }
      }
      if ($pagination['next']!=''){
        echo '   &lt;a href="'.$pagination['next'].'"&gt;&#62;&lt;/a&gt; ';
      }
      if ($pagination['last']!=''){
        echo '   &lt;a href="'.$pagination['last'].'"&gt;Last &raquo;&lt;/a&gt;';
      }
    ?&gt;
  &lt;/div&gt;

&lt;?php
endif;
?&gt;
 &lt;/body&gt;
&lt;/html&gt;[/code]