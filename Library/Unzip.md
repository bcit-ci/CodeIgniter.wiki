[[Unzip]]
This class allows programmer to easily unzip files on the fly. The origial class was made by "Alexandre Tedeschi" I modified it to an code codeigniter library.

[h3]Requirements:[/h3]
This class requires extension ZLib Enabled. It is default for most site hosts around the world, and for the PHP Win32 dist.

[h3]usage[/h3]
Simply load the class like any other CI library

[code]
$this->load->library('unzip');
[/code]

After loading the class it needs to be initialized. Also this is on the standard CI way:

[code]
$config['fileName']  = './uploads/test.zip';
$config['targetDir'] = './uploads'; 
$this->zip->initialize($config);
[/code]

And finaly we can use it. 

[code]
$this->zip->unzipAll();

//display's error messages
echo $this->zip->display_errors(2);

//display's information messages
echo $this->zip->display_errors(1);
[/code]