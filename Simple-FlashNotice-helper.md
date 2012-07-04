This is easy to use and simple FlashNotice Helper. It will help you to display error or notice message after some action. The message will be displayed only once and deleted afterwards.

To use it:
1. save code below as "flash_helper.php" into your applciation/helpers directory.
2. load helper using $this->load->helper("flash");

In your view:
- To set notice:
[code]setflash("Write notice","notice");[/code]
- To set error:
[code]setflash("Write error information","error");[/code]
- To display notices on the page:
[code]&lt;?=flash();?&gt;[/code]

You can use any other notice types in second parameter as this will result in class name of block element. Style #flash using CSS as you wish.

[code]&lt;?php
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
?&gt;[/code]

You may use script.aculo.us and Prototype to automatically hide notice after few seconds.

e.g.
[code]window.onload = setTimeout("new Effect.Fade('flash')",7000);[/code]

If you have any other ideas, please contact me at stefan@cleverleap.com or visit www.cleverleap.com.