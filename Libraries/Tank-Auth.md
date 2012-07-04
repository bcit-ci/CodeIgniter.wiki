<p>Tank Auth is an authorization library for PHP-framework CodeIgniter. It's based on <a href="http://dexcell.shinsengumiteam.com/dx_auth/">DX Auth</a>, althouth the code was seriously reworked.</p>
<h3>Features</h3>
<p>The key points of the library are:</p>
<h4>It's simple</h4>
* Basic auth options (login, logout, register, unregister).
* Very compact (less than 20 files and 4 DB-tables).
* Username is optional, only email is obligatory.

<h4>It's secure</h4>
* Using <a href="http://www.openwall.com/phpass/">phpass</a> library for password hashing (instead of unsafe md5).
* Counting login attempt for bruteforce preventing (optional). Failed login attempts determined by IP and by username.
* Logging last login IP-address and time (optional).
* CAPTCHA for registration and repetitive login attempt (optional).
* Unactivated accounts and forgotten password requests auto-expire.

<h4>It's easy to manage</h4>
* Strict MVC model: controller for controlling, views for representation and library as model interface.
* Language file support.
* View files contain only necessary HTML code without redundant decoration.
* Most of the features are optional and can be tuned or switched-off in well-documented config file.

<h4>It's full featured</h4>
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

<p><a style="font-size: 1.2em;" href="tank_auth.zip">Download Tank Auth 1.0.1</a></p>