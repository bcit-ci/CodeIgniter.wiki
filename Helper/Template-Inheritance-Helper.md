CONFIGURATION:

If you are using Code Igniter, you shouldn't have to do anything.

If not, you'll have to define a 'TI_VIEWS_DIR' constant, like

define ('TI_VIEWS_DIR', 'views/');

which should be a path where PHP can find your view files. You can make it relative
to the current PHP working dir or absolute, it shouldn't matter.

If you don't do this, you'll have add the path to your files to your extend() calls.


Then just include this file somehow. Cod Igniter users can drop it into their 'helpers' - dir
and make sure that it gets loaded (via autoload or manually).


QUICK TUTORIAL:

Imagine you have a website with the same basic structure in every page. Something like this:

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
&lt;html&gt;
&lt;head&gt;
&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;
    &lt;title&gt;
        Dan's Music Store
    &lt;/title&gt;
    &lt;link rel="stylesheet" href="css/base.css" type="text/css" media="all" /&gt;
&lt;/head&gt;
&lt;body id="body"&gt;
    <div id="container">
        &lt;!-- Content goes here --&gt;
    </div> &lt;!-- container --&gt;
&lt;/body&gt;
&lt;/html&gt;


Then you might have different subpages which actually use the same basic structure.

Now you can use PHP to include separate files for every area of that template, but
I always felt like this was a suboptimal solution.

So the idea is to put some kind of markers into the base template which can be extended from child
templates. We'll call it "main_template.php". An example could look like this:


main_template.php:

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
&lt;html&gt;
&lt;head&gt;
&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;
    &lt;title&gt;

        &lt;? start_block_marker('title') ?&gt;
            Dan's Music Store
        &lt;? end_block_marker() ?&gt;

    &lt;/title&gt;

    &lt;? start_block_marker('extra_head') ?&gt;
        &lt;link rel="stylesheet" href="css/base.css" type="text/css" media="all" /&gt;
    &lt;? end_block_marker() ?&gt;

&lt;/head&gt;
&lt;body id="body"&gt;
    <div id="container">

        &lt;? start_block_marker('content') ?&gt;
            <h1>Welcome to the Dan's Music Store</h1>
            <p>Instruments from all over the world</p>
        &lt;? end_block_marker() ?&gt;

    </div> &lt;!-- container --&gt;
&lt;/body&gt;
&lt;/html&gt;


If you include just this, essentially you would get the same output as in the first example, because
no special block content has been assigned yet.

To use this file as a base template for different content, you have to use the extend() function
and start overriding the blocks of the base template. Let's call this one "guitars.php". It will be a
section template which includes some extra content for the guitar section of our music store.


guitars.php:

&lt;? extend('main_template.php') ?&gt;

    &lt;? startblock('title') ?&gt;
        &lt;?= get_extended_block() ?&gt;
        - Guitars
    &lt;? endblock() ?&gt;

    &lt;? startblock('extra_head') ?&gt;
        &lt;?= get_extended_block() ?&gt;
        &lt;link rel="stylesheet" href="css/guitars.css" type="text/css" media="all" /&gt;
    &lt;? endblock() ?&gt;

    &lt;? startblock('content') ?&gt;
        <h2>Look around!</h2>
        <p>Such a fine selection of Guitars!</p>
    &lt;? endblock() ?&gt;

&lt;? end_extend() ?&gt;


With extend('filename'), you tell this template which base template it should extend. You need to wrap
this file up with a call to &lt;? end_extend() ?&gt; to make the magic work.

You can call get_extended_block() to inherit / receive the content of the parent block,
which is useful for adding additional data to the base template.

In this example it's used to add a second part to the &lt;title&gt; - tag and to add an additional stylesheet.

Now we would include "guitars.php" instead of "main_template.php".

The output would look like this*:


<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
&lt;html&gt;
&lt;head&gt;
&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;
    &lt;title&gt;

        Dan's Music Store
        - Guitars

    &lt;/title&gt;

                &lt;link rel="stylesheet" href="css/base.css" type="text/css" media="all" /&gt;
            &lt;link rel="stylesheet" href="css/guitars.css" type="text/css" media="all" /&gt;

&lt;/head&gt;

&lt;body id="body"&gt;
    <div id="container">

                <h2>Look around!</h2>
        <p>Such a fine selection of Guitars!</p>

    </div> &lt;!-- container --&gt;
&lt;/body&gt;
&lt;/html&gt;


*I fixed the indentation a little

So now we have the extra content for the title and the head. The body has been overwritten by
the content of "guitars.php".

Then we need a page where we display the specific guitars. We'll create a file
'destroyer_guitar.php'. It will extend the "guitar.php" - file. Of course the contents of this file
will probably be dynamic in your case and not only a file for a specific guitar, but this is an example,
mkaaaaay?

destroyer_guitar.php:

&lt;? extend('guitars.php') ?&gt;

    &lt;? startblock('title'); ?&gt;
        &lt;? get_extended_block() ?&gt;
        - Destroyer ZX80
    &lt;? endblock() ?&gt;

    &lt;? startblock('content') ?&gt;
        <h1>Destroyer ZX80</h1>
        <p>A most excellent heavy metal Axe.</p>
        <p>Available in the following sizes:</p>
        <ul>
            <li>Small</li>
            <li>Large</li>
            <li>Troll</li>
        </ul>
    &lt;? endblock() ?&gt;

&lt;? end_extend() ?&gt;


So here we once more replace the content with something different. The 'content' - data will
overwrite the content from "guitars.php" and "main_content.php". If we wanted to preserve it, we
could have left the content block out or could have inserted &lt;? get_extended_block() ?&gt; somewhere.
Then the content from "guitars.php" would appear in that spot in the main template.

We did this for the 'title' - block, which inherits the data from the base templates.

If we would include "destroyer_guitar.php" now instead of "main_template.php" or "guitars.php", the
output would look like this:


<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
&lt;html&gt;
&lt;head&gt;
&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;
    &lt;title&gt;

        Dan's Music Store
        - Guitars
        - Destroyer ZX80

    &lt;/title&gt;

                &lt;link rel="stylesheet" href="css/base.css" type="text/css" media="all" /&gt;
            &lt;link rel="stylesheet" href="css/guitars.css" type="text/css" media="all" /&gt;

&lt;/head&gt;
&lt;body id="body"&gt;

    <div id="container">

                <h1>Destroyer ZX80</h1>
        <p>A most excellent heavy metal Axe.</p>
        <p>Available in the following sizes:</p>
        <ul>
            <li>Small</li>

            <li>Large</li>
            <li>Troll</li>
        </ul>

    </div> &lt;!-- container --&gt;
&lt;/body&gt;
&lt;/html&gt;


... now isn't that just beautiful? :)


CAUTION:

EVERY block within the inheritance hierarchy will be executed ONCE -
wether its contents will be used or not.

That means that if some base template block contains anything, it
will always be executed, whether its output will be used or not.

If this calculation would be too expensive, there is a function you can call to check
if the current block's content is required or if it only will be overridden by the child templates
anyways. Call block_rendering_neccessary() to find out if the block you're currently crafting will
be rendered to avoid unneccessary computation.

like this:

&lt;? startblock('weather') ?&gt;
    &lt;? if (block_rendering_neccessary()): ?&gt;
        &lt;?= simulate_global_warming_effects() ?&gt;
    &lt;? endif; ?&gt;
&lt;? endblock() ?&gt;


You could also check django's template inheritance documentation for another example.
Django's template inheritance was my inspiration - actually I pretty much copied its functionality.
I hope they don't mind.

http://www.djangoproject.com/documentation/templates/#template-inheritance



That's it for now. If you have questions, ideas or problems, please write me at daniel AT dornhardt.com.