[[Category:Core]] | [[Category:Core::Community]] | [[Category:Core::Language]] | [[Category:Core::URL]]

This language class extension allows you to automatically prefix all site urls with a language abbreviation that is pre-defined in your config file or from a link and automatically load the corresponding language translation file, the route will then be corrected by the route regex for everything to work as normal. 
 
Somewhere in the site you can provide the user with links allowing them to change their desired language name. http://domain.tld/[color=red][b]en[/b][/color]/controller/method, http://domain.tld/[color=red][b]es[/b][/color]/controller/method, http://domain.tld/[color=red][b]de[/b][/color]/controller/method
 
[b]application/config/routes.php[/b]
[code]//route example: http://domain.tld/en/controller => http://domain.tld/controller
$route['(\w{2})/(.*)'] = '$2';
$route['(\w{2})'] = $route['default_controller'];[/code]

[b]application/config/config.php[/b]
[code]
/*
|--------------------------------------------------------------------------
| Default Language
|--------------------------------------------------------------------------
|
| This determines which set of language files should be used. Make sure
| there is an available translation if you intend to use something other
| than english.
|
*/
$config['language'] = "spanish";

/* default language abbreviation */
$config['language_abbr'] = "es";

/* set available language abbreviations */
$config['lang_uri_abbr'] = array("es" => "spanish", "en" => "english", "ja" => "japanese");

/* ignore this language abbreviation */
$config['lang_ignore'] = "es";

/* redirect on invalid language abbreviation */
$config['lang_redirect_url'] = "es/error_404";
[/code]

[b]application/core/MY_Lang.php[/b]
I have been updating the URI Language Identifier class so you might like to try this before I commit to the wiki:
[code]
&lt;?php (defined('BASEPATH')) OR exit('No direct script access allowed');

/**
* Language Identifier
* 
* Adds a language identifier prefix to all site_url links
* 
* @copyright     Copyright (c) 2011 Wiredesignz
* @version     0.25
* 
* Permission is hereby granted, free of charge, to any person obtaining a copy
* of this software and associated documentation files (the "Software"), to deal
* in the Software without restriction, including without limitation the rights
* to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
* copies of the Software, and to permit persons to whom the Software is
* furnished to do so, subject to the following conditions:
* 
* The above copyright notice and this permission notice shall be included in
* all copies or substantial portions of the Software.
* 
* THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
* IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
* FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
* AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
* LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
* OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
* THE SOFTWARE.
*/
class MY_Lang extends CI_Lang
{
    function __construct() {
        
        global $URI, $CFG;
        
        $index_page    = $CFG->item('index_page');
        $lang_ignore   = $CFG->item('lang_ignore');
        $default_abbr  = $CFG->item('language_abbr');
        $lang_uri_abbr = $CFG->item('lang_uri_abbr');
 
        /* get the lang_abbreviation from uri and check validity */
        if ($lang_abbr = $URI->segment(1) AND isset($lang_uri_abbr[$lang_abbr])) {

           /* reset uri segments and uri string */
           $URI->_reindex_segments(array_shift($URI->segments));
           $URI->uri_string = str_replace(array("/$lang_abbr/", "/$lang_abbr"), '/', $URI->uri_string);
            
           /* set config language values to match the user language */
           $CFG->set_item('language', $lang_uri_abbr[$lang_abbr]);
           $CFG->set_item('language_abbr', $lang_abbr);
            
           /* check for abbreviation to be ignored */
           if ($lang_abbr != $lang_ignore) {
           
                /* check and set the user uri identifier */
                $index_page .= empty($index_page) ? $lang_abbr : "/$lang_abbr";
                
                /* reset the index_page value */
                $CFG->set_item('index_page', $index_page);
           }            
        
        /* if uri segment has content */
        } elseif ($lang_abbr) {
            
            /* check for abbreviation to be ignored */   
            if ($default_abbr != $lang_ignore) {
                
                /* check and set the uri identifier to the default value */    
                $index_page .= empty($index_page) ? $default_abbr : "/$default_abbr";
                
                /* redirect */
                header('Location: '.$CFG->item('base_url').$index_page.$URI->uri_string);
            }
            
            /* if the uri abbreviation length matches */
            if (strlen($lang_abbr) == 2) {
                
                /* then the uri abbreviation must be invalid */
                header('Location: '.$CFG->item('lang_redirect_url'));
            }
        }
        
        log_message('debug', "MX_Language_Identifier Class Initialized");
    }
}

/* translate helper */
function t($line) {
    global $CI;
    return ($t = $CI->lang->line($line)) ? $t : $line;
}
[/code]

[h3]Notes[/h3]
[b]Updated URI Language Identifier will not load a default language file for the selected language.[/b]
 
Added translation helper t() to the library.
 
Use the $config['language'] value or $config['lang_abbr'] to determine the active language when loading your application or module.

[h3]Extending url helper to display links to content in another language[/h3] 
If you want to display links to another languages for your content, you can extend url helper.
Add to the config file a few lines like this:
[code]//language descriptions
$config['lang_desc']=array("es"=>"Versión en español",
                           "en" => "English version",
                           "gl" => "Versión en galego");[/code]

Place this file in your application

[code]
<div id="alternative_languages">
&lt;?php echo alt_site_url();?&gt;
</div> 
[/code]
Now suppose that your default language is english and you are visiting, by example, the spanish version of your web http://example.com/es/mycontroller/myfunction/.  This is what you will obtain:
[code]<div id="alternative_languages">
<a href="http://example.com/mycontroller/myfunction/">English version</a><br />
<a href="http://example.com/gl/mycontroller/myfunction/">Versión en galego</a><br />
</div>[/code]


if you want to display images or text you can add to the config file
[code]//language use images
$config['lang_useimg'] = true; //or false to use only text
[/code]

[b]MY_url_helper.php[/b]
[code]&lt;?php  if (!defined('BASEPATH')) exit('No direct script access allowed');
/**
* Alternative languages helper
*
* Returns a string with links to the content in alternative languages
*
* version 0.2
* @author Luis <luis@piezas.org.es>
* @modified by Ionut <contact@quasiperfect.eu>
*/

function alt_site_url($uri = '')
{
    $CI =& get_instance();
    $actual_lang=$CI->uri->segment(1);
    $languages=$CI->config->item('lang_desc');
    $languages_useimg=$CI->config->item('lang_useimg');
    $ignore_lang=$CI->config->item('lang_ignore');
    if (empty($actual_lang))
    {
        $uri=$ignore_lang.$CI->uri->uri_string();
        $actual_lang=$ignore_lang;
    }
    else
    {
        if (!array_key_exists($actual_lang,$languages))
        {
            $uri=$ignore_lang.$CI->uri->uri_string();
            $actual_lang=$ignore_lang;
        }
        else
        {
            $uri=$CI->uri->uri_string();
            $uri=substr_replace($uri,'',0,1);
        }
    }
    $alt_url='<ul>';
    //i use ul because for me formating a list from css is easy
    foreach ($languages as $lang=>$lang_desc)
    {
         if ($actual_lang!=$lang)
         {
            $alt_url.='<li><a href="'.config_item('base_url');
            if ($lang==$ignore_lang)
            {
                $new_uri=ereg_replace('^'.$actual_lang,'',$uri);
                $new_uri=substr_replace($new_uri,'',0,1);
            }
            else
            {
                $new_uri=ereg_replace('^'.$actual_lang,$lang,$uri);
            }
            $alt_url.=$new_uri.'">';
            if ($languages_useimg){
                //change the path on u'r needs
                //in images u need to have for example en.gif and so on for every   
                //language u use
                //the language description will be used as alternative
                $alt_url.= '<img src="'.base_url().'images/'.$lang.'.gif" alt="'.$lang_desc.'"></a></li>';
            }
            else
            {
                $alt_url.= $lang_desc.'</a></li>';
            }
         }
    }
    $alt_url.='</ul>';
    return $alt_url;
}
?&gt;[/code]