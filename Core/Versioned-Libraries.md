[[Category:Libraries]]

[[Category:Versioning]]

As of Code Igniter v1.4.0, any library can be overridden by a custom one stored within the application/libraries folder. CI uses two different methods for loading libraries.

[h3]System Libraries[/h3]
While you can provide your own version of the system-dependent libraries, CI loads the class file directly. This means that versioning (as discussed here) isn't supported. This is in contrast to how it loads all other libraries.

[h3]On-demand Libraries[/h3]

Code Igniter comes with various libraries that you can use on-demand. You can also supply your own libraries on a per-application basis. When you request a library, by calling:

[code]
$this->load->library('samplelib');
[/code]

CI first checks to see if a [b]method[/b] is defined for loading that library. In this case, it will look for a method called _init_samplelib() within your application controller (although this isn't documented in the User Guide yet).

If it doesn't find that, it will search for a [b]file[/b] within application/init called "init_samplelib" (with EXT as the extension).

The advantage of both of these techniques is that you can then load a library with [i]any name that you desire[/i]. Why is this cool? Because it simplifies [b]version management[/b].

With a growing community and access to new tools for distributing add-ons for Code Igniter, versioning is going to become really important.

[h3]Adding a Version Number[/h3]

Code Igniter has a version number. Why not libraries (and plugins, etc.). They evolve as bugs are fixed and new features are added, and it can be difficult to know which version is currently installed.

One option is to attach the version number to the library file. Here we have two versions of the same library installed, and we can choose to load one or the other.

[code]
application/libraries/SampleLib-1.0.php
application/libraries/SampleLib-1.3.php
[/code]

Since you [i]need[/i] to use an init method or file to load a library in the first place, this is where you'll specify the version number you want.

Hard-coding the version number in the init method or file:
[code]
include_once(APPPATH.'libraries/SampleLib-1.0'.EXT);
[/code]
... or loading from a configuration parameter:
[code]
$vers = $this->config->item('samplelib_version');
include_once(APPPATH."libraries/SampleLib-$vers".EXT);
[/code]