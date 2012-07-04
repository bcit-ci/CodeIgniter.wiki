[[Category:Wiki]]
Wiki users create new pages, categories, links, and perform other actions directly on the wiki using special syntax. Wikis traditionally use double brackets for this syntax.

[h3]Create or Link to a Page[/h3]

[code][[Page title]][/code]

This creates a link to a wiki page with the specified title. If the page does not exist, you can create it when you click the link.

For example, if you are writing an article on sandwiches and want to link to or create a page specifically about peanut butter sandwiches you could use the following syntax:

[code]Sandwiches are really great, especially [[Peanut Butter Sandwiches]].[/code]

This would link to a page title "Peanut Butter Sandwiches" or it would allow you to create that page when the link is clicked.

[h3]Linking to Image or Uploaded File[/h3]

[strong]NOTE:[/strong] The wiki can automatically give you a file or image's code. On the article Edit page click on <em>View 10 Most Recent File Uploads</em>. If you need an older file click on <em>Uploaded Files</em> in the navigation and then select file. You'll see the appropriate code to use to call that file or image.

[code][[File:filename.zip]][/code]

Creates a link to a file page for an uploaded file.

[code][[Image:image.jpg]][/code]

This creates an &lt;img> tag for an uploaded image.

[h3]Categories[/h3]

Placing the following syntax in a article assigns it to the specified category.  

[code][[Category:Category Name]][/code]

If the category does not exist, the category will be created.

For example, to assign an article about peanut butter and jelly sandwiches to a "Sandwiches" category you would use this syntax:

[code][[Category:Sandwiches]][/code]

That will automatically assign the article to the Sandwiches category or create it if it does not exist. It will also automatically create a link that displays all articles in the "Sandwiches" category.

[h3]Nested Category[/h3]

Placing the following syntax in a article assigns it to the specified categories.  

[code][[Category:Parent Category::Child Category]][/code]

If one or both of the categories does not exist, they will be created.

For example, to assign an article about peanut butter and jelly sandwiches to a "Sandwiches" category with a "Peanut Butter" subcategory you would use this syntax:

[code][[Category:Sandwiches::Peanut Butter]][/code]

That will automatically assign the article to the "Sandwiches" parent category and a "Peanut Butter" subcategory. If either category does not exist it will be created.

[h3]Linking to a Category Page[/h3]

To create a link to a particular category page, use the following syntax:

[code][[:Category:Parent Category::Child Category]][/code]

Notice the colon at the beginning. The above code will not create a category, but rather display a link to it.