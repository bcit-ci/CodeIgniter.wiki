[[Category:Views]]

[color=blue][b]Community:[/b] Please feel free to add other methods :-)[/color]

Zebra tables is a term used to describe tables that have alternating row colours:

[img]http://alistapart.com/d/stripedtables/itunes.png[/img]

This effect can be achieved using various methods, both server and client-side using PHP and CSS/Javascript.

[h3]Basic method[/h3]

[b]CSS[/b]

[code]
.tr0 td{ background:#F4B624; color:#000; }
.tr1 td{ background:#FFFFFF; color:#000; }
[/code]

[b]View[/b]

[code]
&lt;?php
$i = 0;
foreach($result as $row){
?&gt;

<tr class="tr&lt;?php echo ($i & 1) ?&gt;">
  <td>&lt;?php echo $row->name ?&gt;</td>
  ...
  <td>&lt;?php echo $row->descriptions ?&gt;</td>
</tr>

&lt;?php
$i++;
}
?&gt;
[/code]

[b]Output[/b]

[code]
<tr class="tr0">
  <td>Foo</td>
  ...
</tr>

<tr class="tr1">
  <td>Bar</td>
  ...
</tr>
[/code]