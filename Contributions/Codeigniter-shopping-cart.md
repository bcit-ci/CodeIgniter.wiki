[h3]Wiki Categories[/h3]
[[Category:Contributions::Applications::E-Commerce]]
<h2>Kaimono Kago v1.1a Beta</h2>
<img src="http://www.okadadesign.no/blog/wp-content/uploads/2010/04/shopping_cart1.jpg" alt="" title="shopping_cart" width="200" height="200" style="float:left; padding: 0 20px 20px 0; " />This shopping cart is built on Codeigniter. We use BackendPro for the administration and Ajax file manager for file management.

<a href="http://sourceforge.net/donate/index.php?group_id=314447"><img src="http://images.sourceforge.net/images/project-support.jpg" width="88" height="32" border="0" alt="Support This Project" /></a>

<h3>Some Features</h3>
<ul>
<li>Email order notice to admin and cutomer</li>
<li>Admin login, forgot password function</li>
<li>Admin Event calendar</li>
<li>Admin Page management</li>
<li>jQuery Drop-down site menu</li>
<li>Different types of slideshow</li>
<li>Admin Product management</li>
<li>Customerr News letter subscription</li>
<li>Customer Login system</li>
<li>Customer management</li>
<li>Admin File management</li>
<li>Admin Menu management</li>
<li>Admin Order management</li>
<li>Admin Ajax messages</li>
<li>And more ...</li>
</ul>

<h3>How to install</h3>
If you are installing Kaimono Kago on your laptop/desktop, you need XAMPP,  WAMP or PHP/Apache installed on your computer. 

Download the latest version. Unzip it in your server. Transfer the folder in the htdocs, if you are using XAMPP or www if you are using WAMP. 
<a href="https://sourceforge.net/projects/kaimonokago/" target="_blank">Download Files</a>

Create a database called "kaimonokago" through PHPmyadmin. 

You can find db in a sql folder. Import the sql zip file in PHPmyadmin.

Modify system/application/config/config.php and database.php to suit you.

config.php
$config['base_url'] = "http://127.0.0.1/kaimonokago/";


database.php
$db['default']['hostname'] = "localhost";
$db['default']['username'] = "root";
$db['default']['password'] = "";
$db['default']['database'] = "kaimonokago";


Login at http://127.0.0.1/kaimonokago/index.php/auth/login
or http://localhost/kaimonokago/index.php/auth/login
login email: admin@gmail.com
password: admin

Strongly recommended <a href="http://www.okadadesign.no/blog/?p=1701#addpw">to add password in Ajax filemanagement</a>. 
<h4><a href="http://www.okadadesign.no/blog/?p=665">Read Article</a></h4>

<a href="http://www.okadadesign.no/blog/?page_id=1712">READ DETAILS OF UPDATE LOG</a>
<h3>Related articles</h3>
<p><a href="http://www.okadadesign.no/blog/?p=1572">Shopping cart v1.1 Part 17: Newsletter</a></p>
...
(many articles about this)
...
<p><a href="http://www.okadadesign.no/blog/?p=1090">Shopping cart v1.1 Part 8: customers  module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=1057">Shopping cart v1.1 Part 7: orders  module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=970">Shopping cart v1.1 Part 6: products  module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=995">Shopping cart v1.1 Part 5: subscribers module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=956">Shopping cart v1.1 Part 4: pages module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=872">Shopping cart v1.1 Part 3: menus module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=677">Shopping cart v1.1 Part 2: categories module</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=665">Shopping cart v1.1 Part 1: Codeigniter  + BackendPro</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=402">Shopping cart v1.0 code updates</a></p>



<h2>Shopping cart v1.0(Older version)</h2>
<h2>Background and Credits</h2>
I learnt Codeigniter from a book <a href="http://www.amazon.com/Professional-CodeIgniter-Thomas-Myer/dp/0470282452/ref=sr_1_2?ie=UTF8&s=books&qid=1257891007&sr=8-2">"Professional Codeigniter" by Mr. Thomas Myer.</a>

I started learning PHP at the beginning of 2009 and read a couple of good books about PHP and I had basic knowledge but not practical experience of PHP.

Professional Codeigniter was delightful to read. I have learnt a lot from the book. I highly recommend the book if you are a beginner and want to learn CI in practical ways.

Especially I enjoyed it in three ways.
1. There are some bugs which could not make it for the final edition. But I am glad that it did not make it. Because fixing these taught me more than I expected. I used the <a href="http://p2p.wrox.com/book-professional-codeigniter-isbn-978-0-470-28245-8-414/"> book forum</a>, CI forum and Stackoverflow to solve the problems.

2. Reading a book which teachs you how to create one applicatoin, in this case is shopping cart, is the best way for me to learn PHP and CI. 

3. While I was reading the book, I wanted to change the application in my way. And this was again good learning for me.

I recommend the book and read through it to understand fully.      

I obtained <a href="http://p2p.wrox.com/book-professional-codeigniter-isbn-978-0-470-28245-8/74799-what-license-shopping-cart-sample-codes.html">a permission from the author</a> and I'd like to add my version of updated code here.

<h2>What are updated?</h2>
<h3> Fixed ALL the bugs in front-end and back-end. (hopefully)</h3>
As I stated it before the author's final code did not make the printed edition. So there are some mistakes and typos. So I corrected as much as possible. I don't say that it is complete, but nearly.

<h3> Added captcha to newsletter subscribe.</h3>
I wrote a small post <a href="http://www.okadadesign.no/blog/?p=384">here</a> about it.

<h3>Added a contact page with captcha.</h3>

<h3>Updated to CI 1.7.2</h3>
<p>It seems the original code was developed with 1.6 or so. I updated to 1.7.2.</p>

<h3>Changed to jQuery</h3>
<p>Original code had Prototype for javascript. I migraged to jQuery.</p>

<h3>Added a nudge menu to the front-end</h3>
<p>Once I added jQuery, there are many menus I could add. However I just chose <a href="http://davidwalsh.name/dw-content/jquery-link-nudging.php">David Walsh's nudge menu for the front sub-menu.</a></p>

<h3>Random feature products images have a link to product page</h3>
<p>There are random feature products on the right column. I added links to individual product pages.</p> 

<h3>Changed admin/products to show more details including category names</h3>
<p>Products page shows more details</p>
<h3>Search function does not pick up inactive products</h3>
<h3>Added table-sort function (jQuery) to all the backend pages</h3><p>This enables to sort in both ways, including show rows (10, 20, 30, etc) as well.
I used <a href="http://datatables.net/index">jQuery Data tables</a> plugin for this.
<h3>Scroll to top</h3>
<a href="http://www.okadadesign.no/blog/?p=48">Here is how.</a>

<h3>And more</h3>
<p>I changed other small items which I don't remember.</p>

<h2>Original code</h2>
<a href="http://www.wrox.com/WileyCDA/Section/id-105001.html">Wrox.com</a>

<h2>Download</h2>

<a href="http://www.box.net/shared/8svdaaay28">Click here to take you to download v1.0</a>
<a href="http://www.okadadesign.no/blog/?page_id=1061">Download Page for v1.1</a>

<h2>Back-end</h2>
<p>http://127.0.0.1/codeigniter_shopping/index.php/welcome/verify</p>
<p>login name: admin<br />
password: admin</p>

<a href="http://www.okadadesign.no/blog">More articles</a>