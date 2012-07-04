after integrating a few different forums with CI via FAL and CI_Auth, and realizing that there was literally nothing released as far as forum native in CI...i decided to try and start one. Below is the source for the database, model and controller for what i have so far. attached below that is a link for everything including the views, javascript, and helpers. it's by no means finished, i've just been writing code for like a month straight and wanted to release it before i go on hiatus incase anyone wanted to extend to it or critique my coding style. 

*UPDATE*
a bug with a blank line after the config/forums.php which caused headers to be malformed has been fixed.


full source is at [url=http://chris.markup2go.com/dev/forums.tgz]source[/url]
a live version(poorly styled) can be found at [url=http://chris.markup2go.com/dev/apps/devbox]live copy[/url]

this would be my first set of released code, and its still in the early stages of development, this is more of a frame for it than anything else, though it is currently functional....so i'm definitely welcome to any corrections/comments/fixes.

secondly, a few thing's that i know it needs...

/** ADDED **/a config: primarily to set table prefix, map a user table username/id field

an acl: privilege levels are not currently implemented.

validation: tired of coding, i'll try to get it on there soon.

unique view count per thread post update, so it doesnt update every single time you view it.


thirdly...the current features.

it uses the bbcode_helper, along with smarkitup jquery bbcode wysiwyg.

the post reply link use jquery to slide down for fast reply.

and...thats about it so far =\

to install set your user table, username column, userId column in the config/forums.php. set your auth system to set [code]$this->session->userdata('username')[/code] as the logged in users username, and [code]$this->sesion->userdata('id')[/code] as the users id, or modify the controller/model to use whatever method of session storing you're using.


and now...to the meat of the app.

Database
[code]DROP TABLE IF EXISTS `fm_categories`;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
CREATE TABLE `fm_categories` (
  `id` int(11) NOT NULL auto_increment,
  `name` varchar(255) NOT NULL,
  `description` text,
  `privilege` tinyint(3) default NULL,
  `active` enum('1','0') default '1',
  `numThreads` int(10) NOT NULL default '0',
  `numReplies` int(10) NOT NULL default '0',
  PRIMARY KEY  (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
SET character_set_client = @saved_cs_client;


DROP TABLE IF EXISTS `fm_posts`;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
CREATE TABLE `fm_posts` (
  `id` int(11) NOT NULL auto_increment,
  `threadId` int(11) NOT NULL,
  `userId` int(11) NOT NULL,
  `body` text,
  `created` timestamp NOT NULL default CURRENT_TIMESTAMP,
  PRIMARY KEY  (`id`),
  KEY `threadId` (`threadId`),
  CONSTRAINT `fm_posts_ibfk_1` FOREIGN KEY (`threadId`) REFERENCES `fm_threads` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
SET character_set_client = @saved_cs_client;

DROP TABLE IF EXISTS `fm_stats`;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
CREATE TABLE `fm_stats` (
  `id` int(11) NOT NULL auto_increment,
  `userId` int(11) NOT NULL,
  `numThreads` int(11) NOT NULL default '0',
  `numPosts` int(11) NOT NULL default '0',
  `lastPostId` int(11) default NULL,
  PRIMARY KEY  (`id`),
  KEY `userId` (`userId`),
  CONSTRAINT `fm_stats_ibfk_1` FOREIGN KEY (`userId`) REFERENCES `users` (`userId`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
SET character_set_client = @saved_cs_client;

DROP TABLE IF EXISTS `fm_threads`;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
CREATE TABLE `fm_threads` (
  `id` int(11) NOT NULL auto_increment,
  `name` varchar(100) NOT NULL,
  `userId` int(11) NOT NULL,
  `categoryId` int(11) default NULL,
  `created` timestamp NOT NULL default CURRENT_TIMESTAMP,
  `modified` timestamp NOT NULL default '0000-00-00 00:00:00',
  `active` enum('1','0') default '1',
  `lastPostId` int(11) default NULL,
  `body` text,
  `numReplies` int(10) NOT NULL default '0',
  `numViews` int(10) NOT NULL default '0',
  PRIMARY KEY  (`id`),
  KEY `categoryId` (`categoryId`),
  CONSTRAINT `fm_threads_ibfk_1` FOREIGN KEY (`categoryId`) REFERENCES `fm_categories` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8;
SET character_set_client = @saved_cs_client;

[/code]


Model
[code]&lt;?php
if (!defined("BASEPATH")) exit ("No direct script access allowed");
/**
 * CodeIgniter Forum Model
 *
 * @package  CodeIgniter
 * @subpackage Models
 * @category Model
 * @author   Chris Molle, Jon Chin
 * @link  http://codeigniter.com/wiki/Forum_written_with_CodeIgniter/
 */

// ------------------------------------------------------------------------


class Forum extends Model
{

    function Forum()
    {
        parent::Model();
        ($this->config->load("forums", TRUE));
        
    }

    /**
     * getCategories
     *
     * Retreives a list of forum categories and counts the number of relevant posts and topics.
     *
     * @access public
     * @param string trigger returns only table columns
     * @return object array
     */
    function getCategories($trigger = "")
    {
        if ($trigger == "fields")
        {
            $categories = $this->db->list_fields("fm_categories");
        }
        else
        {
            $query = $this->db->get("fm_categories");
            $categories = $query->result();
            foreach ($categories as & $category)
            {
                $query = $this->db->get_where("fm_threads", array ("categoryId"=>$category->id));
                $category->numThreads = $query->num_rows();
                $query = $this->db->query(" SELECT fm_posts.id FROM (`fm_categories`) JOIN `fm_threads` ON `fm_threads`.`categoryID` = `fm_categories`.`id` JOIN `fm_posts` ON `fm_posts`.`threadId` = `fm_threads`.`id` WHERE `categoryId` = $category->id");
                $category->numPosts = $query->num_rows();
            }
        }
        return $categories;
    }

    /**
     * getThreads
     *
     * Retreives a list of category threads and counts the number of relevant views and replies.
     *
     * @access public
     * @param int id returns all posts for a given thread
     * @param string trigger returns only table columns
     * @return object array
     */
    function getThreads($id = "", $trigger = "")
    {

        if ($trigger == "fields")
        {
            $this->db->select("name, body ");
            $results = $this->db->list_fields("fm_threads");
            return $results;
        }
        else
        {
            $this->db->select("fm_threads.id, fm_threads.name, fm_threads.body as title, fm_threads.numViews, fm_threads.numReplies, fm_threads.created, {$this->config->item("user_table","forums")}.{$this->config->item("username","forums")}");
            $this->db->join("{$this->config->item("user_table","forums")}", "{$this->config->item("user_table","forums")}.{$this->config->item("user_id","forums")} = fm_threads.userId", "left");
            $this->db->join("fm_stats", "fm_stats.userId = {$this->config->item("user_table","forums")}.{$this->config->item("user_id","forums")}", "left");
            $query = $this->db->get_where("fm_threads", array ("fm_threads.categoryId"=>$id));
            return $query->result();
        }
    }

    /**
     * getPosts
     *
     * Retreives a list of forum categories and counts the number of relevant posts and topics.
     *
     * @access public
     * @param string id returns all posts for a given thread.
     * @return object array
     */
    function getPosts($id = "")
    {
        $this->db->select("fm_posts.id, fm_posts.body, fm_posts.userId, fm_posts.created, {$this->config->item("user_table","forums")}.join_date, fm_stats.numPosts, {$this->config->item("user_table","forums")}.{$this->config->item("username","forums")}");
        $this->db->join("{$this->config->item("user_table","forums")}", "{$this->config->item("user_table","forums")}.userId = fm_posts.userId", "left");
        $this->db->join("fm_stats", "fm_stats.userId = {$this->config->item("user_table","forums")}.userId", "left");
        $query = $this->db->get_where("fm_posts", array ("fm_posts.threadId"=>$id));
        $this->db->where("id", $this->uri->segment(4));
        $this->db->set("numViews", "numViews +1", FALSE);
        $this->db->update("fm_threads");
        return $query->result();
    }

    /**
     * getLatestPost
     *
     * Retreives the latest post for a specific thread. Not yet implemented.
     *
     * @access public
     * @param int id thread.id
     * @param int latestPost returns only table columns
     * @return array
     */
    function getLatestPost($id = "", $latestPost = "")
    {
        $query = $this->db->get_where("fm_posts", array ("id"=>$latestPost));
        return $query->row();
    }

    /**
     * getCategory
     *
     * Retreives a simple array for a specific category
     *
     * @access public
     * @param int id category.id
     * @return array
     */
    function getCategory($id = "")
    {
        $query = $this->db->get_where("fm_categories", array ("id"=>$id));
        return $query->row();
    }

    /**
     * getThread
     *
     * Retreives a simple array for a specific thread
     *
     * @access public
     * @param int id thread.id
     * @return array
     */
    function getThread($id = "")
    {
        $query = $this->db->get_where("fm_threads", array ("fm_threads.id"=>$id));
        return $query->row();
    }

    /**
     * getPost
     *
     * Retreives a simple array for a specific post
     *
     * @access public
     * @param int id post.id
     * @return array
     */
    function getPost($id = "")
    {
        $this->db->join("{$this->config->item("user_table","forums")}", "{$this->config->item("user_table","forums")}.userId = fm_posts.userId");
        $query = $this->db->get_where("fm_posts", array ("fm_posts.id"=>$id));
        return $query->row();
    }

    /**
     * addCategory
     *
     * Creates a new category
     *
     * @access public
     * @return boolean
     **/
    function addCategory()
    {
        if ($this->db->insert("fm_categories", $_POST))
        {
            return "TRUE";
        }
        else
        {
            return "FALSE";
        }
    }
    
    /**
     * addThread
     *
     * Creates a new thread, updates user stats to add +1 to numThreads, and numPosts
     *
     * @access public
     * @return boolean
     **/
    function addThread()
    {
      
        $data = array ("userId"=>$this->session->userdata("id"),
        "categoryId"=>$this->uri->segment(4),
        "name" => $this->input->post('name')
        );
        if ($this->db->insert("fm_threads", $data))
        {
            $query = $this->db->query("select * from fm_threads where created = NOW()");
            $thread = $query->row();
            $data = array ("threadId"=>$thread->id,
            "body"=>$this->input->post('body'),
            "userId"=>$thread->userId
            );
            if ($this->db->insert("fm_posts", $data))
            {
                $this->db->where("userId", $this->session->userdata("id"));
                if ($this->db->count_all_results("fm_stats") < "1")
                {
                    $this->db->insert("fm_stats", array ("userId"=>$this->session->userdata("id")));
                }
                $this->db->where("userId", $this->session->userdata("id"));
                $this->db->set("numThreads", "numThreads +1", FALSE);
                $this->db->set("numPosts", "numPosts +1", FALSE);
                $this->db->update("fm_stats");
                return "TRUE";
            }
            else
            {
                return "FALSE";
            }
        }
    }

    /**
     * addPost
     *
     * Creates a new Post, updates stats to add +1 to numPosts
     *
     * @access public
     * @return boolean
     **/

    function addPost()
    {
        if ($this->uri->segment(5))
        {
            $data = array ("userId"=>$this->session->userdata("id"),
            "threadId"=>$this->uri->segment(5),
            "body"=>$this->input->post("body")
            );
        }
        else
        {
            $data = array ("userId"=>$this->session->userdata("id"),
            "threadId"=>$this->uri->segment(4),
            "body"=>$this->input->post("body")
            );
        }

        if ($this->db->insert("fm_posts",$data))
        {
            $this->db->where("id", $this->uri->segment(5));
            $this->db->set("numReplies", "numReplies +1", FALSE);
            $this->db->update("fm_threads");
            $this->db->where("userId", $this->session->userdata("id"));
            if ($this->db->count_all_results("fm_stats") < "1")
            {
                $this->db->insert("fm_stats", array ("userId"=>$this->session->userdata("id")));
            }
            $this->db->where("userId", $this->session->userdata("id"));
            $this->db->set("numPosts", "numPosts +1", FALSE);
            $this->db->update("fm_stats");
             $this->db->where("id", $this->uri->segment(3));
            $this->db->set("numViews", "numViews +1", FALSE);
            $this->db->update("fm_threads");
            return "TRUE";
        }
        else
        {
            return "FALSE";
        }
    }

}

[/code] 
Controller
[code]&lt;?
if (!defined('BASEPATH')) exit ('No direct script access allowed');
/**
 * CodeIgniter Forum Controller
 *
 * @package  CodeIgniter
 * @subpackage Controllers
 * @category Controller
 * @author   Chris Molle, Jon Chin
 * @link  http://codeigniter.com/wiki/Forum_written_with_CodeIgniter/
 */

// ------------------------------------------------------------------------

class Forums extends Controller
{
    public $layout = 'new';
    function Forums()
    {
        parent::Controller();
        $this->output->enable_profiler(TRUE);
        //$this->_checkUser();
        $this->load->model('forum');
    }

    /**
     * checkUser
     *
     * Checks if the user is authenticated
     *
     * @access private
     * @return boolean
     */
    function _checkUser()
    {
        if (!$this->session->userdata('username'))
        {
            $this->session->set_flashdata('message', array ('error'=>'You must be logged in to use this feature'));
            redirect('index');
        }
    }

    /**
     * index
     *
     * assembles categories list and outputs to view
     *
     * @access public
     * @return object array
     */
    function index()
    {
        $data = array ('categories'=>$this->forum->getCategories());

        $this->load->view('forums/index', $data);

    }
    /**
     * threads
     *
     * assembles threads list and outputs to view
     *
     * @access public
     * @return object array
     */
    function threads()
    {
        $data = array ('threads'=>$this->forum->getThreads($this->uri->segment(3)),
        'category'=>$this->forum->getCategory($this->uri->segment(3))
        );
        $this->load->view('forums/threads', $data);
    }
    /**
     * index
     *
     * assembles posts list and outputs to view
     *
     * @access public
     * @return object array
     */
    function posts()
    {

        $data = array ('posts'=>$this->forum->getPosts($this->uri->segment(4)),
        'category'=>$this->forum->getCategory($this->uri->segment(3)),
        'thread'=>$this->forum->getThread($this->uri->segment(4)),

        );
        $this->load->view('forums/posts', $data);
    }

    /**
     * view
     *
     * directs to the appropriate function for a given uri string
     *
     * @access public
     * @return object array
     */
    function view()
    {
        if ($this->uri->segment(4))
        {
            $this->posts();
        }
        elseif ($this->uri->segment(3))
        {
            $this->threads();
        }
    }
    /**
     * add
     *
     * switches the uri segment to determine which add function to call
     *
     * @access public
     * @return object array
     */
    function add()
    {
        $this->_checkUser();
        switch($this->uri->segment(3))
        {
            case "category":
                $this->_addCategory();
                break;
            case "thread":
                $this->_addThread();
                break;
            case "post":
                $this->_addPost();
                break;
            default:
                $this->session->set_flashdata('invalid request');
                redirect('forums');
        }
    }
    /**
     * addCategory
     *
     * passes $_POST values to the model to be inserted as a new category
     *
     * @access private
     * @return array
     */

    function _addCategory()
    {
        if ($_POST)
        {
            if ($this->forum->addCategory())
            {
                $this->session->set_flashdata('message', array ('success', $this->input->post('name').' created successfully'));
                redirect('forums');
            }

        }
        $data = array ('fields'=>$this->forum->getCategories('fields'));
        $this->load->view('forums/add/category', $data);
    }
    /**
     * addThread
     *
     * passes $_POST values to the model to be inserted as a new thread
     *
     * @access private
     * @return array
     */

    function _addThread()
    {
        if ($_POST)
        {
            if ($this->forum->addThread())
            {
                $this->session->set_flashdata('message', array ('success', 'Reply added successfully'));
                redirect('forums/view/'.$this->uri->segment(4));
            }

        }
        $data = array ('fields'=>$this->forum->getThreads('1', 'fields'));
        $this->load->view('forums/add/thread', $data);
    }
    /**
     * addPost
     *
     * passes $_POST values to the model to be inserted as a new post
     *
     * @access private
     * @return array
     */

    function _addPost()
    {
        if ($_POST)
        {
            if ($this->forum->addPost())
            {
                $this->session->set_flashdata('message', array ('success', $this->input->post('name').' created successfully'));
                redirect('forums/view/'.$this->uri->segment(4).'/'.$this->uri->segment(5));
                //redirect('forums');
            }

        }
        $data = array ('post'=>$this->forum->getPost($this->uri->segment(6)));
        $this->load->view('forums/add/post', $data);
    }


}
[/code]