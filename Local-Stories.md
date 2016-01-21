# Local Stories
FictionDL can generate ePubs from a local folder that contains some specific files in it. This obviously isn't as convenient or easy as simply supplying URLs and telling it to "Go" is, but I'm only one person, and FictionDL most likely doesn't (and won't 😉) support every site you want it to.

**Please note that at this time, local stories are a CLI-only feature**!

So, if there's a story on a site that FictionDL doesn't support, but which you can access the HTML source for, here's how you can go about making it into a nice ePub using FictionDL (Oh, and by the way, see the disclaimer down at the bottom of this page before contacting me please!):

1. Create a folder (let's call it `TestFic`) in the same location as your url input file.
2. In your url input file add a line like this: `@fdl:ls=TestFic`.  
Note that this line consists of a special bit of text (`@fdl:ls=`) followed by the name of the folder that we created (`TestFic`).
3. You need to have some specific stuff in a local story folder for FictionDL to create an ePub for you:
    * You **must** have a file called `storyinfo.json` (the format of which is shown below)
    * You **must** have a file called `1.html`, which will contain the HTML content that you wish to be used as the content of the first chapter (a bit more detail on this below too)
    * You can also have an arbitrary number of additional chapter files, all of which must be named in in the same `#.html` format (however, they *must* be numbered sequentially!)
4. Once you've done all of this, *then* you can run FictionDL. If you did it right, then *hopefully* it should work!

**Tip:** If you have many local story folders, and you don't want to create lots of entries for them all in your input file, just put all of them into a single parent folder (which still must be alongside your input file), then add a single line to your input file prefixed with `@fdl:ls_folder=` followed by that folder's name. FDL will automatically try to treat all of its subfolders as local story folders.

## The storyinfo.json File
See the [[storyinfo.json]] page for more information.

## Chapter HTML files
See the [[Chapter HTML Files]] page for more information.

## Disclaimer
I've tried to make this as easy as possible, but keep in mind that I made this project for my own personal usage.

While I *tried* to make this feature as easy to use as possible, the honest truth is that users need to know at least a little bit about how HTML works in order to get this to behave and actually function correctly.  
The most important things being that they can get to a web page's HTML, find the part of the said HTML which is responsible for rendering the chapter text content, and put ***only that part*** of the page's HTML into a file. (See above for more details about what should be going into a chapter html file)

Please understand that, as the dev, I *do* have at least moderate understanding of how HTML works; more importantly, I've also spent time figuring out how XHTML differs from HTML.  
Again, I only have *moderate* knowledge of X/HTML, I'm no wizard. I've done my best to build in some common cleaning tasks to ensure that the HTML that you provide becomes valid XHTML which in turn allows for creating a valid ePub.

But of course, I can't be as thorough in cleaning the HTML in your files as I can when cleaning HTML from a supported site.
Why? Because if I've built support for a site, it means that I've taken the time to figure out exactly where in the site's HTML I need to look to get the story info and extract the chapter content from.  
I've also done my best to find at least one or two examples of each possible different type of story HTML structure for every site so that corner cases don't crop up. For example:  

* Is the story HTML different for oneshots vs. chaptered?  
* Perhaps I have to look at both a story chapter and the author's page to get all of the details for the title page.  
* Maybe the site puts every paragraph of a story in its own `<p>` tag, which has some crazy style attributes, and then puts all of those `<p>` tags side-by-side with other parts of the site's layout, which means I can't just say "grab all the HTML inside of this one `<div>` and call it the chapter text".  

*The list goes on!*

All that to say, I cannot do the level of cleaning and verification that I do to supported sites' HTML for whatever random HTML you throw in a local chapter file. Due to this, it's entirely possible that the HTML that you provide won't be made into an XHMTL file which is universally liked by all ePub readers. Some are *much* more tolerant of problems than others.

If you're fairly technical and can figure out what, exactly, the issue is with the generated ePub's XHMTL files that is preventing some **modern** ePub reader from reading it correctly, *and* that issue isn't something that is obviously/easily fixable by you changing what you've put in the chapter HTML files, then *maybe* I'll think about adding a fix for it to the basic cleaning routines.

***TL;DR***  
In the end, "local stories" are probably what one would call an "advanced feature" given how simple FictionDL is intended to be.  
If you're having issues with it and are technical enough that you can articulate to me what is wrong, what you have tried to do to fix it, and any other details I may need to attempt to help you, then I *may* be able to help you out.
If not...sorry 😅. Like I said above, this *is* an "advanced" feature, and I'm only one person.
