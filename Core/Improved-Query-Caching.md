[size=6][b][color=red][Edit: This article is still work in progress!
No actual code publicly available yet, sorry.][/color][/b][/size]
 
The way CodeIgniter does Query Caching (namely Controller-based caching) [b]works fine with small and decentralized pages[/b] where all controllers are pretty much independent.
But as soon as you have a [b]model that's shared[/b] by a handful of controllers, you [b]end up with a big mess[/b].
 
Just take a model for generating the data for a tag cloud that's displayed on every page.
You would end up with dozens of duplicates and handling those caches would suck as hell.
 
[url=http://codeigniter.com/forums/viewthread/78146/]See this topic for discussion[/url]
 
I got pretty sick of this and thus I of re-wrote pretty much CI's entire caching storage mechanisms.
Using my code CI now supports [b]several[/b] different ways to cache database queries.
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=4][color=red][b]Note: [/b][/color][/size]
 
1. Functions ending with [b]"cache_single(…)"[/b] have parameters and run [b]$this->db->cache_off()[/b] automatically once a query has been sent.
[i](This is due to some technical limitations and might get fixed in future.)[/i]
 
2. Functions ending with [b]"cache_on(…)"[/b] have no parameters (they gather all necessary data themselves). They need to be turned of manually by running [b]$this->db->cache_off()[/b].
[i](They work just the way like CI's [b]"$this->db->cache_on()"[/b] used to)[/i]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=6]1. [b]Controller[/b][/size]
 
[color=orange][b]Purpose:[/b][/color]
For controllers-centric and fairly [b]simple projects[/b] with mostly independent controllers.
[color=green][i]This is just what you know from CI 1.6.x.[/i][/color]
 
[color=orange][b]Where to use it:[/b][/color]
In [b]Controllers[/b].
 
[color=orange][b]File Storage:[/b][/color]
[color=blue]application / cache_database / [b]controller/ + controller + function + md5hash[/b][/color]
[i](Folder is created automatically)[/i]
 
[color=orange][b]Sample Code:[/b][/color]
 
[size=4][b]Activating Controller Caches:[/b][/size]
[code]&lt;?php

//Create cache for current controller function:
$this->db->cache_on(); //alias to controller_cache_on()
//or better:
$this->db->controller_cache_on();

?&gt;[/code]

[size=4][b]Clearing Controller Caches:[/b][/size]
[code]&lt;?php

//Delete cache of current controller function:
$this->db->cache_delete(); //alias to delete_controller_cache()
$this->db->controller_cache_delete();

//Delete cache of custom defined controller
$this->db->controller_cache_delete($model_name);

//Delete cache of custom defined controller function:
$this->db->controller_cache_delete($model_name, $function_name);

?&gt;[/code]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=6]2. [b]Model[/b][/size]
 
[color=orange][b]Purpose:[/b][/color]
For model-centric and [b]semi-complex projects[/b] with multiple controllers sharing the same model.
 
[color=orange][b]Where to use it:[/b][/color]
In [b]Models[/b].
 
[color=orange][b]File Storage:[/b][/color]
[color=blue]application / cache_database / [b] model/ + model + function + md5hash[/b][/color]
[i](Folder is created automatically)[/i]
 
[color=orange][b]Sample Code:[/b][/color]
 
[size=4][b]Activating Model Caches:[/b][/size]
[code]&lt;?php

//Create cache for current model:
$this->db->model_cache_single(__CLASS__);

//Create cache for current model function:
$this->db->model_cache_single(__CLASS__,__FUNCTION__);

//Create cache for custom model:
$this->db->model_cache_single($model_name);

//Create cache for custom defined model function:
$this->db->model_cache_single($model_name, $function_name);

?&gt;[/code]
 
[size=4][b]Clearing Model Caches:[/b][/size]
[code]&lt;?php

//Delete cache of current model
$this->db->model_cache_delete(__CLASS__);

//Delete cache of current model function:
$this->db->model_cache_delete(__CLASS__,__FUNCTION__);

//Delete cache of custom defined model:
$this->db->model_cache_delete($model_name);

//Delete cache of custom defined model function:
$this->db->model_cache_delete($model_name, $function_name);

?&gt;[/code]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=6]3. [b]Database Table[/b][/size]
 
[color=orange][b]Purpose:[/b][/color]
For all of us who want the [b]best possible performance[/b] and [b]most advanced caching management[/b].
 
[color=orange][b]Where to use it:[/b][/color]
Wherever you need to.
 
[color=orange][b]File Storage:[/b][/color]
[color=blue]application / cache_database / [b]table/ + table1 + table2 + table3 + md5hash[/b][/color]
[i](Folder is created automatically)[/i]
 
[color=red][b]Important:[/b][/color]
[b]Active Record Queries support automatic table detection[/b] while [b]custom queries require tablenames to be provided manually[/b].
(This might get improved, though)
 
[color=orange][b]Sample Code:[/b][/color]
 
[size=4][b]Activating Table Caches:[/b][/size]
[code]&lt;?php

//Create cache for queries handling with one single table:
$this->db->table_cache_single($table_name);

//Create cache for queries handling with multiple tables:
$this->db->table_cache_single(array($table_name_1, $table_name_2));

?&gt;[/code]
 
[size=4][b]Clearing Table Caches:[/b][/size]
[code]&lt;?php

//Delete all caches containing data from a particular table:
$this->db->table_cache_delete($table_name);

?&gt;[/code]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=6]4. [b]Key-Value[/b][/size]
 
[color=orange][b]Purpose:[/b][/color]
For a [b]lightweight[/b] but [b]useful[/b] caching option.
 
[color=orange][b]Where to use it:[/b][/color]
Wherever you need to.
 
[color=orange][b]File Storage:[/b][/color]
[color=blue]application / cache_database / [b]key / + key + md5hash[/b][/color]
[i](Folder is created automatically)[/i]
 
[color=orange][b]Sample Code:[/b][/color]
 
[size=4][b]Activating Key Caches:[/b][/size]
[code]&lt;?php

//Create cache for a particular key:
$this->db->key_cache_single($key_name);

?&gt;[/code]
 
[size=4][b]Clearing Key Caches:[/b][/size]
[code]&lt;?php

//Delete all caches associated with a particular key:
$this->db->key_cache_delete($key_name);

?&gt;[/code]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=4][b]Turn Caching off:[/b][/size]
[code]&lt;?php

$this->db->cache_off();

?&gt;[/code]
 
[size=4][b]Delete cache files of a all caching mode:[/b][/size]
[code]&lt;?php

$this->db->cache_delete_all();

?&gt;[/code]
 
[size=4][b]Delete cache files of a particular caching mode:[/b][/size]
[code]&lt;?php

$this->db->cache_delete_all($mode);
//$mode can either be "controller", "model", "table" or "key".
?&gt;[/code]
 
[b]# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #[/b]
 
[size=4][b]These are the functions I either added or modified in DB_driver.php:[/b][/size]

[code]function CI_DB_driver($params)
function controller_cache_on()
function controller_cache_single($controller_name = NULL, $controller_function = NULL)
function model_cache_single($model_name = NULL, $model_function = NULL)
function table_cache_single($table_names = NULL)
function ar_table_cache_on($table_names = array())
function key_cache_on($key_name = NULL)
function controller_cache_delete($controller_name = '', $controller_function = '')
function model_cache_delete($model_name = '', $model_function = '')
function table_cache_delete($table_name = '')
function key_cache_delete($key_name = NULL)
function cache_on() //Deprecated
function cache_off()
function cache_delete($segment_one = '', $segment_two = '') //Deprecated
function cache_delete_all()[/code]
 
[size=4][b]And these are the functions I either added or modified in DB_cache.php:[/b][/size]

[code]function read($sql)
function write($sql, $object)
function _get_tables_from_ar()
function delete_cache_files($mode = NULL, $criteria = NULL, $cache_dir = NULL, &$cache_files = array())
function delete($segment_one = '', $segment_two = '')
function delete_all($mode = '')[/code]