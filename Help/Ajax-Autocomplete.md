[[Category:Help::TipsAndTricks]]

Trick for implement easily an Autocomplete Ajax. [b]This requires jQuery![/b]

<b>Advantages!</b>

You dont need other plugin for use autocomplete
works whit all browsers
faster
customizable whit css
easy implementation in CI.


<b>Implementation</b>

In your <b>View:</b>Put this code for javascript.
[code]
function lookup(inputString) {
        if(inputString.length == 0) {
            $('#suggestions').hide();
        } else {
            $.post("http://site/controller/autocomplete/", {queryString: ""+inputString+""}, function(data){
                if(data.length >0) {
                    $('#suggestions').show();
                    $('#autoSuggestionsList').html(data);
                }
            });
        }
    }
    
    function fill(thisValue) {
        $('#id_input').val(thisValue);
        setTimeout("$('#suggestions').hide();", 200);
    }   
[/code]
<b>Explanation:</b>You use two funtions:

The first function named "lookup" is call in the the event onKeyUp from the inputbox. in this function you send to the controller the caracters what the user type.

The second function named fill, is call when the user select a item from the list shown for the ajax.

You can modify the number the caracters for go to search, adding to the else the first function (inputString.length > 1 or 2 or ....)


<b>Html objects.</b>
This its a example the divs and inputbox.

[code]
&lt;input name="name" id="id_input" type="text&gt;

<div id="suggestions">
    <img src="&lt;?=config_item('dir_img')?&gt;upArrow.png">
    <div class="autoSuggestionsList_l" id="autoSuggestionsList">    
    </div>
</div>
[/code] 


<b>Controller</b>
In the controller return the result whit an echo, in this echo you print a tag <li> for show the results, you can add the id and the value both.

[code]function autocomplete()
    {    
        $this->load->model('model','get_data');
        $query= $this->get_data->get_autocomplete();
        
        foreach($query->result() as $row):
        
        echo "<li>id ."\")'>".$row->ciudad."</li>";

        endforeach;    
    } 
[/code]

 echo "<li>id ."\")'>".$row->ciudad."</li>"; this the echo complete.. for any reason in the tag code here dont appear fine

Necessary use (\"" and "\") if the return is a string, for handled the white spaces in javascript.. example "house here"


<b>Model</b>
A query....
[code]
$this->db->select('field');
$this->db->where('fiedl3',1);
$this->db->like('field',$this->input->post('queryString'));
return $this->db->get('table', 10);    
[/code]


<b>Example</b>
http://yfrog.com/9hscreensnapzp

Enjoy!