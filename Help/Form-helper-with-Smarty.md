[[Category:Help::TipsAndTricks]]

If you use Smarty as your template engine in CodeIgniter you may find this useful for generating form tags.

Usage:

Regular form

[code]
{form url='module/function'}

    &lt;input type="submit" /&gt;

{form}
[/code]

Upload Form

[code]
{form url='module/function' type='upload'}

    &lt;input type="submit" /&gt;

{form}
[/code]

Note:

if you use {form} without the url parameter this will close the form.


Installation
Create a file "function.form.php" in Smarty-x.y.z/libs/plugins where x.y.z are the version number of Smarty.
 
[code]
&lt;?php
// src: http://codeigniter.com/wiki/Use_URL_helper_from_Smarty/
/* In your template file use {base_url} to output the root url of your site (e.g. http://fest.servehttp.com/)
{site_url url="controller/function"} produces something like this http://fest.servehttp.com/index.php/controller/function
*/

function smarty_function_form($params, &$smarty)
{
    //check if the needed function exists
    //otherwise try to load it
    if (!function_exists('form_open')) {
        //return error message in case we can't get CI instance
        if (!function_exists('get_instance')) return "Can't get CI instance";
        $CI= &get;_instance();
        $CI->load->helper('form');
    }
    
    if (isset($params['url']) && $params['type'] == 'upload') {
        return form_open_multipart($params['url']);
    } elseif (isset($params['url'])) {
        return form_open($params['url']);
    } else {
        return form_close();
    }
}
?&gt;
[/code]