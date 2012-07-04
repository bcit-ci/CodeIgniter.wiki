[[Category:Microformats]]

[[Category:Helper]]

download the helper file [[File:microformats_helper.txt]]

[h1]Microformats[/h1]
Designed for humans first and machines second, [url=http://microformats.org/]microformats[/url] are a set of simple, open data formats built upon existing and widely adopted standards.

This helper is meant to ease the creation of various well known microformats.  Currently, the most popular [url=http://microformats.org/wiki/hcard]hCard format[/url] is supported.  


[h2]hCard()[/h2]
hCard is a simple, open, distributed format for representing people, companies, organizations, and places, using a 1:1 representation of the properties and values of the vCard standard (RFC2426 (http://www.ietf.org/rfc/rfc2426.txt)) in semantic XHTML. hCard is one of several open microformat standards suitable for embedding in (X)HTML, Atom, RSS, and arbitrary XML.
[h3]Usage[/h3]
The hCard help will accept data either in distinct variable references (for example hCard ("Firstname", "Middlename", "Lastname", "Organizationname"), or more commonly in an array (see below).
[code]
$hCard_data = array (
    'given_name' => 'Firstname',
    'middle_name' => 'Middlename',
    'family_name' => 'Lastname',
    'organization' => 'OrganizationName',
    'street' => '123 Street',
    'city' => 'City',
    'province' => 'Province/State',
    'postal_code' => 'Postal/Zip',
    'country' => 'Country',
    'phone' => 'phonenumber',
    'email' => 'email@yoursite.com',
    'url' => 'http://yoursite.com',
    'aim_screenname' => 'aimname',
    'yim_screenname' => 'yimname'
);

echo hCard($hCard_data);
[/code]
The output of the above will be:
[code]
//output would be
<div class="vcard">
    <a href="http://yoursite.com" class="fn n">
        <span class="given-name">Firstname</span>
        <span class="additional_name">Middlename</span>
        <span class="family_name">Lastname</span>
    </a>
    <div class="org">OrganizationName</div>

<a class="email" href="mailto:email@yoursite.com">email@yoursite.com</a>
    <div class="adr">
        <div class="street-address">123 Street</div>
        <div class="locality">City</div>
        <div class="region">Province/State</div>
        <div class="postal-code">Postal/Zip</div>
        <div class="country-name">Country</div>

    </div>
    <div id="tel"></div>
    <a class="url" href="aim:goim?screenname=aimname">AIM</a>
    <a class="url" href="ymsgr:sendIM?yimname">YIM</a>
</div>
[/code]

Save the following as  system/helpers/microformats_helper.php

[code]
&lt;?php  if (!defined('BASEPATH')) exit('No direct script access allowed');
/**
 * Code Igniter
 *
 * An open source application development framework for PHP 4.3.2 or newer
 *
 * @package        CodeIgniter
 * @author        Rick Ellis
 * @copyright    Copyright (c) 2006, pMachine, Inc.
 * @license        http://www.codeignitor.com/user_guide/license.html 
 * @link        http://www.codeigniter.com
 * @since        Version 1.0
 * @filesource
 */
 
// ------------------------------------------------------------------------

/**
 * Code Igniter Microformat Helpers
 *
 * @package        CodeIgniter
 * @subpackage    Helpers
 * @category    Helpers
 * @author        Derek Allard
 * @link        http://derekallard.com/category/code-igniter/
 */

// ------------------------------------------------------------------------

/**
 * hCard
 *
 * Generates an microformats hCard.  Accepts either distinct variable references
 * (for example hCard ("Firstname", "Middlename", "Lastname", "Organizationname")
 * or more commonly an array such as
 * $hCard_data = array (
 *    'given_name' => 'Firstname',
 *    'middle_name' => 'Middlename',
 *    'family_name' => 'Lastname',
 *    'organization' => 'OrganizationName',
 *    'street' => '123 Street',
 *    'city' => 'City',
 *    'province' => 'Province/State',
 *    'postal_code' => 'Postal/Zip',
 *    'country' => 'Country',
 *    'phone' => 'phonenumber',
 *    'email' => 'email@yoursite.com',
 *    'url' => 'http://yoursite.com',
 *    'aim_screenname' => 'aimname',
 *    'yim_screenname' => 'yimname'
 *);
 *
 * @access    public
 * @param    array
 * @return    string
 */    
 

 
function hCard($given_name = '', $middle_name = '', $family_name = '', $organization = '', $street = '', $city = '', $province = '', $postal_code = '', $country = '', $phone = '', $email = '', $url = '', $aim_screenname = '', $yim_screenname = '')
{

    if (is_array($given_name)) {        
        foreach (array('middle_name', 'family_name', 'organization', 'street', 'city', 'province', 'postal_code', 'country', 'phone', 'email', 'url', 'aim_screenname', 'yim_screenname', 'given_name') as $item) {
            if (isset($given_name[$item])) {
                $$item = $given_name[$item];
            }
        }
    }

    $middle_name != '' ? $name_class = 'fn n' : $name_class = 'fn';
    if ( $url != '' ) {
        $name_wrapper_start = "<a href=\"$url\" class=\"$name_class\">";
        $name_wrapper_end = "</a>";
    } else {
        $name_wrapper_start ="<span class=\"$name_class\">";
        $name_wrapper_end = "</span>";
    }

    $hCard = "<div class=\"vcard\">\n";
    $hCard .= "\t$name_wrapper_start\n";
    if ($given_name != '') {
        $hCard .= "\t\t<span class=\"given-name\">$given_name</span>\n";    
    }
    if ($middle_name != '') {
        $hCard .= "\t\t<span class=\"additional_name\">$middle_name</span>\n";    
    }
    if ($family_name != '') {
        $hCard .= "\t\t<span class=\"family_name\">$family_name</span>\n";    
    }
    $hCard .= "\t$name_wrapper_end\n";
    if ($organization != '') {
        $hCard .= "\t<div class=\"org\">$organization</div>\n";    
    }
    if ($email != '') {
        $hCard .= "<a class=\"email\" href=\"mailto:$email\">$email</a>\n";
    }
    if ($street !== '' || $city !== '' || $province != '' || $postal_code != '' || $country != '') {
        $hCard .= "\t<div class=\"adr\">\n";
        if ($street !== '') {
            $hCard .= "\t\t<div class=\"street-address\">$street</div>\n";
        }
        if ($city !== '') {
            $hCard .= "\t\t<div class=\"locality\">$city</div>\n";
        }
        if ($province !== '') {
            $hCard .= "\t\t<div class=\"region\">$province</div>\n";
        }
        if ($postal_code !== '') {
            $hCard .= "\t\t<div class=\"postal-code\">$postal_code</div>\n";
        }
        if ($country !== '') {
            $hCard .= "\t\t<div class=\"country-name\">$country</div>\n";
        }
        $hCard .= "\t</div>\n";
    }
    if ($phone != '') {
        $hCard .= "\t<div id=\"tel\">$phone</div>\n";
    }
    if ($aim_screenname != '') {
        $hCard .= "\t<a class=\"url\" href=\"aim:goim?screenname=$aim_screenname\">AIM</a>\n";
    }
    if ($yim_screenname != '') {
        $hCard .= "\t<a class=\"url\" href=\"ymsgr:sendIM?$yim_screenname\">YIM</a>\n";
    }
    $hCard .= "</div>\n";
    return $hCard;
}

?&gt;
[/code]