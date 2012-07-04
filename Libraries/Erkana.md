[[Category:Library::Community]] | [[Category:Library::Authorization]]
[h3]Introduction[/h3]
User Authentication is something that many CodeIgniter developers face every single day - there are tons of libraries out there to help in doing this as well. In my opinion though, most of them are to bloated for my use.

My goal with this library was to create a small set of methods and helpers that would prove useful for a variety of user authentication while not hijacking the framework and forcing you to adopt the practices that library dictates.

To use the library, after installation, include the following in your controller methods (or in the constructor). The helper will be loaded automatically:

[code]$this->load->library('Erkanaauth');[/code]

The library only has one requirement - you have a table (users) with an id field. If you would like to use the role system, you’ll need a table (roles) with 2 fields (id and name). So, here’s a quick rundown of the library and it’s helper functions:

[h4]try_login($condition = array())[/h4]
This method attempts to log the user in, using an array of conditions. Upon success it will store the user’s ID in a session variable.

I have found, a great way to use this method is within the callback of a login form. Here’s an example of that right here:

[code]
function login() {
  $this->load->library('validation');
  // Validation Rules and Fields
  if ($this->validation->run()) {
    redirect('admin/index');
  } else {
    $this->load->view('admin/login');
  }
}
 
function _check_login($username) {
  $this->load->helper('security');
  $password = dohash($this->input->post('password'));
  if ($this->erkanaauth->try_login('username'=>$username, 'password'=>$password)) {
    return TRUE;
  } else {
    $this->validation->set_message('_check_login', 'Incorrect login info.');
    return FALSE;
  }
}
[/code]

[h4]try_session_login()[/h4]

This method will attempt to see if the user is currently logged in by checking if there is a session variable named user_id. If so, it will check to verify that is a valid user ID, and will return TRUE if both cases are met satisfactorily (otherwise, it will return FALSE).

This function is great for the pages within your admin area that are protected:

[code]function index() {
  if (!$this->erkanaauth->try_session_login()) {
    redirect('admin/login');
  }
}[/code]

[h4]logout()[/h4]

The simplest of all the methods - it merely logs the user out be setting their user ID session variable to FALSE. This method does not return anything (as the chance for failure is virtually impossible).

[code]
function logout() {
  $this->erkanaauth->logout();
  redirect('admin/login');
}
[/code]

[h4]getField($field = ”)[/h4]

This method is also a helper (therefore it can be used in either the controller or the view). It simply returns a field from the users table and is great for returning a username, date created, whether the user is active, etc. The example below is from a view file:

[code]
Welcome, &lt;?= getField('username'); ?&gt;!
[/code]

[h4]getRole()[/h4]

This method is also a helper (therefore it can be used in either the controller or the view). It returns the user’s role. A user’s role is defined as an integer within the role_id field of the users table, and corresponds to a name field (VARCHAR) within the roles table. The example below comes from a view:

[code]<ul id="nav">
  <li>&lt;?= anchor('admin/pages', 'Pages'); ?&gt;</li>
  &lt;? if (getRole() == 'admin') { ?&gt;
    <li>&lt;?= anchor('admin/users', 'Users'); ?&gt;</li>
  &lt;? } ?&gt;
</ul>[/code]

Once again, this library requires a table named users with an ID field - any other information is yours to define (may I recommend a username, email, password, and created_on field)? If you would like to use the getRole() method/helper, you will need a table named roles with id and name fields (you can use the following SQL query):

[code]CREATE TABLE `roles` (
  `id` smallint(5) UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` varchar(10) collate latin1_general_ci NOT NULL,
  PRIMARY KEY  (`id`),
  UNIQUE KEY `name` (`name`)
);[/code]

[h3]Download[/h3]

The library can be downloaded [url=http://www.michaelwales.com/wp-content/uploads/2007/10/erkanaauth.zip]Here[/url] and should be extracted into your \system\ directory within CodeIgniter. This archive contains the following:

[h3]Download Mirror[/h3]
Since the original source of the file says not found i decided to mirroring the file.The file can be found [url=http://codeigniter.com/wiki/File:erkanaauth.zip/]Here[/url]