1. Download Doctrine into the application/libraries folder.

[code]
cd /path/to/ci/install/
svn co http://svn.doctrine-project.org/tags/1.1.0-RC1 system/application/libraries/doctrine
[/code]

This should download the entire doctrine project with tools, vendor and docs directories. This will allow you to run the command line out of the `sandbox` directory. If you're running off a different release or have a different directory structure at the very least you need the following Doctrine files:

[code]
system/application/libraries/doctrine/lib/Doctrine.php
system/application/libraries/doctrine/lib/Doctrine/
[/code]