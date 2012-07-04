[[Category:Library::Community]] | [[Category:Library::TagCloud]]

[h2]AM_tagcloud Class[/h2]

AM_tagcloud class is a class for the CodeIgniter framework. It contains functions to compare tagclouds both relative (which is the mathematically correct way) and absolute, which basically enables you to do semantic searches. Tagclouds need to be initialized as 2-d arrays:
[code]array ( 'element' => weight of element [integer] );[/code]

The function compareTagCloud returns a number between 0 (no match) and 1 (full match). 

[h3]Example[/h3]
[code]$example_array_one = array ( 'element_one' => 1, 'element_two' => 1, 'element_three' => 4 ); 

$example_array_two = array ( 'element_one' => 1, 'element_two' => 3, 'element_three' => 6 );[/code]

[h3]Usage[/h3]
[code]$comparison = compareTagCloud($this->relativeTagCloud($example_array_one), $this->relativeTagCloud($example_array_two));[/code]

[h3]License[/h3]
The AM_tagcloud class is being released under a [url=http://www.opensource.org/licenses/lgpl-license.php]LGPL license[/url].

[h3]Download[/h3]
[url=http://www.amazingminds.nl/blog/wp-content/uploads/2007/06/tagcloud.zip]Download the latest version of the AM_Tagcloud class here.[/url]

[h3]Questions[/h3]
Check the [url=http://codeigniter.com/forums/viewthread/55446/]support thread[/url] for news, questions & updates