This is an extension to the Codeigniter Cart class. I've seen a lot of people looking for things like tax and discount abilities. I have included two variables for a flat shipping rate, but the code has not been added as I did not need it for the project I wrote it for, however based off the code included in the MY_Cart.php file this is fairly easy to add by looking at how the tax was applied.

The discount works by both quantity and total items. You could even add another variable to make these use two different variables if you wanted to. 

First create a configuration file with the following contents.

You can call this whatever you like, but I called it payment_config.php
[code]
&lt;?php
if (!defined("BASEPATH")) exit("No direct script access allowed");
$config['discount_multiple_items'] = '2';
$config['discount_multi_percent'] = '15';
$config['hst_tax'] = '7';
$config['flat_shipping'] = true;
$config['flat_shipping_price'] = '15.00';
?&gt;
[/code]

The MY_Cart extension below uses a product database to extract the actual coded pricing. So you will want to update those lines to link your products to your database. The query used in the example below is a very dirty query I suggest only extracting the information you need rather than the entire products table.

Now Create another new file called MY_Cart.php and paste the following in this file. This will update the _insert and _save_cart functions
[code]
&lt;?php (defined('BASEPATH')) OR exit('No direct script access allowed');
class MY_Cart extends CI_Cart
{
 function _insert($items = array())
 {
  // Was any cart data passed? No? Bah...
  if ( ! is_array($items) OR count($items) == 0)
  {
   log_message('error', 'The insert method must be passed an array containing data.');
   return FALSE;
  }

  // --------------------------------------------------------------------

  // Does the $items array contain an id, quantity, price, and name?  These are required
  if ( ! isset($items['id']) OR ! isset($items['qty']) OR ! isset($items['price']) OR ! isset($items['name']))
  {
   log_message('error', 'The cart array must contain a product ID, quantity, price, and name.');
   return FALSE;
  }

  // --------------------------------------------------------------------

  // Prep the quantity. It can only be a number.  Duh...
  $items['qty'] = trim(preg_replace('/([^0-9])/i', '', $items['qty']));
  // Trim any leading zeros
  $items['qty'] = trim(preg_replace('/(^[0]+)/i', '', $items['qty']));

  // If the quantity is zero or blank there's nothing for us to do
  if ( ! is_numeric($items['qty']) OR $items['qty'] == 0)
  {
   return FALSE;
  }

  // --------------------------------------------------------------------

  // Validate the product ID. It can only be alpha-numeric, dashes, underscores or periods
  // Not totally sure we should impose this rule, but it seems prudent to standardize IDs.
  // Note: These can be user-specified by setting the $this->product_id_rules variable.
  if ( ! preg_match("/^[".$this->product_id_rules."]+$/i", $items['id']))
  {
   log_message('error', 'Invalid product ID.  The product ID can only contain alpha-numeric characters, dashes, and underscores');
   return FALSE;
  }

  // --------------------------------------------------------------------

  // Validate the product name. It can only be alpha-numeric, dashes, underscores, colons or periods.
  // Note: These can be user-specified by setting the $this->product_name_rules variable.
  if ( ! preg_match("/^[".$this->product_name_rules."]+$/i", $items['name']))
  {
   log_message('error', 'An invalid name was submitted as the product name: '.$items['name'].' The name can only contain alpha-numeric characters, dashes, underscores, colons, and spaces');
   return FALSE;
  }

  // --------------------------------------------------------------------

  // Prep the price.  Remove anything that isn't a number or decimal point.
  $items['price'] = trim(preg_replace('/([^0-9\.])/i', '', $items['price']));
  // Trim any leading zeros
  $items['price'] = trim(preg_replace('/(^[0]+)/i', '', $items['price']));

  // Is the price a valid number?
  if ( ! is_numeric($items['price']))
  {
   log_message('error', 'An invalid price was submitted for product ID: '.$items['id']);
   return FALSE;
  }
  
  // if quantity is higher that multi discount then apply discount
  if($items['qty'] >= $this->CI->config->item('discount_multiple_items'))
   {
   $multi = 100 - $this->CI->config->item('discount_multi_percent');
   $multi_convert = '0.'.$multi;
   $items['price'] =  $items['price'] * $multi_convert;
   }

  // --------------------------------------------------------------------

  // We now need to create a unique identifier for the item being inserted into the cart.
  // Every time something is added to the cart it is stored in the master cart array.
  // Each row in the cart array, however, must have a unique index that identifies not only
  // a particular product, but makes it possible to store identical products with different options.
  // For example, what if someone buys two identical t-shirts (same product ID), but in
  // different sizes?  The product ID (and other attributes, like the name) will be identical for
  // both sizes because it's the same shirt. The only difference will be the size.
  // Internally, we need to treat identical submissions, but with different options, as a unique product.
  // Our solution is to convert the options array to a string and MD5 it along with the product ID.
  // This becomes the unique "row ID"
  if (isset($items['options']) AND count($items['options']) > 0)
  {
   $rowid = md5($items['id'].implode('', $items['options']));
  }
  else
  {
   // No options were submitted so we simply MD5 the product ID.
   // Technically, we don't need to MD5 the ID in this case, but it makes
   // sense to standardize the format of array indexes for both conditions
   $rowid = md5($items['id']);
  }

  // --------------------------------------------------------------------

  // Now that we have our unique "row ID", we'll add our cart items to the master array

  // let's unset this first, just to make sure our index contains only the data from this submission
  unset($this->_cart_contents[$rowid]);

  // Create a new index with our new row ID
  $this->_cart_contents[$rowid]['rowid'] = $rowid;

  // And add the new items to the cart array
  foreach ($items as $key => $val)
  {
   $this->_cart_contents[$rowid][$key] = $val;
  }

  // Woot!
  return $rowid;
 }
 
 function _save_cart()
 {
  // Lets get the tax amount
  $hst_tax = $this->CI->config->item('hst_tax');
  $hst_calc = 100 - $hst_tax;
  $hst_dec = '0.'.$hst_calc;
  
  // Unset these so our total can be calculated correctly below
  unset($this->_cart_contents['total_items']);
  unset($this->_cart_contents['cart_total']);

  // Lets add up the individual prices and set the cart sub-total
  $total = 0;
  $items = 0;
  
  foreach ($this->_cart_contents as $key => $val)
  {
   // We make sure the array contains the proper indexes
   if ( ! is_array($val) OR ! isset($val['price']) OR ! isset($val['qty']))
   {
    continue;
   }
   
  #Lets Get the actual product stored in the database
  $this->CI->db->where('product_id', $val['id']);
  $get_product = $this->CI->db->get('products');
  
  #Extract the Price of the product
  foreach($get_product->result() as $gp)
   {
   $product_price = $gp->price;
   }
  
  #Lets figure out the total tax
  $tax_diff = $val['price'] * $hst_dec;
  $tax_total = $val['price'] - $tax_diff;
  
  #Apply A Discount % if quantity is higher than discount multiple items.
  if($val['qty'] >= $this->CI->config->item('discount_multiple_items'))
   {
   $multi = 100 - $this->CI->config->item('discount_multi_percent');
   $multi_convert = '0.'.$multi;
   $val['price'] = $product_price * $multi_convert;
   $this->_cart_contents[$key]['price'] = $val['price'];
   }
  else
   {
   $val['price'] = $product_price;
   $this->_cart_contents[$key]['price'] = $val['price'];
   }

   $total += ($val['price'] * $val['qty']);
   $items += $val['qty'];
   
   // Set the subtotal
   $this->_cart_contents[$key]['subtotal'] = ($this->_cart_contents[$key]['price'] * $this->_cart_contents[$key]['qty'] + $tax_total * $this->_cart_contents[$key]['qty']);
  }
  
  // Lets make sure to only run if items in the car are higher than discount multiple items.
  if($items >= $this->CI->config->item('discount_multiple_items'))
  {
   //Lets also make sure not to run this on the item qty is higher than discount multiple items.
   if(!$val['qty'] >= $this->CI->config->item('discount_multiple_items'))
   {
    foreach ($this->_cart_contents as $key => $val)
    {
     // We make sure the array contains the proper indexes
     if ( ! is_array($val) OR ! isset($val['price']) OR ! isset($val['qty']))
     {
      continue;
     }
    
    //Lets get the product from the database
    $this->CI->db->where('product_id', $val['id']);
    $get_product = $this->CI->db->get('products');
    
    //Extract the product price.
    foreach($get_product->result() as $gp)
    {
    $product_price = $gp->price;
    }
    
    //Do our fancy discount.
    if($items >= $this->CI->config->item('discount_multiple_items'))
     {
     $multi = 100 - $this->CI->config->item('discount_multi_percent');
     $multi_convert = '0.'.$multi;
     $val['price'] = $product_price * $multi_convert;
     $this->_cart_contents[$key]['price'] = $val['price'];
     }
    else
     {
     $val['price'] = $product_price;
     $this->_cart_contents[$key]['price'] = $val['price'];
     }
     
    $total += ($val['price'] * $val['qty']);
    $items += $val['qty'];
    
    // Set the subtotal
    $this->_cart_contents[$key]['subtotal'] = ($this->_cart_contents[$key]['price'] * $this->_cart_contents[$key]['qty'] + $tax_total * $this->_cart_contents[$key]['qty']);
    }
   }
  }
  
  #Lets figure out the total tax
  $total_tax_diff = $total * $hst_dec;
  $total_tax_total = $total - $total_tax_diff;
  
  // Set the cart total and total items.
  $this->_cart_contents['total_items'] = $items;
  $this->_cart_contents['cart_total'] = $total + $total_tax_total;

  // Is our cart empty?  If so we delete it from the session
  if (count($this->_cart_contents) <= 2)
  {
   $this->CI->session->unset_userdata('cart_contents');

   // Nothing more to do... coffee time!
   return FALSE;
  }

  // If we made it this far it means that our cart has data.
  // Let's pass it to the Session class so it can be stored
  $this->CI->session->set_userdata(array('cart_contents' => $this->_cart_contents));

  // Woot!
  return TRUE;
 }
    
}
[/code]

For a view file you can use this as a starting point show_cart.php
[code]
&lt;?
$hst_tax = $this->config->item('hst_tax');
$hst_calc = 100 - $hst_tax;
$hst_dec = '0.'.$hst_calc;
?&gt;
&lt;style type="text/css"&gt;
.cart{border: 2px solid #fff;
    border-collapse: collapse;
    border-spacing: 0;
    width: 100%;}
.cart th{    border: 2px solid #fff;
    color: #888;
    font-size: 1.3em;
    font-weight: bold;
    padding: 5px;}
.cart td{border: 2px solid #fff;
    color: #888;
    font-size: 1.3em;
 font-weight:bold;
    padding: 5px;}
&lt;/style&gt;
<h6>Your Cart</h6><br />
&lt;?php echo form_open('paypal_gateway/updatecart'); ?&gt;
<table class="cart">
<tr>
  <th>QTY</th>
  <th>Item Description</th>
  <th>Item Price</th>
  <th>Tax</th>
  <th>Sub-Total</th>
</tr>
&lt;?php $i = 1; ?&gt;
&lt;?php foreach($this->cart->contents() as $items): ?&gt;
 &lt;?php echo form_hidden($i.'[rowid]', $items['rowid']); ?&gt;
 <tr>
   <td><fieldset>&lt;?php echo form_input(array('class' => 'field', 'name' => $i.'[qty]', 'value' => $items['qty'], 'maxlength' => '3', 'size' => '5', 'style' => 'font-size:1.2em;')); ?&gt;</fieldset></td>
   <td>
  &lt;?php echo $items['name']; ?&gt;
   &lt;?php if ($this->cart->has_options($items['rowid']) == TRUE): ?&gt;
    <p>
     &lt;?php foreach ($this->cart->product_options($items['rowid']) as $option_name => $option_value): ?&gt;
      
      <strong>&lt;?php echo $option_name; ?&gt;:</strong> &lt;?php echo $option_value; ?&gt;<br />
          
     &lt;?php endforeach; ?&gt;
    </p>
    
   &lt;?php endif; ?&gt;
   &lt;?php if($items['qty'] >= $this->config->item('discount_multiple_items') OR $this->cart->total_items() >= $this->config->item('discount_multiple_items')):?&gt;
   <span>&lt;?=$this->config->item('discount_multi_percent');?&gt;% Off!</span>
   &lt;?php endif;?&gt;
   </td>
   &lt;?php
   $tax_diff = $this->cart->format_number($items['price'] * $hst_dec);
   $tax_total = $this->cart->format_number($items['price'] - $tax_diff);
   ?&gt;
   <td>&lt;?php echo $this->cart->format_number($items['price']); ?&gt;</td>
   <td>&lt;?php echo $tax_total;?&gt;</td>
   <td>$&lt;?php echo $this->cart->format_number($items['subtotal']); ?&gt;</td>
 </tr>
&lt;?php $i++; ?&gt;

&lt;?php endforeach; ?&gt;
<tr>
  <td colspan="2"><fieldset>
&lt;input name="update" class="submit" type="submit" value="Update Cart" /&gt;
</fieldset>
&lt;?php echo form_close();?&gt;
&lt;?=form_open('paypal_gateway/place_order');?&gt;
<fieldset>
&lt;input type="hidden" name="amount" value="&lt;?php if ($this-&gt;cart-&gt;format_number($this-&gt;cart-&gt;total()) == ''):?&gt;0.00&lt;?php else:?&gt;&lt;?php echo $this-&gt;cart-&gt;format_number($this-&gt;cart-&gt;total()); ?&gt;&lt;?php endif;?&gt;"&gt;
&lt;input type="submit" class="submit" name="checkout" value="Place Order" /&gt;
</fieldset>
&lt;?=form_close();?&gt;</td>
  <td class="right"><strong>Total</strong></td>
  <td class="right">$&lt;?php echo $this->cart->format_number($this->cart->total()); ?&gt;</td>
</tr>
</table>
</div>
[/code]

Well that's it hope you find it helpful. :)