[h3]Wiki Categories[/h3]
[[Category:Contributions::Applications::captcha]]
[h3]Full Article[/h3]
<a href="http://www.okadadesign.no/blog/?p=276">http://www.okadadesign.no/blog/?p=276</a>
[h3]Introduction[/h3]
I have read a note in Codeigniter captcha_pi.php. You can find this file in system/plugins. 
However this does not explain well. This post hopefully explains how to use this plugin. And I will show a bit different way in the next post.
<br />
I found the following two articles are very helpful and credits should go to them. 
<br />
<a href="http://d.hatena.ne.jp/dix3/20080925">http://d.hatena.ne.jp/dix3/20080925</a> and <a href="http://www.blog.valenticabd.com/2008/05/23/captcha-plugin-in-codeigniter.html">http://www.blog.valenticabd.com/2008/05/23/captcha-plugin-in-codeigniter.html</a>
<br />
The first one is in Japanese. But don't be disappointed with it. You can find the controll code and view code at the end of the blog. These two have English notes as well.
<br />
The first step is following what a note in captcha_pi.php is telling.
<br />
<h3>Environment</h3>
<br />
I am using XAMPP for my development. 
I freshly installed a codeigniter1.7.2 in hdocs and renamed as ci_captcha.
I have not added any .htaccess or moving application out of system folder.
<br />
<h3>Preparation</h3>
<br />
<h4>captcha folder</h4>
<br />
You need to create a folder called captcha. I created it in the same level as system folder.
ci_captcha/captcha
When you create captcha images, this is the place where all the images are saved.
<br />
<h4>Database</h4>
<br />
I used Phpmyadmin to create a database called ci_captcha. 
Enter this sql.
<br />
<code>
CREATE TABLE captcha (
captcha_id bigint(13) unsigned NOT NULL auto_increment,
captcha_time int(10) unsigned NOT NULL,
ip_address varchar(16) default '0' NOT NULL,
word varchar(20) NOT NULL,
PRIMARY KEY `captcha_id` (`captcha_id`),
KEY `word` (`word`)
      );
</code>
<br />

And you need to open system/application/config/database.php and modify it.
<br />
<code>
...
$db['default']['hostname'] = "localhost";
$db['default']['username'] = "root1";
$db['default']['password'] = "root";
$db['default']['database'] = "ci_captcha";
$db['default']['dbdriver'] = "mysql";
...
</code>
<br />
<h4>Autoload.php</h4>
<br />
Open system/application/config/autoload.php and change the line 44.
<br />
<code>$autoload['libraries'] = array('database');</code>
<br />
<h4>Config.php</h4>
<br />
Open system/application/config/config.php and change the line 14.
<br />
<code>$config['base_url']    = "http://127.0.0.1/ci_captcha/";</code>
<br />
<br />
<h4>Modifying captcha_pi.php</h4>

Now open system/plugin/captcha_pi.php

By default, Captcha plugin generates 8 words in length. But if you want to change this length, in line 156 of "captcha_pi.php" there was
<br />
<code>
$defaults = array('word' => '', 'img_path' => '',
                 'img_url' => '', 'img_width' => '150',
                 'img_height' => '30', 'font_path' => '',
                 'expiration' => 7200);
</code>
<br />
I change to three words for my example.
<br /> 
<code>
$defaults = array('word' => '', 'word_length' => 3,
                 'img_path' => '', 'img_url' => '',
                 'img_width' => '150', 'img_height' => '30',
                 'font_path' => '', 'expiration' => 7200);
</code>
<br />
Next, in line 226, there was
<br />
<code>
for ($i = 0; $i < 8; $i++)
</code>
which I changed to 
<code>
for ($i = 0; $i < $word_length; $i++)
</code>
<br />
You need to change both line in order to work it properly.

<h3>Controller</h3>
You create a file htdocs/ci_captcha/system/application/controller/myexample_captcha.php
<br />
<code>
&lt;?php if ( !defined( 'BASEPATH' ) ) exit( 'No direct script access allowed' );

class Myexample_captcha extends Controller {
  function Myexample_captcha()
  {
    parent :: Controller();
  }
  function index()
  {
    $captcha_result = '';
    $data["cap_img"] = $this -> _make_captcha();
    if ( $this -> input -> post( 'submit' ) ) {
      if ( $this -> _check_capthca() ) {
        $captcha_result = 'GOOD';
      }else {
        $captcha_result = 'BAD';
      }
    }
    $data["cap_msg"] = $captcha_result;
    $this -> load -> view( 'testcaptcha_view', $data );
  }
  function _make_captcha()
  {
    $this -> load -> plugin( 'captcha' );
    $vals = array(
      'img_path' => './captcha/', // PATH for captcha ( *Must mkdir (htdocs)/captcha )
      'img_url' => 'http://127.0.0.1/ci_captcha/captcha/', // URL for captcha img
      'img_width' => 200, // width
      'img_height' => 60, // height
      // 'font_path'     => '../system/fonts/2.ttf',
      // 'expiration' => 7200 , 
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

}//endofclass
/**
 * End of file example_captcha.php
 */
/**
 * Location: ./application/controllers/example_captcha.php
 */

?&gt;
</code>

<h4>View</h4>

Create a file htdocs/ci_captcha/system/application/view/testcapcha_view.php

<code>
&lt;html&gt;
&lt;head&gt;&lt;/head&gt;
&lt;body&gt;
&lt;h2&gt;Captcha Test&lt;/h2&gt;
&lt;form method="post"&gt;
&lt;?php echo $cap_img ;?&gt;
&lt;p&gt;&lt;?php echo $cap_msg ;?&gt;&lt;/p&gt;
&lt;input type="text" name="captcha" value="" /&gt;
&lt;input type="submit" name="submit" value="Submit"&gt;
&lt;/form&gt;
&lt;/body&gt;
&lt;/html&gt;
</code>

<h4>Test drive</h4>
Now visit http://127.0.0.1/ci_captcha/index.php/myexample_captcha to see your captcha.
<img src="http://www.okadadesign.no/blog/wp-content/uploads/2009/10/captcha2.gif" alt="captcha" title="captcha" width="258" height="168" class="alignleft size-full wp-image-293" />