[h3]Introduction[/h3]

This library has been provided by Leon Barrett (@leonbarrett) to provide a simple and clean way to interact with the PayPal NVP API. It builds upon concepts from the Code Igniter PayPal Library (v. 0.1) by [url=http://aroussi.com/ci/paypal_lib]http://aroussi.com/ci/paypal_lib[/url].

This library assumes that you have some prior knowledge of the PayPal API. More information can be found on the PayPal API reference pages.

It should be noted that this library isn't the magic answer to your PayPal solution, you will need to be comfortable with PHP, CI and the PayPal API!

[h3]Contents[/h3]

This package consists of the following files

Config > autoload.php - used to auto load the libraries and the helper | paypallib_config - used to hold your API credentails.

Controllers > demo.php - used to demonstrate using the library to display the balance of the current PayPal account.

Helpers > paypal_helper.php - used to display any errors returned from the API call.

Libraries > paypal_api_lib.php - used to interact with the API, make a call and get a response | paypal_lib.php - used to receive IPN notifications from PayPal.

I decided to release my library for you all to use within your PayPal/Codeigniter powered applications.

The library assumes that you are familiar with the PayPal NVP API and the methods of how to use PayPal for a web based application.

The library also builds on the fantastic work of Ran Aroussi [url=http://codeigniter.com/wiki/PayPal_Lib/]http://codeigniter.com/wiki/PayPal_Lib/[/url] to take advantage of receiving Instant Payment Notifications.

You can read the documentation and download the library from here [url=bit.ly/cr2fIM]bit.ly/cr2fIM[/url]

CodeIgniter PayPal NVP API Library by Leon Barrett is licensed under a Creative Commons Attribution-Share Alike 2.0 UK: England & Wales License.
Based on a work at [url=aroussi.com]aroussi.com[/url].