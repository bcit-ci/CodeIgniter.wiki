[[Category:Helper::Community]] | [[Category:Helper::XML]]

[h3]XML helper for CodeIgniter[/h3]

Four methods to easily generate XML
[url=http://maestric.com/en/doc/php/codeigniter_xml]Download and documentation[/url]


Example
[code]
$this->load->helper('xml');
 
$dom = xml_dom();
$book = xml_add_child($dom, 'book');
 
xml_add_child($book, 'title', 'Hyperion');
$author = xml_add_child($book, 'author', 'Dan Simmons');        
xml_add_attribute($author, 'birthdate', '1948-04-04');
 
xml_print($dom);
[/code]

generates

[code]
&lt;?xml version="1.0"?&gt;
<book>
  &lt;title&gt;Hyperion&lt;/title&gt;
  <author birthdate="1948-04-04">Dan Simmons</author>
</book>
[/code]


Jérôme Jaglale