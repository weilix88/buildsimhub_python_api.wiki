# Wiki Special Titles Template

This template displays a list of all titles in the wiki as outlined
below:

![wiki_titles_list](https://cloud.githubusercontent.com/assets/1181219/10091010/ea42c1d2-6303-11e5-9f65-ea9fea9e344e.jpg)

Displays all the titles in the wiki.

In addition to the variables in the [Wiki Page
template](wiki_templates_page), the Special Titles template has:


## Tags

The Special Titles template has the **{wiki:title_list}** tag available
which is used to display all the wiki's article titles. The tag has [Parameters](#parameters) and [variables](#variables).

## {wiki:title_list} | Parameters


### columns

	{wiki:title_list columns="#"}

Determines the number of columns to use in displaying the articles
titles.

## {wiki:title_list} | Variables


### Variable Pairs


### articles

	{articles}

This displays the articles and is used to encase the variable pairs
below. It repeats through all the articles and applies the specified
formatting to build a list of article titles. Please see the default
file for an example.

### row_start

	{row_start}

Determines what content to use at the start of a row of titles.

### row_blank

	{row_blank}

Determines what content to use if a column is blank.

### row_end

	{row_end}

Determines what content to use at end of a row.

### row_column

	{row_column}

Determines what content to use for each column in a row.

### Single Variables


### article

	{article}

Displays the fully rendered article. This means that all the html/markup
code is processed before display.

### author

	{author}

Displays the Screen Name of the revision's author.

### content

	{content}

Displays the raw content of an article. This means that all the html or
markup code is revealed.

count
### 

	{count}

"count" of the article currently being displayed

### email

	{email}

Displays the email of the revision's author.

### last_updated

	{last_updated format=""}

Displays the time when an article was last updated.

The **format** parameter is used to determine the date's formatting
using ExpressionEngine's [Date Variable Formatting](https://ellislab.com/expressionengine/user-guide/templates/date_variable_formatting.html).

### path:view_article

	{path:view_article}

Displays a URL to View Article.

### revision_notes

	{revision_notes}

Displays the revision's notes, if any.

### switch=

	{switch="option_one|option_two|option_three"}

This variable permits you to rotate through any number of values as the
articles are displayed. The first article will use "option_one", the
second will use "option_two", the third "option_three", the fourth
"option_one", and so on.

Multiple instances of the {switch=} tag may be used and the system will
intelligently keep track of each one.

### title

	{title}

Displays the title of an article.

### url

	{url}

Displays the member profile URL for the revision's author.