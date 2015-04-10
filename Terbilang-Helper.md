<h3>What is Terbilang Helper ?</h3>
Terbilang helper used to convert of Indonesian Currency number into Text. 
So you can easly use it to create cool your transaction. 
Example `12000` it will change into `dua belas ribu`.

<h3>How to use it ?</h3>
Just put terbilang helper

```php
$this->load->helper('terbilang');
// and use in your view like this
$your_number=2015000;
echo terbilang($your_number);
// the result is : dua juta lima belas ribu