I have been toying around for weeks on the best solution on how to check for session data before allowing the user to access admin sections of their website.

Today I played around with creating a helper function that will do just that.

Helper File &#40;session_helper.php&#41;
[code]
&lt;?php
    function check_sessions() {
        $ci=& get_instance();
        if($ci->session->userdata('username')) {
            return true;
        } else {
            redirect('/');
        }
    }
?&gt;
[/code]

Controller (admin_panel.php)
[code]
&lt;?php
    Class Admin_panel extends Controller {
        function Admin_panel() {
            parent::Controller();
            //check to make sure username is set in session
            check_sessions();
        }
        
        function index() {
            $this->load->view('admin_panel_view');
        }
    }

?&gt;
[/code]

Take note that I am auto loading my helper file in autoload.php

Hope this helps!