Introduction

DX Auth is an authentication library for Code Igniter. It’s goal to enable you to easily include secure and easy to use authentication library to your project, while giving you the flexibility to choose from simple authentication system to full fledged authentication system.

DX Auth is also build with internationalization in mind, so every string is available in language file. (Except the examples because that is your code, not the library).

It’s based on CL Auth 0.2.5 beta developed by Jason Ashdown.

What is the feature of DX Auth?

  * Basic auth (Login, logout, register, change password).
  * Remember me.
  * Login using username or email address or both (depend on config settings).
  * Forgot password.
  * Ban user.
  * Last login IP address and time (optional).
  * Email activation (optional).
  * User Profile &#40;optional&#41;.
  * Role based (admin, user, moderator, etc). Inheritance also supported (optional)
  * Restrict page based on URI and role (optional).
  * Custom permission for each role (optional).
  * Login attempt (optional). You can use this to display catpcha after specified try to login to prevent bot.
  * Event feature (For example: You can put your own code like PM welcome message after user activated, etc).
  * Captcha (optional, native and reCAPTCHA is available).
  * Simple admin panel (So you can customize it, include it into your own admin panel, or delete if you don’t need it).
  * Most of the feature is optional, means you can turn it off in config file, delete it, or just don’t use it.


What is changed since CL Auth 0.2.5

If you are ever using CL Auth before, you might want to know what’s changed since CL Auth 0.2.5

  * Bug fixes.
  * Add and change function.
  * Changed code structure.
  * Group changed to role.
  * Compatible with CI bundled session without hacking it.
  * Added language file for internationalization.
  * All function named lower_case instead of camelCase.
  * Source code writing following CI User guide.
  * Commented source code so you can follow along.
  * Code Igniter style user guide with detailed explanation.
  * And other that i don’t remember smile.

DX Auth is tested in CI 1.7.0, but should be working for above version.


Documentation (very well documented)
http://dexcell.shinsengumiteam.com/dx_auth/


Original forum thread:
http://codeigniter.com/forums/viewthread/98465/


Simple example:
http://dexcell.shinsengumiteam.com/dx_auth/examples/simple.html