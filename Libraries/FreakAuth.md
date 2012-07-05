[[[Image:FreakAuth_logo.jpg]]](http://www.4webby.com/freakauth/)

Well guys, after long... here we go!

## CURRENT RELEASED VERSION: [FreakAuth_light_1.1 - 2007-07-17](http://www.4webby.com/freakauth/downloads.html)


I released **FreakAuth_light** for all of you to enjoy (hopefully) and testing.

- [official website & downloads](http://www.4webby.com/freakauth/)

- [documentation](http://www.4webby.com/freakauth/documentation.html)

- [official forum](http://codeigniter.com/forums/viewthread/56647/)!

I also included a kinda **installation-checkin** in the release, so that you can make sure everything is set ok for FreakAuth_light to work, and work safely!

This release will be suitable for not extremely complex applications, where you will need to distinguish among:
- superadmin (full control of the API)
- admin (you can let him do what you want)
- registered users
- guests

## FreakAuth_light includes:

--------------------------------------------
**FRONTEND **

--------------------------------------------
- login/logout
- user registration
- forgotten password
- change password
- simple ACL with custom roles/permissions
---------------------------------------------
**ADMINISTRATION BACKEND**

---------------------------------------------
- list/detail/add/edit/del admins
- list(paginated)/detail/add/edit/del users
- an example on how to implement the backend with other controllers (i.e. blog posts ect.)
- a kinda advanced CRUD that let's you have custome user profile fields + validation rules in backend

---------------------------------------------
**EXTRAS**

---------------------------------------------
=> the applications uses nice **dynamic flash messages**!!

Let’s say that FreakAuth_light is much better in terms of performance than Auth that just for a login runs 9 queries!
And, more important, more secure!

Test it and post your feedbacks on the [official forum](http://codeigniter.com/forums/viewthread/47679/)!




## FAQ


Q. How do i configure (tweak) freakauth?
A. For configuring the system have a look at the file system/application/config/freakauth_light.php (is pretty commented)

Q. How do i customize my views?
A. For understanding how to customise your views, open the files in system/application/views/FreakAuth_light/template look at their content and try to understand it.

Q. After installing my home page redirects to freakauth, how do I change this?
A. In config/routes.php you can change the default controller

## Some links to forum posts on specific problems


- [Allowing users to access their profiles](http://codeigniter.com/forums/viewreply/234239/)
- [Putting login in every sidebar menu](http://codeigniter.com/forums/viewreply/232091/)
- [Putting login in every sidebar menu solution#2](http://codeigniter.com/forums/viewreply/232124/)
- [Changing appearance (customizing views)](http://codeigniter.com/forums/viewreply/231810/)
- [PHP4 Issues](http://codeigniter.com/forums/viewreply/231966/) (FreakAuth_light_1.0.2_Beta -> sorted in higher versions)
- [Display a menu to only certain user groups](http://codeigniter.com/forums/viewreply/231712/)
- [Making your own login page](http://codeigniter.com/forums/viewreply/230359/)
- [Possible captcha exploit and how to fix](http://codeigniter.com/forums/viewreply/229932/)
- [Session expires as soon as I load a new page](http://codeigniter.com/forums/viewreply/238149/)
- [Fatal error: Call to a member function on a non-object in C:\ci-test\system\application\libraries\Freakauth_light.php on line 1196](http://codeigniter.com/forums/viewreply/235101/) (FreakAuth_light_1.0.2_Beta -> sorted in higher versions)
- [How would I let levels 3 and 4 to access the admin console upon login?](http://codeigniter.com/forums/viewreply/237698/)
- [Redirect when to the URL that the user was originally trying to reach when the login page came up.](http://codeigniter.com/forums/viewreply/236158/)
- [Creating profiles that can be viewed by users using FreakAuth](http://codeigniter.com/forums/viewreply/236357/)
- [Is there a way to change login to use email instead of username?](http://codeigniter.com/forums/viewreply/245313/)

## RELATED PACKAGES


[[ FreakAuth-Vanilla integration -an auth lib and a forum engine-]]

## COMMUNITY UPDATES (unstable)


[[Unstable Updates]]

[[Category:Libraries::Authorization]]
[[Category:Libraries::Authentication]]

[[Category:Contributions::Libraries::Authentication]]