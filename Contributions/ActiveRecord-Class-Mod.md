This page describes a modified version of the great [[ActiveRecord_Class]] library.
[h2]Modifications made[/h2]
[h3]No caching[/h3]
The discover_table_columns() method and all caching logic were ditched. 

Why? First of all, CI has a nice $this->db->list_fields('table_name') method which does the same in a cross-database-implementation way. Secondly, there is a $query->list_fields() method which returns an array of field names from your query object without making any additional queries. 

All in all, performance-wise you save one file read and lose one "SHOW COLUMNS FROM..." query for each table you .save() or .update() (but not .create() or .find_*()). Some hacky benchmarking's shown no difference, but the library got cleaner and there is no more "OMG, I changed my DB structure, but the old one stuck in the cache, and I forgot about that!"
[h3]No eval&#40;&#41;'s[/h3]
All eval&#40;&#41; statements were removed from the code. They were only slowing things and making the source hard to read.
[h3]New functionality[/h3]
A new method was added: join_related() which JOINs all belongs_to and has_one tables. 

For instance, let us imaging we have a people and groups tables. Each person belongs to a group. People table has three columns 'id','group_id' and 'name', while groups table has 'id' and 'name'. You need to make a list of all people in the system and their group names.

You person model will look like this:
[code]class Person extends ActiveRecord
{
    function __construct ()
    {
        parent::ActiveRecord();
        $this->_class_name = strtolower(get_class($this));
        $this->_table = 'people';
        $this->_belongs_to = array('groups');
    }
}[/code]

   Then somewhere in you controller:
[code]$this->load->model('person');
$this->join_related();
$data['people'] = $this->person->find(ALL);[/code]

   And, finally, your view:
[code]<ul>
&lt;?php foreach($people as $person): ?&gt;
  <li>&lt;?= $person->name ?&gt; (&lt;?= $person->group_name ?&gt;)</li>
&lt;?php endforeach; ?&gt;
<ul>[/code]

[h2]Download[/h2]

[[File:ActiveRecord_Mod_library_v3.2.zip | Download Version 0.3.2.1 of this library]].