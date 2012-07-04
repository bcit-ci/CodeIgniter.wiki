[h2]Plugin Introduction[/h2]

I've become sick and tired of CodeIgniter's [b]$this[/b]-centeredness and I want to use static PHP5 classes to access core CodeIgniter objects such as libraries, models, view, and db. So, I have written a very simple set of wrapper classes.

[b]Advantages:[/b]
* No more calling get_instance() when you need to access the framework inside a model, library, helper, or view
* More concise syntax
* Support for multiple database connections

[b]Requirements:[/b]
* CodeIgniter 1.5+
* PHP5+

[b]Installation:[/b]
This is a plugin so no core hacking is required. Simply download [b][url=http://codeigniter.com/wiki/2928466684f73b3cba7a3510995bc94e/]modular_pi.zip[/url][/b] and extract it into your [b]application/plugins[/b] folder. Load it just like any other plugin.

[h2]How to use the Modularity Plugin[/h2]

[h3]Views[/h3]

[code]
# old way
$this->load->view('myview', $data);
# new way
View::show('myview', $data);

# old way
$pagetext = $this->load->view('myview', $data, TRUE);
# new way
$pagetext = View::parse('myview', $data);
[/code]

[h3]Libraries[/h3]

[code]
# old way
$this->load->library('mylibrary');
$this->library->do_something();

# new way
Libs::e('mylibrary')->do_something();  // the library automatically loads if needed
[/code]

[h3]Models[/h3]

[code]
# old way
$this->load->model('mydatamodel');
$this->mydatamodel->do_something();

# new way
Models::e('mydatamodel')->do_something();  // the model automatically loads if needed
[/code]

[h3]Databases[/h3]

[code]
# old way - default database
$this->load->database();
$query = $this->db->query($sql);

# new way
$query = DB::h()->query($sql);  // the database automatically loads if needed

# old way - multiple database connections
$dbh1 = $this->load->database('db1', TRUE);
$dbh2 = $this->load->database('db2', TRUE);
$query1 = $dbh1->query($sql);
$query2 = $dbh2->query($sql);

# new way
$dbh1 = DB::h('db1')->query($sql);
$dbh2 = DB::h('db2')->query($sql);
[/code]

[h3]Inside libraries, helpers, or views[/h3]

[code]
# old way
$CI =& get_instance();
$CI->load->model('mymodel');
$CI->mymodel->do_something();

# new way
Models::e('mymodel')->do_something();
[/code]