Information about SQL trees:
http://dev.e-taller.net/dbtree/

=> a bit of inspiration... 
 * [url=http://pear.php.net/package/Tree]PEAR Tree Package[/url]

[[Category:Models::3rd Party]]
<h2>Modified Preorder Tree Traversal (or Nested Sets) tree model</h2>

Place the MPTtree.php file in your models directory.<br />
Load the model with $this->load->model(’MPTtree’), and then set the table name with $this->MPTtree->set_table(’tablename’)

Check the comments in file or the accompanying html manual on how to use the model.

<h3>Download</h3>
<br />
[[File:MPTtree_0_1_4.zip]]

<h3>Change Log</h3>

<h4>Version 0.1.4</h4>

<p>Release Date: February 26, 2008</p>

<ul>
<li>Added a few methods to be used with Active Record, see <a href="#active">Active Record helpers</a></li>
<li>Added calls to <dfn>db::protect_identifiers()</dfn> in <dfn>set_opts()</dfn>
and in <dfn>set_table()</dfn></li>
<li>Replaced the method <dfn>xpath()</dfn> with a much more efficient xpath variant.</li>
<li>The old <dfn>xpath()</dfn> method have been renamed to <dfn>xpath2()</dfn>.</li>
<li>HCG: Replaced use of transactions with locks</li>
</ul>

<h4>Version 0.1.2</h4>
Release Date: February 20, 2008

Added the method xpath() 
Remade set_opts() to accept an array with the parameters 
Added a sanitation of the data to update_node() and to the insert methods. This to prevent damage to the tree. 

<h4>Version 0.1.1</h4>
Release Date: February 18, 2008

Added transaction support 
Added the method get_descendants_where() 
Added the method get_children_where() 
Changed algohrithm for get_children(), the new is almost twice as fast as the old one! 
Renamed some internal properties to address some conflicts with different CI libraries 
Changed name of get_decendants() to get_descendants(), a bad misspelling by me. 

<h4>Version 0.1.0</h4>
Release Date: February 9, 2008

Initial Release