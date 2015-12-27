# Chapter HTML Files
FictionDL uses the contents of the `#.html` files that you supply as the text content for the chapters of the ePub file.

The HTML you put in these files shouldn't be a valid, complete HTML page which a web browser could render by itself, with a `<head>`, `<body>`, etc.

Instead, it should be text that is formatted using HTML tags such as `<b>`, `<em>`, `<br />`, `<p>`, `<hr />`, etc.

## Example
Say you have this text on some webpage:

> This is a normal line followed by an extra line break

> **This is bold text.**, and *this is italic text*  
> There's a horizontal rule after this line.<hr>
> <u>This text is underlined</u>

The HTML equivalent could look something like this:

```html
<p>This is a normal line followed by an extra line break</p>
<p>
    <strong>This is bold text.</strong>, and <em>this is italic text</em><br />
    There's a horizontal rule after this line.
</p>
<hr />
<p><u>This text is underlined</u></p>
```

And you would put that into the chapter HTML file.

## Getting the HTML
Obviously though, my example text isn't going to make for a very compelling chapter of any story, so you'll have to go find real stories.

Once you have, there are two ways to go about turning formatted text into HTML:

#### The Easy Way
Go to the page that I set up [here](https://bkromhout.github.io/FictionDL/ChapHTMLHelper.html), and follow the instructions. I promise it's simple as long as you can copy and paste.

Tip: the editor on that page has a little word counter in the bottom right hand corner. If the site you're copying from doesn't give you word counts, you can use that to figure out the overall story word count by adding the word count for each chapter.

#### The "Hard" Way
1. Figure out how to view the source code for the page you want to get text from. All web browsers have some sort of "view source" option, use Google to find it for yours.
2. Identify the part of the HTML source which pertains to the text you want to copy.
3. Copy *just that part* of the HTML, making sure that you have all of the tags matched and don't have things like images, select boxes, etc.  
Links are fine, and tables might be okay as long as they're pure HTML. (Basically, anything *super* fancy isn't guaranteed to work.)
4. Paste it into a chapter HTML file.
5. If you did it right, you should be good to go 👏.

Tip: If you're doing it this way, and the site you're copying from supports multiple skins, make sure you have it set to the default skin (if you're too lazy to change it, open the page in a private browsing windows).  
It's not uncommon for sites to do odd, gross things like add `style` attributes to every single `<p>` on the page when using a non-default theme.
