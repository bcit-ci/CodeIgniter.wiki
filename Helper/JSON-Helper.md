The JSON helper is a simple interface to the Pear Services_JSON class created by Michal Migurski, Matt Knapp, and Brett Stimmerman.

Only two functions exist, json_encode and json_decode.  Both functions take one parameter, the data to be encoded/decoded.

Once data is encoded, it is decoded in Javascript as so (javascript brackets should be parentheses):
[code]
//PHP
$data['encoded_data'] = json_encode($my_data);
$this->load->view('my_view', $data);

//Javascript
eval["var decoded_data = " + &lt;?php echo $encoded_data; ?&gt;];
[/code]

Save the two attached files to your system/helpers directory.  Load it like any other helper:
[code]$this->load->helper('json');[/code]

[[File:json_helper.php]]
[[File:JSON.php]]