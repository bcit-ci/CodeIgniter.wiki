[[Category:Library::HMVC]] 

[b]Q: What does the abbreviation ME stand for?[/b]
[b]A:[/b] In forum threads and the wiki ME is used as a abbreviation for Modular Extensions. 

[b]Q: How can I load a module from within a view?[/b]
[b]A:[/b] Put the following line in your view file

[code]
&lt;?php echo modules::run('MODULE', $data, 'METHOD') ?&gt;
[/code]

Explanation:
MODULE = The name of the module you want to use (required). Example: 'blog'
$DATA  = The data which will be available in the method. This can be either a string or an array. (optional)
METHOD = The controller->method you want to use. The default method is index. (optional). Example: 'blog_read'

You may return a value as the output of a module controller or you can output a view or simply use echo, because the output is buffered and returned it can be used as needed. 

Example:
[code]
&lt;?php
class Blog extends Controller {

    function blog()
    {
        parent::Controller();   
    }

    function blog_read($id)
    {
        $data['title'] = 'Title '. $id;

        $this->load->view('blog_read',$data);  //return is NOT required for views.

        return $some_data;    //return CAN be used if needed.
    }
}
[/code]

[b]Q: How can I load a model in a controller of a module?[/b]
[b]A:[/b] Take the following code as an example:

[code]
// Loading a model
$this->load->model('mymodelname');
// Using a model
$this->mymodelname->function();
[/code]

mymodelname = The name of the model you want to load.
function = The function of the model you want to use.
The model can be stored in the application folder (system/application/models/mymodelname.php) or in the models folder of a module (system/application/modules/mymodule/models/mymodelname.php)

[h3]The following is general information and not related to Modular Extensions[/h3]

[b]Q: How can I make a difference between the front-end and the back-end (admin) of my web application?[/b]
[b]A:[/b] There are more roads leading to Rome. One of your opportunities is to make two applications. But before you do this, you might want to split the application part and the system part of CodeIgniter as described at the wikipage [[Better Server Setup for CI]] first. In the coming step-by-step plan I will however reference to CodeIgniter as it comes out of the box.

1) Go to your 'system' directory.
2) Copy the directory 'application', but paste it into the same directory. In Microsoft Windows Explorer your mapstructure will become like:
[pre]
- CodeIngiter_1_6_3
  - system &#40;dir&#41;
    - application (dir)
    - cache (dir)
    - codeigniter (dir)
    - database (dir)
    - fonts (dir)
    - helpers (dir)
    - language (dir)
    - libraries (dir)
    - logs (dir)
    - plugins (dir)
    - scaffolding (dir)
    - copy of application (dir)
  - user_guide (dir)
  - index.php
[/pre]
3) Rename the directory 'copy of application' and call it backend. 
4) Rename the directory 'application' and call it frontend.
5) Create a new folder in the CodeIgniter_1_6_3 directory. For example: 'myadmin'.
6) Copy the index.php file into 'myadmin'.
7) Open CodeIngiter_1_6_3/index.php to change the application_folder variable (line 44) and give it the name of your frontend. In this example: $application_folder = "frontend";
8) Open CodeIngiter_1_6_3/myadin/index.php to change the system_folder variable (line 26) and update the system folder location. In this example: $system_folder = "../system";
9) Open CodeIngiter_1_6_3/myadin/index.php to change the application_folder variable (line 44) and give it the name of your backend. In this example: $application_folder = "backend";