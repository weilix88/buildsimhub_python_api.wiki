# Wiki Special Upload Form Template

This template displays the wiki's upload form as outlined below:

![wiki_upload_form](https://cloud.githubusercontent.com/assets/1181219/10091009/ea423ba4-6303-11e5-8d51-f349b9f2f929.jpg)

In addition to the variables in the [Wiki Page
template](wiki_templates_page), the Special Upload Form template
has:

## Form Tag

form_declaration:wiki:uploads

	{form_declaration:wiki:uploads}

This creates the opening <form> tag and hidden fields needed for the
upload form.


### Single Variables


### file_types

	{file_types}

This displays the allowed file types that can be uploaded. The value is
determined by the settings of the File Upload Directory that the wiki is
using, which is set from the [Wiki's Control Panel](wiki_cp).

### Conditional Variables


### if file_types

	{if file_types == 'images'}

This checks to see if the Upload Directory specified in the [Wiki's
Control Panel](wiki_cp) allows only images to be uploaded. This
is used in combination with the
[{file_types}](#upload_sin_file_types) variable to display what kind
of files can be uploaded. Please see the default theme file for an
example (search for {if file_types == 'images'}).