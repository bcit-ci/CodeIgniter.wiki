In order to maintain consistency you are encouraged to follow these instructions when creating or adding to a language article.

[h3]Uploading[/h3]
When linking to your files, you should provide a title for the link simply stating the version for which the translation has been done in the format "Version x.x.x" (without the quotes). After the link, you can optionally state the name of the translator in the format "translated by author" (without the quotes, and with your name instead of "author").

Now, you can either [[Special:Uploads|upload your archive right here on the wiki]], in which case you are going to use the following code
[code][File:file.zip|Version x.x.x] translated by author[/code]

Alternatively, if you've uploaded the file somewhere else, do like this
[code][url=http://example.com/file.zip]Version x.x.x[/url] translated by author[/code]

[h3]The Article[/h3]
Most of the time, what people will be looking for is CodeIgniter language packs and thus we should position those at the top.

Some nationalities might be in the fortunate situation of having the user guide translated into their language, so this should be the second set of links.

At the bottom of the article, the category should be placed. That way, other users can see the article when viewing the language contributions category.

When the article is done, it the markup should look somewhat like this
[code]
[b]CodeIgniter language packs[/b]
[quote]
[File:file.zip|Version x.x.x] translated by author
[File:file.zip|Version x.x.x] translated by author
[/quote]

[b]User Guide translations[/b]
[quote]
[File:file.zip|Version x.x.x] translated by author
[File:file.zip|Version x.x.x] translated by author
[/quote]

[[Category:Contributions::Languages]]
[/code]

[[Category:Wiki::Blueprints]]