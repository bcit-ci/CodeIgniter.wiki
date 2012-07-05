This may help.
It uses Nick Husher’s <a href="http://codeigniter.com/forums/viewthread/104787/">assets management idea</a> and is set to jun jquery, you can change that.

```php

if ( ! function_exists('_insert_js')){    
  function _insert_js( $JQ = 'unknown', $debug = FALSE ){
    $js = array();
    $js[] = '[removed][removed]';
   if( is_array($JQ) and count($JQ) > 0 )
   {
    foreach( $JQ  as $script  ){
     $js[] = '[removed][removed]';
    }
  }
  ob_start();
  echo "\r\n";
  foreach( $js as $line ){
  echo $line . "\r\n";
  }
  return ob_get_clean();
  }
}

```

In my controller I use…

```php

$initialize_js = _insert_js( array('/scripts/my_other_script.js') );
$this->load->view('my_view',$initialize_js);

```

and in my view…
```php

&lt;?php echo $initialize_js; ?&gt; 

```