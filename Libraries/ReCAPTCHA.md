[[Category:Libraries]]
[[Category:Libraries::reCAPTCHA]]
<h3>Description</h3>
This a CI 2.0.x implementation of the ReCAPTCHA API ([url]http://code.google.com/apis/recaptcha[/url])
Forum Discussion:[url=http://codeigniter.com/forums/viewthread/67250/]Here[/url]
<h3>Features:</h3>
 * Uses config file for saving your reCaptcha keys and theme
 * Uses an editable view for the reCaptcha form that can be inserted anywhere in your code
 * Logs errors and messages to your log files rather than to the user's screen
 * Multilingual support.  Check [url]http://code.google.com/apis/recaptcha/docs/customization.html#i18n[/url] for supported languages and codes.  English is the only language included (other language contributions welcome)
 * Uploaded needed files as a zip rather than copy/paste from the wiki
 * Download includes a sample that only requires you to include your API Keys from recaptcha.net
<h3>Download:</h3>
[[File:recaptcha_2.0.0.zip]]
<h3>Files Included</h3>
(These all go under your system/application folder)
 * [b]config/form_validation[/b] - enables you to add/edit any rules you may need to include if the reCaptcha is part of a larger form
 * [b]config/recaptcha[/b] - configuration of the reCaptcha parameters
 * [b]controllers/recaptchademo[/b] - a quick demonstration page you can use for testing
 * [b]views/recaptcha_demo[/b] - a view to help in testing
 * [b]views/recaptcha[/b] - the form snippet used to generate the reCaptcha to the user
 * [b]libraries/recaptcha[/b] - The reCaptcha library
 * [b]language/english/recaptcha_lang[/b] - language entries
<h3>Configuration</h3>
<h4>config/recaptcha</h4>
[code]$config['recaptcha'] = array(
  'public'=>'YOUR PUBLIC KEY',
  'private'=>'YOUR PRIVATE KEY',
  'RECAPTCHA_API_SERVER' =>'http://www.google.com/recaptcha/api',
  'RECAPTCHA_API_SECURE_SERVER'=>'https://www.google.com/recaptcha/api',
  'RECAPTCHA_VERIFY_SERVER' =>'www.google.com',
  'RECAPTCHA_SIGNUP_URL' => 'https://www.google.com/recaptcha/admin/create',
  'theme' => 'white'
);[/code]
<h4>controller</h4>
[code]  function index()
  {
    $this->load->library('recaptcha');
    $this->load->library('form_validation');
    $this->lang->load('recaptcha');
    $this->load->helper('form');
    
    if ($this->form_validation->run()) 
    {
      $this->load->view('recaptcha_demo',array('recaptcha'=>'Yay! You got it right!'));
    }
    else
    {
      //the desired language code string can be passed to the get_html() method
      //"en" is the default if you don't pass the parameter
      //valid codes can be found here:http://code.google.com/apis/recaptcha/docs/customization.html#i18n
      $this->load->view('recaptcha_demo',array('recaptcha'=>$this->recaptcha->get_html()));
    }
  }[/code]

Feel free to check out the other files in the library and visit the discussion to ask questions.
That's it!