[[Category:Library::Community]] | [[Category:Library::Paypal]]
[h3]Introduction[/h3]
This library provides a neat and simple method to interface with PayPal and the PayPal Instant Payment Notification (IPN) interface. It requires the developer (that should be you) to understand the PayPal process and know the variables you want/need to pass to PayPal to achieve what you want.

[h3]Requirements[/h3]
PayPal_Lib requires CI 1.5.0.1 and higher and the [em]url[/em] and [em]form[/em] helpers to be loaded.

Distributed under [url=http://www.gnu.org/licenses/lgpl.html]LGPL[/url] by [url=http://aroussi.com/weblog]Ran Aroussi[/url] (based on the Paypal PHP class by [url=http://www.micahcarrick.com]Micah Carrick[/url]).

Extensive documentation is available in the download and [url=http://aroussi.com/ci/paypal_lib/]here[/url].
[h3]Download[/h3]
[[File:paypal_lib.zip]]

Cheers!

Ran Aroussi
[url=http://aroussi.com/weblog]Web Consultant & Entrepreneur[/url]

[h3]EDIT:[/h3]
Several people have had some problems getting the IPN function to work with this library. Gunther, Derek, Oscar, Joeles, and a guy from Japan were able to get it working. Here are the fixes:

[b][u]Controller:[/b][/u] paypal.php Around Line 90:
** Change: 
[code]$data['pp_info'] = $this->input->post();[/code]
** to: 
[code]$data['pp_info'] = $_POST;[/code]

[b][u]Library:[/b][/u] Paypal_Lib.php Around Line 153:
** Change:
[code]if ($this->CI->input->post())
        {
            foreach ($this->CI->input->post() as $field=>$value)
            { 
                $this->ipn_data[$field] = $value;
                $post_string .= $field.'='.urlencode(stripslashes($value)).'&'; 
            }
        }[/code]

** To:
[code]if (isset($_POST))
        {
            foreach ($_POST as $field=>$value)
            {       // str_replace("\n", "\r\n", $value)
                    // put line feeds back to CR+LF as that's how PayPal sends them out
                    // otherwise multi-line data will be rejected as INVALID

                $value = str_replace("\n", "\r\n", $value);
                $this->ipn_data[$field] = $value;
                $post_string .= $field.'='.urlencode(stripslashes($value)).'&';

            }
        } [/code]

If you are experiencing problem when testing this library on paypal sandbox with the following error log message  :
IPN Response from Paypal Server:
 HTTP/1.1 307 Temporary Redirect
Server: NS8.0.45.4
Location: https://www.sandbox.paypal.com/cgi-bin/webscr
Content Type: text/html
Cache Control: private
Connection: close

Please change Paypal_Lib.php around line 164 
[code]
$fp = fsockopen&#40;$url_parsed['host'],"80",$err_num,$err_str,30&#41;;
[/code] 
***to :

[code]
$fp = fsockopen&#40;'ssl://www.sandbox.paypal.com',443,$err_num,$err_str,30&#41;; 
[/code]