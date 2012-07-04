[h3]Download[/h3]
[[File:MDB2.zip]]

<br>
[b]Tutorials Created By Intekhab A Rizvi[/b]<br>
<p>I use codeigniter frequently for my project, but what i always need to do is use Pear MDB2 insist of codeigniter ADR, so below is some simple step by which you can use PEAR MDB2 in your codeigniter framework.</p>

<b>Step 1</b> : Install Pear and add pear folder in your php.ini files include option.

<b>Step 2</b> : if you already added the database in your autoload.php file for autoloading of your database so pls remove it.

<b>Step 3</b> : Create one directory named 'pear' in application folder.

<b>Step 4</b> : Unzip the attached file in the same folder i.e : 
[code]application/pear[/code]
        what is in the attachment?? nothing but just a MDB2 files with all supported database driver, provided by pear.php.net with latest version. So that's you wont need to copy each driver separately in that folder.
    Now your file structure like 
[code]application/pear/MDB2/MDB2.php //(mdb2 class file)
application/pear/MDB2/MDB2/ //(all database driver in it)[/code]

<b>Step 5</b> : Create file named 'Mdb2loader.php' in application/libraries folder.
    Add below code in the same file

    [code]&lt;?php
        if (!defined('BASEPATH')) exit('No direct script access allowed');
    class Mdb2loader{        
      function connectdb(){
        require_once "".APPPATH."/pear/MDB2/MDB2.php";
        $dsn = 'mysql://username:password@localhost/database_name';
        $mdb2 =& MDB2::factory($dsn);
        if (PEAR::isError($mdb2)) {
            die($mdb2->getMessage());
        }
        return $mdb2;    
    }
}
?&gt;[/code]
    HERE adjust $dsn value as per your setting

<b>Setp 6</b> : Create new controller name Welcome
Add below codes in that file

[code]&lt;?php
class Welcome extends Controller {
private $db2;
    function __construct()
    {
        parent::Controller();    
        $this->load->library('Mdb2loader');
        return $this->db2 = $this->mdb2loader->connectdb();
    }

    function index(){
        $sql = $this->db2->query('SELECT * FROM db_table');
        if (PEAR::isError($sql)) {
            die($sql->getMessage());
        }

        echo "<table>";
        while (($row = $sql->fetchRow())) {
                echo "<tr>";
                echo "<td>".$row['0']."</td>";
                echo "<td>".$row['1']."</td>";
                echo "<td>".$row['2']."</td>";
            echo "</tr>";        
        }
        echo "</table>";
        $sql->free();
    }
}[/code]
Adjust the database table name in above query.

<b>Done :: now check the working status of your controller</b>

[h3]Download[/h3]
[[File:MDB2.zip]]

[h3]Category[/h3]
[[Category:Contributions::Database]]
[[Category:Contributions::Applications::Database]]
[[Category:Contributions::Libraries::Database::MDB2]]