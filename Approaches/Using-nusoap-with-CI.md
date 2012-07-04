[[Category:Approaches]]
This is how I used the nusoap client library within CI.

First I download nusoap:

[url]http://sourceforge.net/project/downloading.php?group_id=57663&use_mirror=internap&filename=nusoap-0.7.3.zip&12547277;[/url]

I opened the zip file &#40;nusoap-0.7.3.zip&#41; and copied the lib folder to my [i]application/libraries[/i] folder.

I renamed the lib folder: [quote]application/libraries/[strong]lib[/strong][/quote] to [quote]application/libraries/[strong]nusoap[/strong][/quote]

Now I have a function in my controller called [color=green]soap_test[/color].

Code:
[code]
class MyController extends Controller {
     function test_soap(){
         require_once(APPPATH.'libraries/nusoap/nusoap'.EXT); //includes nusoap
         // Same as application/libraries/nusoap/nusoap.php
         $n_params = array('name' => 'My Name', 'email' => 'my@email.adr');
         $client = new nusoap_client('http://server.com/soap/server.php');
         $result = $client->call('soapMethod', $n_params);
         echo $result;
     }
}
[/code]