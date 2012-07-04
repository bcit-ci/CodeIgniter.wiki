[h3]Wiki Categories[/h3]
[[Category:Contributions::Applications::captcha]]
[[Category:Tutorials::captcha]]


<a href="http://www.okadadesign.no/blog/?p=276">In the previous post</a> I wrote a basic method how to use captcha plug-in with Codeigniter.
Today I am going to write a simple but practical newsletter subsciption page using captcha. 
We will use CI's form_validation class.

<h3>ci_captcha</h3>
Please read the previous post to customize it.
You need to create a folder called captcha as the same level as system.

<h3>Database</h3>
We need two tables, captcha and subscribers.
<code>

CREATE TABLE IF NOT EXISTS `captcha` (
  `captcha_id` bigint(13) unsigned NOT NULL AUTO_INCREMENT,
  `captcha_time` int(10) unsigned NOT NULL,
  `ip_address` varchar(16) NOT NULL DEFAULT '0',
  `word` varchar(20) NOT NULL,
  PRIMARY KEY (`captcha_id`),
  KEY `word` (`word`)
) ENGINE=MyISAM  DEFAULT CHARSET=latin1 AUTO_INCREMENT=20 ;

CREATE TABLE IF NOT EXISTS `subscribers` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=latin1 AUTO_INCREMENT=30 ;

</code>

<h3>Config</h3>
config/autoload.php
<code>
$autoload['libraries'] = array('database', 'session');

$autoload['helper'] = array('url');
</code>
You can autoload library(form_validation) here as well.

<h3>Model</h3>
The code is from a Codeigniter book Professional CodeIgniter by Thomas Myer.

models/msubscribers.php
<code>
&lt;?php

class MSubscribers extends Model{

    function MSubscribers(){
        parent::Model();
    }

function getSubscriber($id){
    $this->db->where('id',id_clean($id));
    $this->db->limit(1);
    $Q = $this->db->getwhere('subscribers');
    if ($Q->num_rows() > 0){
      $data = $Q->row_array();
    }

    $Q->free_result();    
    return $data;    
 }
    
 function getAllSubscribers(){
     $data = array();
     $Q = $this->db->get('subscribers');
     if ($Q->num_rows() > 0){
       foreach ($Q->result_array() as $row){
         $data[] = $row;
       }
    }
    $Q->free_result();  
    return $data; 
 }
 
 
 function createSubscriber(){
    $this->db->where('email', $_POST['email']);
    $this->db->from('subscribers');
    $ct = $this->db->count_all_results();

    if ($ct == 0){
        $data = array( 
            'name' => db_clean($_POST['name']),
            'email' => db_clean($_POST['email'])    
        );

        $this->db->insert('subscribers', $data);     
     }
 }
 
 
 function updateSubscriber(){
    $data = array( 
        'name' => db_clean($_POST['name']),
        'email' => db_clean($_POST['email'])
    
    );

     $this->db->where('id', id_clean($_POST['id']));
    $this->db->update('subscribers', $data);    
 
 }
 
 function removeSubscriber($id){
     $this->db->where('id', id_clean($id));
    $this->db->delete('subscribers');
    
 } 

}//end class
?&gt;

</code>

<h3>Controller</h3>
controllers/welcome.php
<code>
&lt;?php
class Welcome extends Controller {
  function  __construct(){
    parent::Controller();
    $this->load->model('MSubscribers');
    $this->load->helper(array('form', 'url'));
    $this->load->library('form_validation');
    session_start();
    $this->output->enable_profiler(FALSE);
  }

  function index(){
    
        $captcha_result = '';
    $data['cap_img'] = $this -> _make_captcha();
    $this->load->view('subscribe', $data);
  }
  
  function subscribe(){
    /**
     * form_validation
     */
    $this->form_validation->set_rules('name', 'Name', 'required');
    $this->form_validation->set_rules('email', 'Email',  'required|valid_email');
    $this->form_validation->set_rules('captcha', 'Captcha', 'required');
    if ( $this -> _check_capthca() ) {
        if ($this->form_validation->run() == FALSE)
        {
            $this->session->set_flashdata('subscribe_msg', 'All fields are required . Please try again!');
            redirect('welcome/index');
        }
        else
        {
            $this->MSubscribers->createSubscriber();
            $this->session->set_flashdata('subscribe_msg', 'Thanks for subscribing!');
            redirect('welcome/index','refresh');
        }
      }else {
        $this->session->set_flashdata('subscribe_msg', 'Enter captcha . Please try again!');
    redirect('welcome/index');
      }    
  }
  /**
   * For captcha
   *
   */
   function _make_captcha()
  {
    $this -> load -> plugin( 'captcha' );
    $vals = array(
      'img_path' => './captcha/', // PATH for captcha ( *Must mkdir (htdocs)/captcha )
      'img_url' => 'captcha/', // URL for captcha img
      'img_width' => 200, // width
      'img_height' => 60, // height
      // 'font_path'     => '../system/fonts/2.ttf',
      'expiration' => 7200 , 
      ); 
    // Create captcha
    $cap = create_captcha( $vals ); 
    // Write to DB
    if ( $cap ) {
      $data = array(
        'captcha_id' => '',
        'captcha_time' => $cap['time'],
        'ip_address' => $this -> input -> ip_address(),
        'word' => $cap['word'] , 
        );
      $query = $this -> db -> insert_string( 'captcha', $data );
      $this -> db -> query( $query );
    }else {
      return "Umm captcha not work" ;
    }
    return $cap['image'] ;
  }

  function _check_capthca()
  { 
    // Delete old data ( 2hours)
    $expiration = time()-7200 ;
    $sql = " DELETE FROM captcha WHERE captcha_time < ? ";
    $binds = array($expiration);
    $query = $this->db->query($sql, $binds);
    
    //checking input
    $sql = "SELECT COUNT(*) AS count FROM captcha WHERE word = ? AND ip_address = ? AND captcha_time > ?";
    $binds = array($_POST['captcha'], $this->input->ip_address(), $expiration);
    $query = $this->db->query($sql, $binds);
    $row = $query->row();

  if ( $row -> count > 0 )
    {
      return true;
    }
    return false;

  }
  
  /**
   * End of captcha
   */
}//end controller class

?&gt;
</code>


<h3>View</h3>

views/subscribe.php

<code>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
        "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
&lt;html &gt;
&lt;head&gt;
  &lt;meta http-equiv="content-type" content="text/html; charset=utf-8" /&gt;
  &lt;title&gt;Using captcha with Codeigniter&lt;/title&gt;
  &lt;base href="&lt;?=base_url();?&gt;"&gt;
  &lt;/head&gt;
&lt;body&gt;
<div id='main'>

&lt;?php
if ($this->session->flashdata('subscribe_msg')){
    echo "<div class='message'>";
    echo $this->session->flashdata('subscribe_msg');
    echo "</div>";
}
?&gt;
&lt;?php echo form_open("welcome/subscribe"); ?&gt;
&lt;?php echo form_fieldset('Subscribe To Our Newsletter'); ?&gt;
<h5>Name</h5>
&lt;input type="text" name="name" id="name" value="&lt;?php echo set_value('name'); ?&gt;" size="40" /&gt;

<h5>Email</h5>
&lt;input type="text" name="email" id="email" value="&lt;?php echo set_value('email'); ?&gt;" size="40" /&gt;

<h5>Are you human?</h5>
&lt;?php echo "<p>$cap_img</p>" ;?&gt;

&lt;input type="text" name="captcha" value="" size="40" /&gt;

<div>&lt;input type="submit" value="Subscribe" /&gt;&lt;/div>
&lt;?php echo form_fieldset_close(); ?&gt;
&lt;/form&gt;
</div>
&lt;/body&gt;
&lt;/html&gt;
</code>
<a href="http://www.okadadesign.no/blog/?p=384">http://www.okadadesign.no/blog/?p=384</a>
<img src="http://www.okadadesign.no/blog/wp-content/uploads/2009/11/newsletter1.jpg" alt="newsletter1" title="newsletter1" width="314" height="403" class="alignleft size-full wp-image-389" />