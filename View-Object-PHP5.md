[code]
&lt;?php  if (!defined('BASEPATH')) exit('No direct script access allowed');
/**
* View Object PHP5
* 
* Renders a layout with partials (blocks) inside.
* Renders partials only (header,content,footer. etc).
* Allows a plugin or module to render a partial.
*
* 
* Version 3.0.3 Wiredesignz (c) 2008-08-16
**/
class View
{
    public $layout;
    
    private $partials = array();
    
    private $vars = array();
    
    private static $ci;
    
    public function __construct($file = NULL, $data = NULL)    //specify a layout file to use
    {
        (isset(self::$ci)) OR self::$ci =& get_instance();
        
        $this->layout = $file;
        
        (is_array($data)) AND $this->vars = $data;
    }
       
    public function load($view, $file = NULL, $data = NULL)   //create a partial
    {
        if ( ! isset($this->partials[$view]))
        
            $this->partials[$view] = (is_object($file)) ? $file : new View($file);
        
        $this->partials[$view]->set($data);
        
        return $this->partials[$view];
    }
    
    public function __set($variable, $value)
    {
        if (is_array($value)) 
            
            $this->set($value); 
            
            else $this->set($variable, $value);
    }
  
    public function set($var, $value = NULL)  //store data for this view
    {
        if (is_array($var)) 
            
            $this->vars = array_merge($this->vars, $var); 
            
            else $this->vars[$var] = $value;
    }
 
    public function __get($variable)
    {
        return $this->fetch($variable);
    }
 
    public function fetch($key = NULL)          //returns data value(s)
    {
        return ($key) ? (isset($this->vars[$key])) ? $this->vars[$key] : NULL : $this->vars;
    }
        
    public function __toString()
    {        
        return $this->render(TRUE);
    }
    
    public function render($render = FALSE)     // create the page
    {
        if ($this->layout)
        {
            self::$ci->load->vars($this->partials);
            return self::$ci->load->view($this->layout, $this->vars, $render);
        }
        else 
        {
            ob_start();
            
            foreach($this->partials as $partial) 

                $partial->render();
                
            if ($render) return ob_get_clean();
            
            echo ob_get_clean();
        }
    }
} 
[/code]