An extension to CI_Input to add support for uploaded files.

Extension parses the $_FILES array to reorder the array for better integration with Code Igniter's CI_Upload library.

Usage:

[code]
$file = $this->input->file&#40;"user_file"&#41;;
[/code]

[[File:SM_Input.zip]]