# Chapter HTML Files
FictionDL uses the contents of the `#.html` files that you supply as the text content for the chapters of the ePub file.  
The HTML you put in these files shouldn't be a valid, complete HTML page which a web browser could render by itself, with a `<head>`, `<body>`, etc.  
Instead, it should be text that is formatted using HTML tags such as `<b>`, `<em>`, `<br />`, `<p>`, `<hr />`, etc.

Here's an example. Say you have this text on a webpage:

> This is a normal line followed by an extra line break

> **This is bold text.**, and *this is italic text*  
> There's a horizontal rule after this line.<hr>
> <u>This text is underlined</u>
