# storyinfo.json
The `storyinfo.json` file is how FictionDL knows what your local story's details are. It is required to be present in a local story's folder, and FictionDL will ignore your local story if it isn't there.

As the filename implies, the contents are in JSON format.  
Here's an example of a correctly formatted `storyinfo.json` file:

```json
{
    "info": {
        "title": "Tropes Town Troubles",
        "author": "Rick Astley",
        "url": "http://fakestorysite.fake/coolstorybro",
        "summary": "Gary Stu was just your normal, everyday, absolutely perfect young male. When his best friend Larry Blue goes off the deep end, what will happen? And where is Mary?",
        "series": "CrackFics",
        "ficType": "Parody",
        "warnings": "May cause groaning and eye rolling",
        "rating": "Fiction T",
        "genres": "Humor/Romance",
        "characters": "[Gary Stu, Mary Sue], Larry Blue",
        "wordCount": 10003,
        "datePublished": "12/24/15",
        "dateUpdated": "12/26/15",
        "status": "Completed"
    },
    "chapterTitles": {
        "1": "A Super! is Born",
        "2": "Under a Dark!Blue Sky",
        "3": "Enter the Love Interest"
    },
    "meta": {
        "type": "localstory",
        "version": 1
    }
}
```

## The Specifics
Now, while I've tried to keep the structure requirements for `storyinfo.json` files as flexible as possible, here are the things you need to know:

* You **MUST** include the `"meta"` object, with the same contents as shown above! FictionDL will completely refuse to touch your local story if you do not.
* You also **MUST** include the `"info"` object, for rather obvious reasons.
* Within the `"info"` object, you:
    * **MUST** include both the `"title"` and `"author"` strings, and they **must not** be null or empty.
    * *Can* exclude any of the other elements in the `"info"` object (or, set them to `null`/`""`/`-1`), and then they won't be on the title page.
    * Can use basic HTML tags in the `"summary"` string. The summary string will be run through some extra cleaning steps to help this work.  
    (By "basic" I mean things like `<i>`, `<b>`, `<u>`, `<br>` etc; *Not* things like `<h1>`, `<table>`, or something silly like `<blink>`)
    * Should not use HTML tags in any of the other string elements. FictionDL doesn't do extra cleaning for them, so you're much more likely to end up with a broken ePub.
    * Can use a different date format if you want to, the date strings aren't parsed or anything.
    * Could add other elements not shown here, but they will be ignored!
* You don't *have* to include the `"chapterTitles"` object. Here's how it works:
    * You can specify a title for the chapter whose content is in `#.html` by adding an element that looks like `"#": "[title]",` to `"chapterTitles"`. The title should be *plain-text only*.
    * When FictionDL is creating the ePub file, it will check to see if you've supplied a chapter name for each chapter.
        * If you have, and it isn't null or empty, it uses it.
        * Otherwise, it titles it "Chapter #".
    * What this means is that you can give all the chapters titles, some of the chapters titles, or even exclude `"chapterTitles"` entirely, it's up to you.

I've included an empty `storyinfo.json` below for you. As stated above, you must have a title and author string, but the rest of the elements are set in such a way that they won't be added to the title page if you don't change them.

```json
{
    "info": {
        "title": "title",
        "author": "author",
        "url": null,
        "summary": null,
        "series": null,
        "ficType": null,
        "warnings": null,
        "rating": null,
        "genres": null,
        "characters": null,
        "wordCount": -1,
        "datePublished": null,
        "dateUpdated": null,
        "status": null,
    },
    "chapterTitles": {
        "1": null,
    },
    "meta": {
        "type": "localstory",
        "version": 1
    }
}
```
