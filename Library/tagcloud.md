[[Category:Library::Community]] | [[Category:Library::TagCloud]]

## AM_tagcloud Class


AM_tagcloud class is a class for the CodeIgniter framework. It contains functions to compare tagclouds both relative (which is the mathematically correct way) and absolute, which basically enables you to do semantic searches. Tagclouds need to be initialized as 2-d arrays:
```php
array ( 'element' => weight of element [integer] );
```

The function compareTagCloud returns a number between 0 (no match) and 1 (full match). 

### Example

```php
$example_array_one = array ( 'element_one' => 1, 'element_two' => 1, 'element_three' => 4 ); 

$example_array_two = array ( 'element_one' => 1, 'element_two' => 3, 'element_three' => 6 );
```

### Usage

```php
$comparison = compareTagCloud($this->relativeTagCloud($example_array_one), $this->relativeTagCloud($example_array_two));
```

### License

The AM_tagcloud class is being released under a [url=http://www.opensource.org/licenses/lgpl-license.php]LGPL license[/url].

### Download

[url=http://www.amazingminds.nl/blog/wp-content/uploads/2007/06/tagcloud.zip]Download the latest version of the AM_Tagcloud class here.[/url]

### Questions

Check the [url=http://codeigniter.com/forums/viewthread/55446/]support thread[/url] for news, questions & updates