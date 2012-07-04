A simple security system.  It pulls the information from the a database table, which is configurable and only saves minimal information to the session.  It makes use of the standard session library, but can be used with the Native_session library.  I use the Sentry class in conjunction with the Filter system.

I would recommend installing the Sentry system to the system\libraries folder so that is is available across applications.  The init script can handle the sentry system being in either the application or system libraries folder.  I would also recommend setting the Sentry system as an autoloaded core library.

If installing the Sentry system to the system\libraries folder and using Native_session library, I'd recommend installing the Native_session library to the system\libaries folder. I would also recommend setting the Native_session system as an autoloaded core library.

The Sentry library class.
[code]
&lt;?php if (!defined('SYSTEMPATH')) exit('No direct script access allowed');
/**
 * Code Igniter
 *
 * An open source application development framework for PHP 4.3.2 or newer
 *
 * @package     CodeIgniter
 * @author      Rick Ellis
 * @copyright   Copyright (c) 2006, pMachine, Inc.
 * @license     http://www.codeignitor.com/user_guide/license.html
 * @link        http://www.codeigniter.com
 * @since       Version 1.0
 * @filesource
 */

// ------------------------------------------------------------------------

/**
 * Sentry Class
 *
 * Security handler that provides functionality to handle logins and logout
 * requests.  It also can verify the logged in status of a user and permissions.
 *
 * The class requires the use of the Filter and NativeSession libraries.  It
 * It is recommend that the Sentry library be placed in the system\libraries folder 
 * and the init files be placed in the system\init folder.  The Sentry library
 * should be auto loaded in the core classes section of the autoloader.
 *
 * @package     CodeIgniter
 * @subpackage  Libraries
 * @category    Security
 * @author      Chris Schletter
 *
 */

class Sentry
{
    function Sentry()
    {
        $this->obj =& get_instance();
    }

    //
    // Checks to see if a user has an explicit permission.  
    // Returns true if sentry system is not activated.
    // Returns the true if the permission is granted, otherwise false.
    //
    function hasPermission($permission_id)
    {
        if (!$this->obj->config->item('sentry'))
            return true;

        // Stub function.
        return true;
    }

    //
    // Checks to see if a user is an administrator.  
    // Returns true if sentry system is not activated.
    // Returns true if admin, otherwise false.
    //
    function isAdmin()
    {
        if (!$this->obj->config->item('sentry'))
            return true;

        // Stub function.
        return true;
    }

    //
    // Checks to see if a user is logged in.  
    // Returns true if sentry system is not activated.
    // Returns the user_id if valid, otherwise false.
    //
    function isValidUser()
    {
        if (!$this->obj->config->item('sentry'))
            return true;

        if ($this->obj->session)
        {
            $user_id = $this->obj->session->userdata('user_id');
            if ($user_id != false)
                return $user_id;
        }

        return false;
    }
    
    //
    // Performs the login procedure.
    //
    function login()
    {
        if (!$this->obj->config->item('sentry'))
            return;

        if ($this->obj->session)
        {
            $this->obj->load->library('security');

            $username = $this->obj->input->post($this->obj->config->item('sentry_user_name_field'), TRUE);
            $password = $this->obj->input->post($this->obj->config->item('sentry_user_password_field'));

            if (($username != false) && ($password != false))
            {
                $password = $this->obj->security->hash($password, 'md5');
                die("password=[".$password."]");

                //Use the input username and password and check against 'users' table
                $this->obj->db->where($this->obj->config->item('sentry_user_name_field'), $username);
                $this->obj->db->where($this->obj->config->item('sentry_user_password_field'), $password);
                $query = $this->obj->db->get($this->obj->config->item('sentry_user_table_name'));

                if ($query->num_rows() > 0)
                {
                    $row = $query->row();
                    $user_id = $row->id;

                    $credentials = array('user_id' => $user_id);
                    $this->obj->session->set_userdata($credentials);

                    $this->obj->db->set('last_visit', date ("Y-m-d H:i:s"));
                    $this->obj->db->where($this->obj->config->item('sentry_user_id_field'), $user_id);
                    $this->obj->db->update($this->obj->config->item('sentry_user_table_name'));

                    redirect($this->obj->config->item('sentry_default_location'), 'location'); //On success redirect user to default page
                }
            }
        }

        //On error send user back to login page, and add error message
        redirect($this->obj->config->item('sentry_fail_location'), 'location');
    }

    //
    // Performs the logout procedure.
    //
    function logout()
    {
        if (!$this->obj->config->item('sentry'))
            return;

        if ($this->obj->session)
        {
            $user_id = $this->obj->session->userdata('user_id');
            if ($user_id != false)
                $this->obj->session->unset_userdata('user_id');
        }

        redirect($this->obj->config->item('sentry_logout_location'), 'location');
    }
}

?&gt;
[/code]

The Sentry installation script.
[code]
&lt;?php if (!defined('SYSTEMPATH')) exit('No direct script access allowed');
/**
 * Code Igniter
 *
 * An open source application development framework for PHP 4.3.2 or newer
 *
 * @package        CodeIgniter
 * @author        Rick Ellis
 * @copyright    Copyright (c) 2006, pMachine, Inc.
 * @license        http://www.codeignitor.com/user_guide/license.html
 * @link        http://www.codeigniter.com
 * @since        Version 1.0
 * @filesource
 */

// ------------------------------------------------------------------------

/**
 * Loads and instantiates sentry class and loads the configuration.
 *
 * It is recommend to place the file in the system\init folder and the Sentry
 * class in the system\library folder.  The file can also reside in the
 * application\init folder.
 *
 * Configuration script should be placed in the application\config folder.
 *
 * @package        CodeIgniter
 * @subpackage    Libraries
 * @category    Security
 * @author        Chris Schletter
 * @link        http://www.codeigniter.com/user_guide/libraries/sessions.html
 *
 */

if (!class_exists('sentry'))
    require_once((file_exists(APPPATH.'libraries/sentry'.EXT) ? APPPATH : SYSTEMPATH).'libraries/sentry'.EXT);

if (file_exists(APPPATH.'config/sentry'.EXT))
{
    $config =& $obj->config->config;
    include_once(APPPATH.'config/sentry'.EXT);
}

$obj =& get_instance();

$obj->sentry = new sentry();
$obj->ci_is_loaded[] = 'sentry';

?&gt;
[/code]

The Sentry configuration script.
[code]
&lt;?php  if (!defined('SYSTEMPATH')) exit('No direct script access allowed');

/*
|--------------------------------------------------------------------------
| Sentry
|--------------------------------------------------------------------------
|
| 'sentry' = TRUE/FALSE (boolean).  Whether the sentry system is turned on.
| 'sentry_user_table_name' = The name of the table that stores user information.
| 'sentry_user_id_field' = The name of the primary key field.
| 'sentry_user_name_field' = The name of the user name field.
| 'sentry_user_password_field' = The name of the password field.
| 'sentry_default_location' = The location after successful login.
| 'sentry_fail_location' = The location on login failure.
| 'sentry_logout_location' = The location after successful logout.
|
*/
$config['sentry'] = TRUE;
$config['sentry_user_table_name'] = 'user';
$config['sentry_user_id_field'] = 'id';
$config['sentry_user_name_field'] = 'user_name';
$config['sentry_user_password_field'] = 'password';
$config['sentry_default_location'] = '';
$config['sentry_fail_location'] = 'user/failed';
$config['sentry_logout_location'] = 'logout/';

?&gt;
[/code]

[[Category:Libraries]]