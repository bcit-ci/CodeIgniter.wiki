Tank Auth is an authentication library for PHP-framework CodeIgniter. It's based on <a href="http://dexcell.shinsengumiteam.com/dx_auth/">DX Auth</a>, althouth the code was seriously reworked.

The key points of the library are:

<b>It's simple:</b>
  * Basic auth options (login, logout, register, unregister).
  * Very compact (less than 20 files and 4 DB-tables).
  * Username is optional, only email is obligatory.

<b>It's secure:</b>
  * Using <a href="http://www.openwall.com/phpass/">phpass</a> library for password hashing (instead of unsafe md5).
  * Counting login attempt for bruteforce preventing (optional). Failed login attempts determined by IP and by username.
  * Logging last login IP-address and time (optional).
  * CAPTCHA for registration and repetitive login attempt (optional).
  * Unactivated accounts and forgotten password requests auto-expire.

<b>It's easy to manage:</b>
  * Strict MVC model: controller for controlling, views for representation and library as model interface.
  * Language file support.
  * View files contain only necessary HTML code without redundant decoration.
  * Most of the features are optional and can be tuned or switched-off in well-documented config file.

<b>It's full featured:</b>
  * Login using username, email address or both (depending on config settings).
  * Registration is instant or after activation by email (optional).
  * "Remember me" option.
  * Forgot password (letting users pick a new password upon reactivation).
  * Change password or email for registered users.
  * Email can be changed even BEFORE account is activated.
  * Ban user (optional).
  * User Profile &#40;optional&#41;.
  * CAPTCHA support (CI-native and reCAPTCHA are available).
  * HTML or plain-text emails.


Tank Auth is tested in CI 1.7.0, but should be working for above version.


Library home:
[url]http://konyukhov.com/soft/tank_auth/[/url]


Download link:
[url]http://konyukhov.com/soft/tank_auth/tank_auth.zip[/url]


Project repository:
[url]https://sourceforge.net/projects/tankauth/[/url]


Forum discussion:
[url]http://codeigniter.com/forums/viewthread/110993/[/url]
[url="http://www.rushessay.com/"]Write My Essay[/url]
[url="http://www.ukulc.com"]Translater[/url]

Categories:
[[Category:Libraries::Authentication]]
[[Category:Contributions::Libraries::Authentication]]0