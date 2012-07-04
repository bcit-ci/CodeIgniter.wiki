ExpressionEngine supports the use of "pMcode" within your entries.  pMcode is a simplified syntax that you can use to format your entries with bold text, links, and more.  It is very similar (in many cases identical) to the codes used on many popular forum packages.

[h3]Heading[/h3]

Headings are specified using &#91;h] tags:

[code][h3]Your Heading[/h3][/code]

Note: For Wiki headings please use only &#91;h3].

[h3]Code Examples[/h3]

When submitting HTML or PHP code examples, please wrap them in  &#91;code] ... &#91;/code] tags:

[code]&#91;code]A code example here &#91;/code&#93;[/code]



[h3]URLs and Linking[/h3]

[code]&#91;url]http://www.your-site.com/&#91;/url][/code]

[code]&#91;url=http://www.your-site.com/]my site&#91;/url][/code]

You can easily create links with custom text or simply with the URL itself as the link.


[h3]Font Sizes And Colors[/h3]

[code]&#91;size=4]Hey look at this!&#91;/size][/code]

You can specify font sizes as 1 through 6.  1 is the smallest and 6 is the largest.

[code]&#91;color=green]Some green text&#91;/color][/code]

You may also specify a color for the text.  Further, these pMcodes can be nested.

[code]&#91;size=4]&#91;color=green]some larger green text&#91;/color]&#91;/size][/code]



[h3]Bold, Strong, Em And Italic[/h3]

[code]&#91;b]some bold text&#91;/b][/code]

[code]&#91;strong]some strong text&#91;/strong][/code]

[code]&#91;em]some em text&#91;/em][/code]

[code]&#91;i]some italic text&#91;/i][/code]

Bold, strong, em and italic text is simple to add.



[h3]Strike Text[/h3]

[code]&#91;strike]text stricken out&#91;/strike][/code]

This produces text with a line through the center of it.  Note that the output of this tag is not valid in XHTML 1.0 Strict documents.


[h3]Email Links[/h3]

[code]&#91;email]you@your-site.com&#91;/email][/code]

[code]&#91;email=you@your-site.com]click here to email&#91;/email][/code]

As with URLs, you can also format email addresses.  These pMcode tags will automatically encode the email address to make it more difficult for "spam bots" to retrieve it.


[h3]Images[/h3]

[code]&#91;img]http://www.your-site.com/pic.jpg&#91;/img][/code]

You can easily display an image.



[h3]Quoting[/h3]

[code]&#91;quote]Some text. blah, blah, blah...&#91;/quote][/code]

You can surround text written by someone else which you'd like to "quote".  These tags will be replaced with [strong]&lt;blockquote&gt;[/strong] HTML tags.



[h3]Pre-Formatted Text[/h3]

[code]&#91;pre]Some pre-formatted text...&#91;/pre][/code]

[code]&#91;code]Some pre-formatted text...&#91;/code][/code]

You can submit pre-formatted text such as script examples.  These will be replaced with [strong]&lt;pre&gt; &lt;/pre&gt;[/strong] HTML tags.  Whitespace and line wrapping will be preserved as you input it.  Note that very long lines will <strong>not</strong> automatically be wrapped and thus these could affect your site layout.