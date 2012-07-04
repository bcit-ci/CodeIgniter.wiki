[[Category:Core::Profiler]]

Custom profiler, similar in function to Kohana profiler, overdiv on top and hidden, activated by mouse click.

Uses jQuery, 
Hope can be a base to make a better visual profiler.


[code]
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

class MY_Profiler extends CI_Profiler
{
    function MY_profiler()
    {
        parent::CI_Profiler();
    }

    function run()
    {

// START JQueryLoad        
// Remove if you load Jquery else where 
            $output = <<<ENDJS
[removed][removed]
ENDJS;
// End JQueryLoad
            $i_currentDIV = rand(10,99).substr(md5($_SERVER["REQUEST_URI"]),0,6);
            $output .= "<div id='debugTrace".$i_currentDIV."' style='position:absolute;top:0px;left:0px;width:100%;background-color:silver;color:red;z-index:9999;'>";
            $output .= "<table border='0' width='98%'>";
            $output .= "<tr>";
            $output .= "<td><a href='[removed];'> Codeigniter Profiler </a></td>";
            $output .= "</tr>";
            $output .= "<tr>";
            $output .= "<td>";
            $output .= "<div id='codeigniter_profiler' style='position:relative;top:0px;padding:10px;width:100%;text-align:left;background-color:#fff;border:1px solid silver;z-index:9999;display:none;color:#fff;font-size: 0.7em;'>";
            $output .= $this->_compile_uri_string();
            $output .= $this->_compile_controller_info();
            $output .= $this->_compile_memory_usage();
            $output .= $this->_compile_benchmarks();
            $output .= $this->_compile_get();
            $output .= $this->_compile_post();
            $output .= $this->_compile_queries();
            $output .= "</td>";
            $output .= "</tr>";
            $output .= "</table>";
            $output .= '</div>';
            $output .= '</div>';
            return $output;
    }
}
[/code]