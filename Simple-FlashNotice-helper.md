This is easy to use and simple FlashNotice Helper. It will help you to display error or notice message after some action. The message will be displayed only once and deleted afterwards.

To use it:
1. save code below as "flash_helper.php" into your applciation/helpers directory.
2. load helper using $this->load->helper("flash");

In your view:
- To set notice:
```php
setflash("Write notice","notice");
```
- To set error:
```php
setflash("Write error information","error");
```
- To display notices on the page:
```php
&lt;?=flash();?&gt;
```

You can use any other notice types in second parameter as this will result in class name of block element. Style #flash using CSS as you wish.

```php
&lt;?php
function flash() {
    $flash = $_SESSION["flash"];
    unset($_SESSION["flash"]);

    foreach($flash as $key=>$val) {
        $str .= '<div id="flash" class="'.$key.'">'.$val."</div>";
    }
    
    return $str;
    
}
function setflash($error="An error has occurred",$type="error") {
    return $_SESSION["flash"][$type] = $error;
}
?&gt;
```

You may use script.aculo.us and Prototype to automatically hide notice after few seconds.

e.g.
```php
window.onload = setTimeout("new Effect.Fade('flash')",7000);
```

If you have any other ideas, please contact me at stefan@cleverleap.com or visit www.cleverleap.com.