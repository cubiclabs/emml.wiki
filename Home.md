## Getting started

This project started as a basic ColdFusion port of the mjml project.

It is used to parse a simple email markup language to simplify the process of creating responsive email templates that look great in as many email clients as possible - both mobile and desktop.

It currently supports Lucee 4.5+.

Adobe ColdFusion is not currently supported, but in theory could be if internal changes are made to use [JavaLoader](https://github.com/markmandel/JavaLoader) initiate required Java classes.

## The emlParser object
You need to create an instance of the emlParser.cfc. This should be treated as a transient object - you need to create a new object for each email that you want to render.

`eml = new emlParser();`

## Rendering an email
To generate the HTML for your email, call the `toHTML()` method:

`toHTML( input [, minify, inserts] )`

### Required arguments
* `input` _string_: the emml to parse and render

### Optional arguments
* `minify` _boolean default=false_: if set to true, the HTML output is minified
* `inserts` _struct default={}_: a struct containing keys of placeholders to replace within the rendered HTML. For example, if you passed in {test: "This is my test"}, placeholders `{{:test:}}` within the rendered HTML would be replaced with 'This is my test'.

### Example
`myHTML = eml.toHTML(myMarkup);`

## emml
The emlParser is expecting a string comprised of 'em' tags that make up an email render. In its most basic form, this looks like:

```
<em-eml>
	<em-body>
		Hello World
	</em-body>
</em-eml>
```




## Tags
The following tags are available:

* [em‐attributes](em‐attributes)
* [em-body](em‐body)
* [em-button](em‐button)
* [em-column](em‐column)
* [em-divider](em‐divider)
* [em-eml](em‐eml)
* [em-head](em‐head)
* [em-hspace](em‐hspace)
* [em-image](em‐image)
* [em-preview](em‐preview)
* [em-row](em‐row)
* [em-section](em‐section)
* [em-spacer](em‐spacer)
* [em-style](em‐style)
* [em-table](em‐table)
* [em-td](em‐td)
* [em-text](em‐text)
* [em-title](em‐title)