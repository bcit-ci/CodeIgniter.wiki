Information about SQL trees:
http://dev.e-taller.net/dbtree/

TODO: Need create class for CI for work with trees!

=> a bit of inspiration... 
 * [url=http://pear.php.net/package/Tree]PEAR Tree Package[/url]

<h2>Modified Preorder Tree Traversal (or Nested Sets)</h2>

Place the MPTtree.php file in your models directory.<br />

<h1>MPTtree Model</h1>
<h2>Load The Model</h2>

<p>To load the model use the following code:</p>

<code>
    $this-&gt;load-&gt;model('<var>MPTtree</var>');<br />
    $this-&gt;MPTtree-&gt;set_table('<var>Tablename</var>');
</code>

<p class="important"><strong>Important:</strong>&nbsp; You must use the <dfn>set_table()</dfn> or <dfn>set_opts()</dfn> to initialize settings before you use the model.</p>

<p>You load the model as usual, but then you have to set the parameters (ie. tablename).<p>

<code>// Or instead of set_table()...<br />
$this-&gt;MPTtree-&gt;set_opts('<var>Tablename</var>', '<var>Left column name</var>', '<var>Right column name</var>', '<var>Id column name</var>', '<var>Title column name</var>');
</code>
<p>Everything except the tablename is required to specify (so you can skip the use of set_opts())</p>
<h2>Get Node</h2>
<p>To fetch a node, you have to know at which lft (or whatever you call your left column) the node resides in. You usually get this information from data which you already have fetched from the database, a good start is the get_root() method. This method returns the table row containing the rootnode's data.<br />
An example:</p>

<code>
$root = $this-&gt;MPTtree-&gt;get_root();<br />
print_r($root);<br />
<br />
// Prints for example the following (depending on content in the database):<br />
Array
(
    [<span class="keywordtype">id</span>] =&gt; 34,
    [lft] =&gt; 1,
    [rgt] =&gt; 6,
    [title] =&gt; Root Page,
    [content] =&gt; FOO BAR...,
)
</code>
<p>From there we can easily continue by using the values we have:</p>
<code>
$children = $this-&gt;MPTtree-&gt;get_children($root['lft'],$root['rgt']);<br />
foreach($children as $child){<br />
&nbsp;&nbsp;&nbsp;&nbsp;echo $child['title'] . "\n";<br />
}<br />
<br />
// May output:<br />
Child 1<br />
Child 2<br />
Hey, i'm a child<br />
Another title<br />
...<br />
...
</code>
<p>But this only returns the first level children, to get all childrens (including grandchildren) we use get_decendants()</p>
<p>If we know a lft address, we can use it directly:</p>
<code>
$node = $this-&gt;MPTtree-&gt;get_node(3);
</code>
<p>If we want to know which nodes are parents to a given node, we can use get_parents():</p>
<code>
$parents = $this-&gt;MPTtree-&gt;get_parents(3,4);<br />
// The node from the previous example<br />
<br />
foreach($parents as $parent){<br />
&nbsp;&nbsp;&nbsp;&nbsp;echo $parent['title']; // Would produce "Parent 1" and "Root Page" (the closest related first)</br >
}
</code>
<p>For these examples we have used a table which for example may look like this:</p>
<table cellpadding="0" cellspacing="1" border="0" style="width:80%" class="tableborder">
<tr>
    <th>id</th>
    <th>lft</th>
    <th>rgt</th>
    <th>title</th>
</tr>
<tr>
    <td class="td">34</td>
    <td class="td">1</td>
    <td class="td">6</td>
    <td class="td">Root Page</td>
</tr>
<tr>
    <td class="td">445</td>
    <td class="td">2</td>
    <td class="td">5</td>
    <td class="td">Parent 1</td>
</tr>
<tr>
    <td class="td">34</td>
    <td class="td">3</td>
    <td class="td">4</td>
    <td class="td">A child</td>
</tr>
</table>
<h2>Update Node</h2>
<p>To update a node simply use the update function:</p>
<code>$this-&gt;MPTtree-&gt;update_node(1,array('title' =&gt; 'The new Root Page!', 'content' =&gt; 'I am a string!'));<br />
// Will set the title of the root node (with lft=1) to 'The new Root Page!' and the content field to 'I am a string!'
</code>

<h2>Insert Node</h2>
<p>To insert a node you can use one of the following methods:</p>

<ul>
<li>
<b>insert_root()</b> <p>adds a root node</code> </li>
<li>
<b>insert_node_before()</b> <p>inserts the new node before the node with the lft specified</p> </li>
<li>
<b>insert_node_after()</b> <p>inserts the new node after the node with the lft specified</p> </li>
<li>
<b>append_node()</b> <p>inserts the node as the first child to the node with the lft specified</p> </li>
<li>
<b>append_node_last()</b> <p>inserts the node as the last child to the node with the lft specified</p> </li>
<li>
<b>insert_node()</b> <p>raw access, uses the source and target lfts directly <b>!Discouraged!</b></p> </li>
</ul>

<p>All these are quite straightforward, all they need is a lft value and the data array (except for insert_root()).<br />
For example:</p>
<code>
$this-&gt;MPTtree-&gt;append_node(3,array('title' =&gt; 'A new child!'));
</code>

<p>If this is used on the table used above, the result will be:</p>
<table cellpadding="0" cellspacing="1" border="0" style="width:80%" class="tableborder">
<tr>
    <th>id</th>
    <th>lft</th>
    <th>rgt</th>
    <th>title</th>
</tr>
<tr>
    <td class="td">34</td>
    <td class="td">1</td>
    <td class="td">8</td>
    <td class="td">Root Page</td>
</tr>
<tr>
    <td class="td">445</td>
    <td class="td">2</td>
    <td class="td">7</td>
    <td class="td">Parent 1</td>
</tr>
<tr>
    <td class="td">34</td>
    <td class="td">3</td>
    <td class="td">6</td>
    <td class="td">A child</td>
</tr>
<tr>
    <td class="td">446</td>
    <td class="td">4</td>
    <td class="td">5</td>
    <td class="td">A new child!</td>
</tr>
</table>

<h2>Move Node</h2>
<p>The move node methods are also quite straightforward, they require the lft of the node to be moved and the lft of the node to be moved to.<br />
To insert a node you can use one of the following methods:</p>
<ul>
<li>
<b>move_node_before()</b> <p>moves the first node before the other node</p> </li>
<li>
<b>move_node_after()</b> <p>moves the first node after the other node</p> </li>

<li>
<b>move_node_append()</b> <p>moves the first node to the position of first child to the other node</p> </li>
<li>
<b>move_node_append_last()</b> <p>moves first the node to the position of last child to the other noded</p> </li>
<li>
<b>move_node()</b> <p>raw access, uses the source and target lfts directly <b>!Discouraged!</b></p> </li>

</ul>

<p>
For example:</p>
<code>$this-&gt;MPTtree-&gt;move_node_before(4,2); // Moves A new child! to the position of first child of Poot Page
</code>
<h2>Deleting Nodes</h2>

<p>To delete a node you have two options:</p>

<ul>
<li>Delete a node and promote all subnodes, or </li>
<li>Delete a whole subtree (node and all decendants).</li>
</ul>

<p>The data required to perform a delete is only the lft value of the node to delete.</p>

<code>
$this-&gt;MPTtree-&gt;delete_node(3); // deletes the node A child, promoting A new child!<br />
// or:<br />
$this-&gt;MPTtree-&gt;delete_branch(3); // deletes the node A child and the decendants of it (A new Child!)
</code>

<h2>Validate Tree/Node</h2>

<p>To validate the tree you can use one of the following methods:</p>

<ul>
<li>
<b>is_valid_node()</b> <p>Returns true if the lft supplied lft is a valid node</p> </li>
<li>
<b>validate()</b> <p>Validates the tree, searches for gaps and duplicates (because they are the primary indicators of errors in tree)</p> </li>
<li>
<b>display()</b> <p>Prints a simple tree in HTML with the tree structure</p> </li>
</ul>

<h2>Download></h2>

[[File:MPTtree.zip]]