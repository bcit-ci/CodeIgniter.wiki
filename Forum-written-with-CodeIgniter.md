after integrating a few different forums with CI via FAL and CI_Auth, and realizing that there was literally nothing released as far as forum native in CI...i decided to try and start one. Below is the source for the database, model and controller for what i have so far. attached below that is a link for everything including the views, javascript, and helpers. it's by no means finished, i've just been writing code for like a month straight and wanted to release it before i go on hiatus incase anyone wanted to extend to it or critique my coding style. 

*UPDATE*
a bug with a blank line after the config/forums.php which caused headers to be malformed has been fixed.

a live version can be found [url=http://chris.markup2go.com/dev/sites/cherry]here[/url]
The public source is currently outdated, i will be re-releasing with all the updates(avatars, signatures, email notifications/subscriptions/watching users posts...etc)

this would be my first set of released code, and its still in the early stages of development, this is more of a frame for it than anything else, though it is currently functional....so i'm definitely welcome to any corrections/comments/fixes.

secondly, a few thing's that i know it needs...



an acl: privilege levels are not currently implemented.
better styling: my css-fu isn't all that strong.


thirdly...the current features.
config: primarily to set table prefix, map a user table username/id field

it uses the bbcode_helper, along with smarkup jquery bbcode wysiwyg.

the post reply link use jquery to slide down for fast reply.

and...thats about it so far =\

to install set your user table, username column, userId column in the config/forums.php. set your auth system to set [code]$this->session->userdata('username')[/code] as the logged in users username, and [code]$this->sesion->userdata('id')[/code] as the users id, or modify the controller/model to use whatever method of session storing you're using.