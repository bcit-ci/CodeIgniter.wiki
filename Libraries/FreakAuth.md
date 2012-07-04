[url=http://www.4webby.com/freakauth/][[Image:FreakAuth_logo.jpg]][/url]

Well guys, after long... here we go!

[h2]CURRENT RELEASED VERSION: [url=http://www.4webby.com/freakauth/downloads.html]FreakAuth_light_1.1 - 2007-07-17[/url][/h2]

I released [b]FreakAuth_light[/b] for all of you to enjoy (hopefully) and testing.

- [url=http://www.4webby.com/freakauth/]official website & downloads[/url]

- [url=http://www.4webby.com/freakauth/documentation.html]documentation[/url]

- [url=http://codeigniter.com/forums/viewthread/56647/]official forum[/url]!

I also included a kinda [b]installation-checkin[/b] in the release, so that you can make sure everything is set ok for FreakAuth_light to work, and work safely!

This release will be suitable for not extremely complex applications, where you will need to distinguish among:
- superadmin (full control of the API)
- admin (you can let him do what you want)
- registered users
- guests

[h2]FreakAuth_light includes:[/h2]
--------------------------------------------
[b]FRONTEND [/b]

--------------------------------------------
- login/logout
- user registration
- forgotten password
- change password
- simple ACL with custom roles/permissions
---------------------------------------------
[b]ADMINISTRATION BACKEND[/b]

---------------------------------------------
- list/detail/add/edit/del admins
- list(paginated)/detail/add/edit/del users
- an example on how to implement the backend with other controllers (i.e. blog posts ect.)
- a kinda advanced CRUD that let's you have custome user profile fields + validation rules in backend

---------------------------------------------
[b]EXTRAS[/b]

---------------------------------------------
=> the applications uses nice [b]dynamic flash messages[/b]!!

Let’s say that FreakAuth_light is much better in terms of performance than Auth that just for a login runs 9 queries!
And, more important, more secure!

Test it and post your feedbacks on the [url=http://codeigniter.com/forums/viewthread/47679/]official forum[/url]!




[h2]FAQ[/h2]

Q. How do i configure (tweak) freakauth?
A. For configuring the system have a look at the file system/application/config/freakauth_light.php (is pretty commented)

Q. How do i customize my views?
A. For understanding how to customise your views, open the files in system/application/views/FreakAuth_light/template look at their content and try to understand it.

Q. After installing my home page redirects to freakauth, how do I change this?
A. In config/routes.php you can change the default controller

[h2]Some links to forum posts on specific problems[/h2]

- [url=http://codeigniter.com/forums/viewreply/234239/]Allowing users to access their profiles[/url]
- [url=http://codeigniter.com/forums/viewreply/232091/]Putting login in every sidebar menu[/url]
- [url=http://codeigniter.com/forums/viewreply/232124/]Putting login in every sidebar menu solution#2[/url]
- [url=http://codeigniter.com/forums/viewreply/231810/]Changing appearance (customizing views)[/url]
- [url=http://codeigniter.com/forums/viewreply/231966/]PHP4 Issues[/url] (FreakAuth_light_1.0.2_Beta -> sorted in higher versions)
- [url=http://codeigniter.com/forums/viewreply/231712/]Display a menu to only certain user groups[/url]
- [url=http://codeigniter.com/forums/viewreply/230359/]Making your own login page[/url]
- [url=http://codeigniter.com/forums/viewreply/229932/]Possible captcha exploit and how to fix[/url]
- [url=http://codeigniter.com/forums/viewreply/238149/]Session expires as soon as I load a new page[/url]
- [url=http://codeigniter.com/forums/viewreply/235101/]Fatal error: Call to a member function on a non-object in C:\ci-test\system\application\libraries\Freakauth_light.php on line 1196[/url] (FreakAuth_light_1.0.2_Beta -> sorted in higher versions)
- [url=http://codeigniter.com/forums/viewreply/237698/]How would I let levels 3 and 4 to access the admin console upon login?[/url]
- [url=http://codeigniter.com/forums/viewreply/236158/]Redirect when to the URL that the user was originally trying to reach when the login page came up.[/url]
- [url=http://codeigniter.com/forums/viewreply/236357/]Creating profiles that can be viewed by users using FreakAuth[/url]
- [url=http://codeigniter.com/forums/viewreply/245313/]Is there a way to change login to use email instead of username?[/url]

[h2]RELATED PACKAGES[/h2]

[[ FreakAuth-Vanilla integration -an auth lib and a forum engine-]]

[h2]COMMUNITY UPDATES (unstable)[/h2]

[[Unstable Updates]]

[[Category:Libraries::Authorization]]
[[Category:Libraries::Authentication]]

[[Category:Contributions::Libraries::Authentication]]