<img src="http://www.assembla.com/spaces/IgnitedRecord/documents/azYvQyDf4r3BZ3ab7jnrAJ/download/IgnitedRecord Logo" border="0" alt="IgnitedRecord">

<h2>About IgnitedRecord</h2>

IgnitedRecord is a relation handling ORM<a name="id1" href="#ftn.id1">[1]</a> library, made for the PHP framework <a href="http://www.codeigniter.com">CodeIgniter</a>.

The goal of IgnitedRecord is to provide an easy to use, easily customizeable, ORM library to CodeIgniter.

<h2>Architecture of IgnitedRecord</h2>

IgnitedRecord is designed with the factory pattern in mind and the models themselves does not contain the data.<br />Instead, they handle all the interaction with the database and provide the methods for fetching record objects from the database.<br />The record objects contain a reference to the object which created them, thus getting the ability to interact with the database.

So instead of creating new instances of the model, as you do in normal ActiveRecord<a name="id2" href="#ftn.id2">[2]</a>, you ask the model to instantiate the records.

It's more like the DataMapper<a name="id3" href="#ftn.id3">[3]</a> pattern, where the record objects have no awareness of the underlying database.
Instead they ask a mapper (in IgnitedRecord, the model is the mapper) to fetch, save and update data.


<h2>Features</h2>

 - Easily configurable
 - Uses default values if settings are not explicitly set
 - Relations:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Belongs to
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Has Many
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Has One
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Has And Belongs To Many (shorted to habtm)
 - When fetching related objects, it is possible to filter, order and modify the query in a large quantity of ways
 - Belongs To and Has One relations can be fetched easily through a JOIN with the help of join_related()
 - Behaviours, which can add and modify the functionality of IgnitedRecord
 - Hooks and triggers where you can put your own code
 - Complete support for PHP 4, no "hacks" or anyting else is required for IgintedRecord to work under PHP 4.
 - Method Chaining under PHP 5
 - Nested WHERE statements and subqueries, with help from IgnitedQuery
 - Partial support for multiple primary keys (relations are not supported, yet)

<h2>Example</h2>

[code]
$this->load->model('ignitedrecord/ignitedrecord');

$this->post = IgnitedRecord::factory('posts');
$this->post->belongs_to('user')->fk('author');

$posts = $this->post->like('title', 'CodeIgniter')
                    ->order_by('date', 'desc')
                    ->join_related('user')
                    ->find_all();

foreach($posts as $post){
    echo $post->title;
    echo $post->user_username;
}
[/code]

<h2>Download</h2>

You can download it in a prepackaged zip from Assembla [url=http://www.assembla.com/spaces/IgnitedRecord/documents]here[/url].
Or you can download the latest version via svn at this url: http://svn.assembla.com/svn/IgnitedRecord/trunk .

<h2>Where can I find more information?</h2>

<a href="http://www.assembla.com/spaces/IgnitedRecord">The Assembla space for IgnitedRecord</a> or <a href="http://codeigniter.com/forums/viewthread/78305/">The thread about IgnitedRecord at CodeIgniter's forum</a>

<h3>Footnotes</h3>

<a name="ftn.id1" href="#id1">[1]</a> Object Relational Mapping, See <a href="http://wikipedia.org/wiki/Object-relational_mapping">Wikipedia about Object Relational Mapping</a>

<a name="ftn.id2" href="#id2">[2]</a> A pattern for Object Relational Mapping, See <a href="http://wikipedia.org/wiki/Active_Record">Wikipedia about ActiveRecord</a>

<a name="ftn.id3" href="#id3">[3]</a> Another pattern for Object Relational Mapping, See <a href="http://www.martinfowler.com/eaaCatalog/dataMapper.html">An abbrevated text from Patterns of Enterprise Application Architecture</a>

<a name="ftn.id4" href="#id3">[4]</a> Green technology updates - <a href="http://www.hippygreen.com/category/green-hacks/">Green Hacks</a>


[[Category:Contributions::Libraries::Database]]
[[Category:Libraries::Database]]