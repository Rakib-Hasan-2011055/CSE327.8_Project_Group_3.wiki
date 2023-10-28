# Coding Standards to be followed

> Done by: Mahirul Alam Chowdhury, Md Nawshan Shariar Nishan, Al Araf Ashrafee

***
**Downloadable PDF:**
[Coding Standard.pdf](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/files/12439177/Coding.Standard.pdf)


# For all: for file name with multiple words use underline '_' for example: home_test, admin_css.

## HTML


### HTML Element IDs and Classes:

•	Use lowercase for IDs and classes.

•	For multiple-word IDs and classes, use hyphens to separate words.

Example:

`<div id="header-section" class="main-content">`

### Html Element Names:

•	Use lowercase for HTML element names.

Example: 

`<p>This is a paragraph.</p>`

`<h1> This is a heading </h>`

`<a href= ‘link’> This is a link </a>`

### Attribute Names:

•	Use lowercase for attribute names.

•	Use hyphens to separate words in attribute names.

Example: 

`<a href="https://www.example.com" target="_blank">Visit Example</a>`

### Indentation:

•	Use 2 or 4 spaces per indentation level. Choose one and be consistent.

Example:

`<!DOCTYPE html>`

`<html>`

`..<head>`

`....<title>My HTML Page</title>`

`..</head>`

`..<body>`

`....<h1>Hello, World!</h1>`

`..</body>`

`</html>`

### Comments
•	Use <!-- --> for HTML comments.

•	Keep comments concise and informative.

Example:

`<!-- This is a comment explaining the purpose of the following element -->`

`<p>This is a paragraph element.</p>`

### File Naming:

•	Use lowercase for HTML file names.

•	Separate words with hyphens.

Example:

`my-html-page.html`

### Attributes With Boolean Values:

•	For boolean attributes, it's recommended to omit the attribute value.

•	If you include the attribute value, use lowercase.

Example: 

`<input type="checkbox" checked disabled>`

### Self-Closing Tags:

•	Use self-closing tags for void elements.

•	Do not include a trailing slash for XHTML compatibility.

Example:

`<img src="image.jpg" alt="An image">`

`<br>`

`<input type="text">`

### Character Encoding:

•	Include the appropriate character encoding declaration at the beginning of the document.

Example: 

`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="UTF-8">`

`<title>My HTML Page</title>`

`</head>`

`<body>`

`<!-- Content goes here -->`

`</body>`

`</html>`

### Declare Document Type:

•	Declare the document type as the first line in your document.

Example:

`<!DOCTYPE html>`

### Close All Html Elements:

•	Close all HTML elements.

Example:

`<section>`

  `<p>This is a paragraph.</p>`

  `<p>This is a paragraph.</p>`

`</section>`

### Quote Attribute Values:

•	Quoted values are easier to read.

•	Must quote if the value contains spaces.

•	For multiple words, using dash as spaces will not work.

Example: 

`<table class=" table-striped">`

### Specify Alt, Width, And Height For Images:

•	Use alt attribute to show a text of the image if the image cannot be loaded.

•	Define width and height of the image, to let browser reserve space for image loading beforehand.

Example:

`<img src="html5.gif" alt="HTML5" style="width:128px;height:128px">`

### Set Viewport Of Each Page

•	Set the appropriate viewport including width and scale.

•	This lets the browser control page dimensions according to screen size.

Example:

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

## CSS

### Class and ID Names:

•	Use lowercase for class and ID names.

•	For multiple-word names, use hyphens to separate words.

Example:

`.header-section {`

    `background-color: #ffffff;`
`}`

`#main-content {`

    `font-size: 16px;`
`}`

### Property Names:

•	Use lowercase for property names.

•	Use hyphens to separate words.

Example:

`body {`

    `background-color: #f0f0f0;`
`}`

### Indentation:

•	Use 2 or 4 spaces per indentation level. Choose one and be consistent.

Example:

`.selector {`

  `property: value;`

`}`

### Comments:

•	Use /* */ for comments in CSS.

•	Keep comments concise and informative.

Example:

`/* This is a comment explaining the purpose of the following rule */`

`.selector {`

    `property: value;`
`}`



### File Naming:

•	Use lowercase for CSS file names.

•	Separate words with hyphens.

Example:

`styles.css`

### Color Codes:

•	User lowercase for hexadecimal color codes.

Example:

`.selector{`

`color: #336699;`

`}`

### Selectors:

•	Use meaningful class and ID names.

•	Avoid using overqualified selectors (e.g., div.class-name).

•	Avoid using overly specific selectors (e.g., .parent .child .element).

Example:

`.header {`

    `font-weight: bold;`
`}`

### Media Queries:

•	Use media queries for responsive design.

•	Place media queries at the end of the CSS file.

Example:

`.selector {`
    `property: value;`
`}`

`@media (max-width: 768px) {`

    `.selector {`

        `property: new-value;`
    `}`
`}`

## PHP

### Variable and Function Names:

•	Use camelCase for variable names.

•	Start variable names with a lowercase letter.

Example: 

`$firstName = "John";`

`$lastName = "Doe";`

### Constant Names:

•	Use uppercase letters for constant names.

•	Use underscores to separate words in constant names.

Examples:

`define("MAX_ITEMS", 10);`

`define("DB_HOST", "localhost");`

### Class Names:

•	Use PascalCase (also known as UpperCamelCase) for class names.

•	Use descriptive names that indicate the purpose of the class.

Example:

`class UserManager {`
    `// Class properties and methods`
`}`


### Indentation and Formatting:

•	Use consistent and clear indentation with 4 spaces.

•	Format code blocks, conditions, loops, and function definitions for readability.

Example: 

`if ($condition) {`

    `// Code block`

`} else {`

    `// Code block`
`}`

### Comments and Documentation:

•	Include comments to explain complex logic, functions, and classes.

•	Write clear and concise comments that help others understand your code.

•	Document public APIs using PHPDoc comments.

Example:

`// This function calculates the total price of items`

`function calculateTotal($items) {`

    `// Logic to calculate the total`
`}`

### Error Handling:

•	Use try-catch blocks for handling exceptions.

•	Provide meaningful error messages that help with debugging.

Example:

`try {`

    `// Code that may throw an exception`

`} catch (Exception $e) {`

    `echo "An error occurred: " . $e->getMessage();`
`}`


## JavaScript

> Coding Standards for JavaScript are the same as for PHP, some of these are:

### Event Handling:

•	Use meaningful names for event handler functions.

•	Leverage event delegation for efficient handling of dynamic elements.

•	Ensure clean-up and removal of event listeners when necessary.

Example: 

` document.querySelector('#myButton').addEventListener('click', function(event) {`

    `// Event handling logic`
 `});`



### Semicolons:

•	Although JavaScript supports automatic semicolon insertion, it's a good practice to include semicolons at the end of statements to avoid 

potential issues.

Example:

`x = 5;`

`y = 6;`

`let z = x + y;`

### Whitespace:

•	Add spaces around operators.

•	Use single spaces after commas.

Example:  

`a + b, x = 10;`

### Functions:

•	Keep functions short and focused on a single task (single responsibility principle).

Example:

`function add(x1, x2){`

`x1+x2;`

`}`

### Modules:

•	Use `import` and `export` statements for modular code organization.

•	Avoid using global variables and polluting the global scope.

Example:

`import message from "./message.js";`

`export const age = 40;`
