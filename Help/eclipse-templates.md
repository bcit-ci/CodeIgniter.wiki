[[Category:Help::TipsAndTricks]] | [[Category:Help::Eclipse]]
Three basic templates for those people using eclipse PDT for working with codeigniter

controller
model
library

To add these go to 'preferences > php > templates > new' and remember to set the 'context' in the dialog to 'new php' it will then be available as a new template when adding a new php file.

NB: make sure there are no spaces before or after the code in your templates otherwise you will fall foul of 'headers already sent'.


1: controller
[code]
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');


class ${Foo} extends Controller {
    

    function ${Foo}()
    {
        parent::MY_Application();    
    }
/**
* 
* @param
* @param
* @return void
* @access public
*/    
    function ${index}()
    {
        ${cursor}
    }
    
}
?&gt;
[/code]

2: Model
[code]
&lt;?php
class ${Foo_model} extends Model
{
    
    function ${Foo_model}()
    {
        parent::model;
    }
    
    function ${get_xxx}()
    {
        
    }
    
    function ${add_xxx}()
    {
        
    }
    
    function ${edit_xxx}()
    {
        
    }
    
    function ${delete_xxx}()
    {
        
    }
}
?&gt;
[/code]

3. Library

[code]
&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

class ${Classname} 
{

    function ${Classname}() 
    {
        $$this->obj =& get_instance();
        ${cursor}
    }
}
?&gt;
[/code]