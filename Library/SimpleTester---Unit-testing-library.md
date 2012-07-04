[[Category:Library]] | [[Category:Library::Community]] | [[Category:Library::Tests]]

SimpleTester is a testing library for CodeIgniter, wrapping the SimpleTest framework. 
[h3]Installation instructions[/h3]
[quote][b]1.[/b] Download SimpleTester 1.0 here: [[File:simpletester1.1.zip]]
[b]2.[/b] Unzip file to the application folder.
[b]3.[/b] Download the latest SimpleTest framework [url=http://simpletest.org/en/download.html]here[/url].
[b]4.[/b] Gunzip that file to application/libraries (a folder called “simpletest” should be created in application/libraries) 
[b]5.[/b] Add “simpletester” to autoloading libraries in config/autoload.php 
[b]6.[/b] Installation complete! Run your application. A small box should appear on the top right of the page, confirming that the default tests passed.
[b]7.[/b] Now you can check out the test file templates in application/tests, and the SimpleTester configuration file in config. Try to change a test in a template test file to see if the installation really works. By failing a test, a big red bar should appear on the top of the page. 
[b]8.[/b] Put all your test files in “application/tests”. Use the template files for a quicker start.[/quote]

If you haven't heard of the SimpleTest framework before, it's well worth a look: [url=http://simpletest.org/]http://simpletest.org/[/url]
[h3]Note for machines with IP != 127.0.0.1[/h3]

If you develop on a machine where PHP doesn’t see the server IP as 127.0.0.1, the tests won't run automatically in the default configuration. You must change the configuration file to allow the IP your development machine has.