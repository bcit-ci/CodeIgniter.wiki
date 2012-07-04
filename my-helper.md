[h3]useful php funciton helpers.[/h3]

[code]
&lt;?php
if (! function_exists('load_js')) {
    function load_js($js='') {
        if (empty($js)) {
            return;
        }
        $CI =& get_instance();
        $content = '';
        if (is_array($js)) {
            foreach ($js as $i) {
                $content .= '&lt;script type="text/javascript" src="'.$CI->config->site_url('/scripts/'.$i).'"&gt;&lt;/script&gt;'."\n";
            }
        } else {
            $content = '&lt;script type="text/javascript" src="'.$CI->config->site_url('/scripts/'.$js).'"&gt;&lt;/script&gt;'."\n";
        }
        unset($CI);
        return $content;
    }
}

if (! function_exists('load_css')) {
    function load_css($css='', $media='all') {
        if (empty($css)) {
            return;
        }
        $CI =& get_instance();
        $content = '';
        if (is_array($css)) {
            foreach ($css as $i) {
                $content .= '&lt;link type="text/css" rel="stylesheet" href="'.$CI-&gt;config->site_url('/styles/'.$i).'" media="'.$media.'" />'."\n";
            }
        } else {
            $content = '&lt;link type="text/css" rel="stylesheet" href="'.$CI-&gt;config->site_url('/styles/'.$css).'" media="'.$media.'" />'."\n";
        }
        unset($CI);
        return $content;
    }
}
?&gt;
[/code]