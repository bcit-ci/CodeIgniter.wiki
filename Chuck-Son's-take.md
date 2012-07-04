Using Hooks for headers and footers is much more flexible than using a master template.  A master template requires you to pass all possible rendered view outputs to its "contents" argument, while Hooks will simply sandwiches any and all possible views between appending the footer.  Hooks are particularly helpful when modifying a library such as "Tank Auth" that has 5+ views you'd otherwise have to individually pass as an argument to your master template.

<h3>Example:</h2>

<b>./config/hooks.php:</b>

$hook['post_controller'] = array(
                                'class'    => 'Template',
                                'function' => 'footer',
                                'filename' => 'template.php',
                                'filepath' => 'hooks'
                                );

<b>post_controller hook file:</b>

class Template extends Controller {
        function Template() {
                parent::Controller();
        }

        function footer() {
                $this->load->view('footer_view');
        }
}