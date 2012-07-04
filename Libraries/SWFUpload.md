[[Category:AJAX]]
[[Category:Form]]
[[Category:FLASH]]

Here is how to implement SWFUpload with CI 1.5x

In your controller, specify "Filedata" as the field name in the do_upload function:

[code]
$this->upload->do_upload('Filedata')
[/code]

In you mimes.php file, add 'application/octet-stream' for all allowed image formats 

[code]
'gif'    =>    array('image/gif', 'application/octet-stream'),
'jpeg'    =>    array('image/jpeg', 'image/pjpeg', 'application/octet-stream'),
'jpg'    =>    array('image/jpeg', 'image/pjpeg', 'application/octet-stream'),
'jpe'    =>    array('image/jpeg', 'image/pjpeg', 'application/octet-stream'),
'png'    =>    array('image/png',  'image/x-png', 'application/octet-stream'),
[/code]

- Slith
The Seventh Letter/Iron Eye