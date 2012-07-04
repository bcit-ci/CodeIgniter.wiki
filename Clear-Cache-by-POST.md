If you want use form->open() without setting the action while still caching the page, this modification will be sure to clear the page's cache once any form values are submitted.  Useful for global login forms, especially in conjunction with [url=http://codeigniter.com/wiki/Slightly_better_caching/]Slightly Better Caching[/url]

[size=4]Output Modification[/size]

[code]
&lt;?php  if (!defined('BASEPATH')) exit('No direct script access allowed');

/**
 * For caching global logins
 *
 * Responsible for sending final output to browser
 *
 * @package        CodeIgniter
 * @subpackage        Libraries
 * @author        Bradford Mar
 * @adapted-from    nmweb(http://codeigniter.com/forums/viewthread/62951/)
 */
class MY_Output extends CI_Output {
    
    /**
     * Update/serve a cached file
     *
     * @access    public
     * @return    void
     */    
    function _display_cache(&$CFG, &$RTR)
    {
        if ($_POST != NULL)
        {
            $this->clear_page_cache();
        }

        $cacheuri = $this->get_cache_URI();
        $uri = $cacheuri[1];
        $cache_path = $cacheuri[0];
        $filepath = $cache_path.md5($uri);
        
        if ( ! @file_exists($filepath))
        {
            return FALSE;
        }
    
        if ( ! $fp = @fopen&#40;$filepath, 'rb'&#41;)
        {
            return FALSE;
        }
            
        flock($fp, LOCK_SH);
        
        $cache = '';
        if (filesize($filepath) > 0)
        {
            $cache = fread($fp, filesize($filepath));
        }
    
        flock($fp, LOCK_UN);
        fclose($fp);
                    
        // Strip out the embedded timestamp        
        if ( ! preg_match("/(\d+TS---&gt;)/", $cache, $match))
        {
            return FALSE;
        }
        
        // Has the file expired? If so we'll delete it.
        if (time() >= trim(str_replace('TS---&gt;', '', $match['1'])))
        {         
            @unlink&#40;$filepath&#41;;
            log_message('debug', "Cache file has expired. File deleted");
            return FALSE;
        }

        // Display the cache
        $this->_display(str_replace($match['0'], '', $cache));
        log_message('debug', "Cache file is current. Sending it to browser.");        
        return TRUE;
    }


}
// END MY_Output Class

/* End of file MY_Output.php */
/* Location: ./system/application/libraries/MY_Output.php */
[/code]