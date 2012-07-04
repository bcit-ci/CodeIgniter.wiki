[b]Current Version:[/b] 0.6
[b]Forum Thread:[/b] [url=http://codeigniter.com/forums/viewthread/144755/]http://codeigniter.com/forums/viewthread/144755/[/url]
[b]Project on Google Code:[/b] [url=http://code.google.com/p/a3m/]http://code.google.com/p/a3m/[/url]
[b]Author's web:[/b] [url=http://www.sirwan.me/a3m]http://www.sirwan.me/a3m[/url]
[b]Demo:[/b] [url=http://it.euphoriatwentythree.com/projects/a3m/]See A3M Demo[/url]

[h2]Description[/h2]
A3M is a CodeIgniter Module that leverages on bleeding edge web technologies like OpenID and OAuth to create a user-friendly user experience for Account Authentication & Authorization.

[h2]Key Features[/h2]
[b]1.[/b]  Signin/Signup with Facebook, Twitter and OpenID (Google, Yahoo, AOL, MySpace, Others)
[b]2.[/b]  Traditional Sign Up, Sign In (with remember me) and Sign Out
[b]3.[/b]  Manage Account/Profile Details (including Profile Picture)
[b]4.[/b]  Manage Linked Accounts
[b]5.[/b]  Forgot/Reset Password for native accounts
[b]6.[/b]  reCAPTCHA support
[b]7.[/b]  SSL support
[b]8.[/b]  Language file for i18n (plus all the necessary i18n tables, country, language, ip to country, etc)
[b]9.[/b]  Semantic XHTML views

[h2]Design Goals[/h2]
[b]1.[/b]  User Experience ([url=http://it.euphoriatwentythree.com/projects/a3m/]See A3M Demo[/url])
[b]2.[/b]  Create code that is easily re-purposed - loosely coupled and follows CI PHP Style Guide
[b]3.[/b]  Adhere to security best practices - salt hash, sql injection, xss
[b]4.[/b]  Proper MVC separation (working with and without CI's Modular extensions by wiredesignz)
[b]5.[/b]  Reduce code bloat - by reused CI Core code as far as possible, form_validation, sessions, etc
[b]6.[/b]  Optimal performance - Minimal autoloading, don’t xss_clean for no good reason, etc
[b]7.[/b]  Configurable via config file - if it’s not in there it’s was likely a design decision
[b]8.[/b]  Degrades gracefully - Everything is built layer by layer, CSS and JS are optional and can be stripped away and everything work the same.

[h2]Development Roadmap[/h2]
[b]1.[/b]  AJAX validation on client side - Will be built using JQuery but since the code is well separated you can throw it away easily if you don’t want this
[b]2.[/b]  Signin/Signup with Facebook, Twitter and OpenID (google, yahoo, etc) (done)
[b]3.[/b]  Flexible Authorization access control based on roles and permissions
[b]4.[/b]  Change password, email and username (done)

Caveat: This module uses query strings. This might be controversial but I really honestly think not using GET totally is quite inflexible. I always settle for a mixture of segment based and GET. With that said, if you’re a segment based purist the code should be easily modified to remove GET. The other one is that I’m using CI Sessions, I love it! I did modify its certain short comings but it’s does the Session job well (and secure) imo.

Much work went into this and you free to use it as you please. All I ask is that you contribute back any bugs fixes, improvements and other thoughts you have so that we can keep improving this module. This is still unfinished work and i’m just upload it early to get feedback from the community.

Download Package

Installation Steps
1. Download, extract, upload the ‘a3m’ folder
2. Run sql script a3m/a3m.sql
3. Config your database connect
4. In module config, turn on reCAPTCHA (optional)
5. In module config, turn on SSL (optional)

[h2]Change Log[/h2]
[h3]v0.6[/h3]
[b]1.[/b] Linked Accounts
[b]2.[/b] OAuth Server (with OAuth Test Client)
[h3]v0.5[/h3]
[b]1.[/b] Some minor bug fixes. TBH i forgot to log what i changed but the good news is that as of v0.5. my code is under internal version control (subversion)
[b]2.[/b]Account pages 
   - Account Settings - change email, fullname, firstname, lastname, dateofbirth, gender, postcode, country, language, timezone
   - Change Password
   - My Profile - change username, change profile picture
   - Linked Accounts (to do in v0.6)
[b]3.[/b] Forgot password
[h3]v0.4[/h3]
[b]1.[/b] Total ‘refactor’ of codes. Reorganization of codes
[b]2.[/b] Sign in with Google, Yahoo!, AOL, Twitter, MySpace, Facebook and any OpenID Provider
[b]3.[/b] Not yet done: forget password, verify email, account management. (to do in v0.5)
[h3]v0.3[/h3]
[b]1.[/b] Uses phpass to hash passwords
[b]2.[/b] Signin with Google, Yahoo, AOL, MySpace and OpenID
   - with support for SREG, AX and PAPE

[[Category:Libraries::Authorization]]
[[Category:Libraries::Authentication]]
[[Category:Contributions::Libraries::Authentication]]