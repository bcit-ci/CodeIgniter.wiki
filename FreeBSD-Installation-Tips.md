For anyone else that's using the FreeBSD OS and its ports system to manage software instalations, I've created a CodeIgniter port for easy installation.
<br><br>
Full details can be found here: http://www.freshports.org/www/codeigniter/
<br><br>
With the ports system, package installation is as easy as:
<br><br>
cd /usr/ports/www/codeigniter && make install clean
<br><br>
The port does have some configuration knobs so you can choose your back-end database, whether an Apache config file should be installed and whether CI is installed on a production or development machine.
<br><br>
If anyone has suggestions for improving the port, please let me know. The current version of the port installs CI 1.5.4, but I've just submitted a new version of it to support CI 1.6.1.
<br><br>
Cheers,<br>
Greg Larkin