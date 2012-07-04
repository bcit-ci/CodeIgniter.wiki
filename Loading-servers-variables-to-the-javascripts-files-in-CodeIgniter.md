One of the motives I created the article [url=http://codeigniter.com/wiki/Virtual_file_extensions_hook_for_CodeIgniter/]"Virtuals formats hooks for CodeIgniter"[/url] was for creating the feature of this article. Imagine you have some variables you wanna to load into your scripts but this values changes depending from data manipulated from the serverside (in our case a CodeIgniter application), and we don’t like to put this variables between [removed][removed] tags, because this is ugly, and a non good programming practice as the YSlow Firefox plugin rule  says: [url=http://developer.yahoo.com/performance/rules.html#external]Yahoo Developers[/url]. So what I do is to build a new Controller called "configs" which in the constructor builds me to variables I need for my ExtJS based application.  This is the code:
 
 
[code]class Configs extends Controller{
 
function Configs()
{
parent::Controller();
$this->load->helper('url');
$this->globals['base_url']=base_url();
$this->globals['scripts_base']=$this->globals['base_url'].'system/public/scripts/';
}
 
function index()
{
echo "This hosts dynamics virtual files for global vars";                
}
 
function global_vars($archive)
{
switch($this->router->format)
{
case "js": //If you are asking for a javascript file
foreach($this->$archive as $key_name=>$key_value)
echo "var $key_name='$key_value';\n";
}
}
}[/code]
 
 
So in your view file you could put:
[removed][removed] and keep the HTML code optimized and clean, and this fake script file adapts to the server configuration because is in fact a server script. It's very useful to those like me who develops application with javascript libraries like ExtJS, JQuery, Dojo and his friends ;)…
Thanks to anybody who reads this article, I hope it would be useful for you. I will thanks feedback to [email=eliecerhdz@gmail.com]me[/email].
Greetings, Eliecer ([b][color=red]EliuX[/color][/b]) Hdz. Garbey.