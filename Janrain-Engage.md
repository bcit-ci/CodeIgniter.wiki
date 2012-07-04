Janrain Engage (RPX) is a OpenID based login system for websites ([url]http://www.janrain.com/products/engage[/url]).  I have created a CodeIgniter Library for Engage logins (including the mapping functions, which are only available to plus members).  It is based on the example code from RPX ([url]https://rpxnow.com/examples/RPX.php[/url]) and the OpenIDRpx Library ([url]http://codeigniter.com/wiki/OpenIDRpx/[/url]).

This library requires PHP 5, JSON, and cURL to function.  [s]It also requires that Query Strings are enabled as Engage passes the token to your token url via query strings.[/s]  For this library to work with Codeigniter, you should set the token to be sent to you via POST in the settings on the Janrain site.

This library is very easy to use.  Here is a basic Engage controller (which is used as the token URL).

[code]
class Engage_login extends Controller{
    function __construct(){
        parent::__construct();
        $this->load->library('engage');
    }
    
    function index(){
        // Check for token
        if(!$this->input->post('token')){
            //NO TOKEN GIVEN!
        }
        
        // Send token to RPX Library
        $this->engage->token($this->input->post('token'));
        // auth_info API Call
        $response = $this->engage->authinfo();
        
        // Print out user info (just as an example)
        print_r($response);
    }
}
[/code]

Basically, the token is passed to the library, then the authinfo method is called.  That method returns the user's info (as per the Engage API).  After that it's up to you.  In my example the user's profile is saved in flashdata then the page redirects to the users page.

The library also contains functions to add Engage login to your site.  The function embed() will print the HTML for an iframe, and the functions script() and popup() will print the HTML for the JS file and the RPX popup link.

[b]Library Download: [[File:JanrainEngage.zip]][/b]