[h3]Wiki Categories[/h3]
[[Category:Ajax applications::Todo List]]
[[Category:Contributions::Applications::Todo List]]
[[Category:Tutorials::Todo List]]

[h3]Full article[/h3]
<p> <a href="http://www.okadadesign.no/blog/?p=518">Ajax Todo List system with Codeigniter Part 1</a></p>
<p><a href="http://www.okadadesign.no/blog/?p=566">Ajax Todo List system with Codeigniter Part 2</a></p>
<p><a href="http://www.box.net/shared/6bxtknv65b">Download Files Part 1</a></p>
<p><a href="http://www.box.net/shared/r2y5d3xf9i">Download Files Part 2</a></p>
<p> <a href="http://www.merchantos.com/tour/point-of-sale-features/">POS Retail Software</a></p>

<h3>Ajax Todo List system with Codeigniter Part 1</h3>
I am going to write how to create an ajax message/todo system with Codeigniter. All the following features will be done with Ajax. And the message will be stored in a database.

There will be Todo list and Completed list loaded with jquery.

Adding a todo list without page reload.

Clicking a link in a todo list will change to a completed list.

The list clicked will slide up and removed. The completed list will fade out and fade in with a new list added from todo list.

There will be the same button in a completed list. This will change the status from complete to todo. It will slide up and removed. Todo list will fade out and in with a list from the completed list.

Delete button will be added in completed lists. When you click this, it will be removed from the database and it will slide up and removed.

<p class="aligncenter ">
<a href="http://www.okadadesign.no/blog/wp-content/uploads/2010/01/messageoverview1.jpg"><img src="http://www.okadadesign.no/blog/wp-content/uploads/2010/01/messageoverview1-300x135.jpg" alt="" title="messageoverview" width="300" height="135" class="aligncenter size-medium wp-image-526" /></a><br />(click to enlarge)</p>


<p>There will be three parts to develop this system.</p>

Setting up Codeigniter and BackendPro.

Create message system with codeigniter. It should work without js.

Add jquery ajax.

<p>It will be too long to cover all of these. I will cover the first two in this entry and the last one will be the next time.</p>
<p>You can find a quite few login systems in Codeigniter wiki. So far I like <a href="http://www.kaydoo.co.uk/backendpro/user_guide/index.html">BackendPro</a> and <a href="http://pyrocms.com/">Pyrocms</a>. I will use <a href="http://www.kaydoo.co.uk/backendpro/user_guide/index.html">BackendPro</a> for the login system. </p>

<h3>Setting up</h3>
<p><a href="http://codeigniter.com/downloads/">Download Codeigniter</a> ,<a href="http://www.kaydoo.co.uk/projects/backendpro">BackendPro</a> and  install them. You can find here <a href="http://www.kaydoo.co.uk/backendpro/user_guide/general/install.html">how to install the BackendPro</a>.</p><p>However this is what I did on my localhost. I am using XAMPP.</p>

Create a folder called ci_bep like this C:\xampp\htdocs\ci_bep.Unzip the Codeigniter in this folder. 

Unzip the BackendPro and move all the folders in  C:\xampp\htdocs\ci_bep as well.

Create a database called ci_bep or any name as you like.

Go to http://127.0.0.1/ci_bep/install/ or http://localhost/ci_bep/install/ and proceed the installation process.

Enter your database details, User account and reCAPTCHA information if you wish. You can get your <a href="http://recaptcha.net/whyrecaptcha.html">public and private key here</a>. I am not using this in this tutorial so you can skip it if you like.

Click INSTALL BACKENDPRO at the bottom. That's it.

Use your email and password which you entered during the installation to login the BackendPro.

...
...
...

<h3><a href="http://www.okadadesign.no/blog/?p=518">Read more</a></h3>