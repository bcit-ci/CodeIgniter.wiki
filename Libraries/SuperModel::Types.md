[[Category:Libraries::SuperModel]]

The following are the pre-defined types and controls defined. See [[SuperModel::CustomTypes]] for information on creating custom types/controls. See [[SuperModel::Fields]] for values that are applicable to all field types.

[em]Any unrecoginized types will be defaulted to text.[/em]

[h3]header[/h3]

Defines a fieldset <legend> tag. Takes only label as a parameter. 

[em]If a <fieldset> tag has already been opened, it is closed first. SuperModel has special code to detect when a <fieldset> is used, and will automatically close it at the end of the form.[/em]

Example:

[code]
  'details' => array(
    'label' => 'Account Details',
  ),
[/code]

Sample output:

[code]
<fieldset>
<legend id="user_model_details">Account Details</legend>
[/code]


[h3]text[/h3]

A basic text box. 

Basic parameters: label, rules (see [[SuperMode::Types::Rules]]), 

Other parameters:

[b]$size[/b] is the HTML size= parameter. Optimally, this would be specified with CSS (so presentation logic wouldn't need to be here) but since (1) not all browsers support all CSS options, and (2) you are not forced to use CSS with SuperModel, it is specified here. 

If a rule for max_length is specified, then the html maxlength= tag automatically gets this value. This is a bit of a hack, but simplifies fields definition.

Example:
[code]
  'username' => array( 
     'label' => 'User name',
     'type' => 'text',
     'size' => 25,
     'rules' => 'required|max_length[25]',
  ),
[/code]

Outputs:

[code]
<div id="user_model_username_container" class="form_field_container">
    <div class="form_field_label"><label for="user_model_username">User name</label></div>
    <div class="form_field_control">&lt;input name="name" value="" maxlength="25" size="15" id="user_model_username" type="text"&gt;</div>
    <div class="form_field_footer"></div>
</div>
[/code]

[h3]password[/h3]

Exactly the same as [b]text[/b], but outputs as an HTML password input (characters are hidden). 

[h3]textarea[/h3]

A basic text area. 

Basic parameters: label, rules (see [[SuperMode::Types::Rules]]), 

Other parameters:

[b]$rows[/b] and [b]$cols[/b] specify the HTML size of the box.


[h3]checkbox[/h3]

not done yet

[h3]radio[/h3]

not done yet

[h3]select[/h3]

[h3]submit[/h3]

A submit button to submit the form. By default this value is not stored, but this can be overridden using the [b]$store[/b] boolean option. 

By default, no label will be used unless you specify one.

[b]$value[/b] is the text of the button. 

[h3]static[/h3]

Simply outputs the raw value as loaded from the database.

Parameters: label

[h3]hidden[/h3]

A hidden field passed along with the form.

[h3]calculated[/h3]

in progress

So far, allows:

[code]
  'fullname' => array(
    'type' => 'calculated',
    'label' => 'Full Name', 
    'query' => 'CONCAT(first_name, " ", last_name)',
  ),
[/code]

This is useful for lists (see [[SuperModel::API::GetList]]). 

[h3]serverside[/h3]

A field with a value stored in the database, but never presented on the client side. Good for adding extra fields to a record, such as their user ID. Using 'serverside' allows the value to be added in the controller, and stored into the database, but it is impossible for the user to modify or even see the value from the client side. If done with a hidden field, they could forge a form and submit their own modified value.

See [[SuperModel::API]] for information on how to set this value.

[h3]content[/h3]

Static content. Useful for providing help text in the form, or anything else that should show up along with the form controls.

Parameters: label

[b]$value[/b] represents the text to output.