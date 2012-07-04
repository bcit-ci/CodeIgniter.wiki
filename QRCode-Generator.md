[b]INTRODUCTION[/b]
This is a port of the QRcode image PHP scripts  version 0.50g, by [url=http://www.swetake.com/]Y.Swetake[/url] (Japanese page). The code itself is pretty much untouched from his original version, I simply converted it into a CodeIgniter helper file. The zip file below contains all of the original read-me files as well as his original source file.

[i]Note: this file is now hosted on my personal site: [url]http://bobsawyer.com/files/qr_image_helper.zip[/url][/i]

In a nutshell, these are 2D barcode images that can be read and interpreted by any one of several small applications you install on your mobile phone. The barcode can be a bit of text, a URL (in which case your smartphone will open the URL in your mobile browser), or can even send an SMS message. 

Here's a typical QRCode image. If you have a QRCode reader already installed on your phone, scanning the image below will take you to my company's home page, http://www.pixelsandcode.net.

[img]http://www.pixelsandcode.net/images/pixelsandcode_qrcode.png[/img]

For more information on QRCode images and what you can do with them, check out [url]http://semapedia.org/[/url] and [url]http://p8t.ch/[/url] for some cool examples.


[b]INSTRUCTIONS:[/b]
1. Download the .zip file below and open it.
2. Place the [em]qr_img_helper.php[/em] file into your [b]/system/helpers/[/b] directory.
3. Put the [b]/data[/b] and [b]/image[/b] directories somewhere and make a note of their location. I suggest putting them in your [b]/system/libraries/[/b] directory.


[b]SETTING UP THE CONFIGS[/b]
Either create a new config file for the qrcode configs or add them to
your existing config.php file.

[code]
/*
|--------------------------------------------------------------------------
| QR Image Config
|--------------------------------------------------------------------------
|
| $config['qrcode_data_path'] is the path to the /data directory
| $config['qrcode_image_path'] is the path to the /image directory
| $config['qrcode_save_path'] is the directory to save generated images into
| 
| These paths should be full absolute directory paths.
| I have placed the /data and /image directories into the 'system/libraries'
| directory, but you should be able to put them anywhere setting the paths below.
|
| You must also make sure that the permissions on the 'qrcode_save_path'
| directory are set to 777 so that the server can create and save the images
| into that directory.
|
*/

$config['qrcode_data_path']    = '/path/to/your/home/system/libraries/data/';
$config['qrcode_image_path']    = '/path/to/your/home/system/libraries/image/';
$config['qrcode_save_path']     = '/path/to/your/home/images/qrs/';
[/code]


[b]SETTING UP THE CONTROLLER[/b]
In the controller that you'll be using to generate the QRCode image, you'll need to create an array to pass the data to the helper function:

[code]
$data = 'this is a test';
$filename = 'qrImage.jpg';
$qrdata = array(
    'd' => $data,
    'e' => 'M',
    's' => 12,
    'v' => 1,
    't' => 'J',
    'f' => $filename
);
[/code]

The variables represented above are:

[b]d[/b] = URL encoded data - whatever you want to encode into the image.
[b]e[/b] = ECC level: L, M, Q, H (default M)
[b]s[/b] = module size: 4-16 (default PNG:4, JPEG:8)
[b]v[/b] = version: 1-40 or Auto (default: Auto)
[b]t[/b] = image type: J = jpeg image, P = PNG image

In addition, there are structured append items m of n that are experimental:

[b]n[/b] = structure append n (2-16)
[b]m[/b] = structure append m (1-16)
[b]p[/b] = parity
[b]o[/b] = original data (URL encoded data)  for calculating parity

Once your array is set, simply pass it to the [em]qrencode()[/em] function:

[code]
$data = 'this is a test';
$filename = 'qrImage.jpg';
$qrdata = array(
    'd' => $data,
    'e' => 'M',
    's' => 12,
    'v' => 1,
    't' => 'J',
    'f' => $filename
);
qrencode($qrdata);
[/code]

You can then reference the image as you normally would:

[code]
$path = $this->config->item('qrcode_save_path');
$data['qrimage'] = $path . $filename;
$this->load->view('yourpage',$data);
[/code]

Which of course allows you to do this:

[code]<img src="&lt;?=$qrimage?&gt;" alt="QRCode Image" />[/code]


[b]GET THE FILE[/b]
Download the archive: [url=http://bobsawyer.com/files/qr_image_helper.zip[/url]


[b]VERSION HISTORY[/b]
Version 1.0: 03 December 2008


[b]TECHNICAL SUPPORT[/b]
Bear in mind that I did not write the QRCode generator itself, I merely ported it to CI, and can only support it to that extent. In other words, if you have problems with the generator itself, please contact the original author. If you have problems setting up or using this helper within your CI project, I can probably help with that. For any questions or problems with this helper file, visit the [url=http://codeigniter.com/forums/viewthread/98807/]official support forum thread[/url] and I'll do my best to assist.

Cheers,

Bob