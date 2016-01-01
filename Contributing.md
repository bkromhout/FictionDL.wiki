# Contributing

If you're java-savvy, and want to contribute to FictionDL, then feel free to submit a pull request.

## All Pull Requests:
Please make sure that you keep these things in mind:
* I am willing to add your github name to the CONTRIBUTORS file if you'd like, or you may add yourself in your changes.
* Please make sure that your code follows the existing code style.
* Do not make drastic/sweeping changes to the structure of the project (i.e., changing the directory structure, switching a library out for another library, etc.)
* FictionDL is built using the [Gradle](https://gradle.org) build system.
* Make sure that any code you submit is well-tested, especially if you have changed/added something affecting multiple sites' logic!

## Pull requests which add support for a new site:
In addition to the above:
* Please, ***Test your code!***  
At the end of the day, FictionDL is my project and I will, of course, take the time to investigate and fix any bugs which crop up. *However*, I'd much prefer that your code is as robust as possible from the start.
    * If you get halfway in your efforts, but find that you have run into an issue, please contact me somehow and we can try and figure it out.
    * If you decide at some point that you do not wish to continue, I may be willing to adopt an effort and complete it, provided that the site is not impossible to work with and that you've done a fair amount of work**\*** in the first place.
* If the site you're adding support for has ***some*** (as in, not *all*) of its stories behind a login wall, I will still merge your pull request even if it doesn't add support for those stories, and will finish doing that myself.
    * I would prefer that you do it yourself, but I understand it can be tricky if you aren't familiar with mocking/intercepting network traffic, and I'd have to make an account for myself anyway to ensure that I can keep testing the site later. With that being said...
    * I won't accept a merge request for a site if I cannot get a login for it, because I won't be able to continue to test that site in the future. Sorry, I hope you understand.
* Understand that I **will not** merge any pull requests which add support for a new site until you have provided the list of story URLs which you tested it with.  
I would prefer at least 2-4, but if there are a number of "common edge cases"**\*\*** for that site's stories, more is better.  
The reason I require this is both to convince me that you *have* tested your code to confirm that it creates valid ePubs, and so that I can add them to my full list of test URLs to ensure that I don't accidentally break that site's code in the future.
* Please include a short blurb of text describing how each URL provides a different test case, for example:  
    * [URL a]: This is a chaptered story which has all of the details a story can have on this site.
    * [URL b]: This is a oneshot story which has all of the details a story can have on this site.
    * [URL c]: This story requires a user to be logged in to access it.
    * [URL d]: This story doesn't have some of the details present, which is common of many of this site's stories.
* As you can probably tell, choosing a good set of test URLs is much easier to do if you yourself *actually use* the site. I certainly won't discourage you from trying to add support for a site you don't frequent, but it is something to keep in mind.

<small>
\* Simply creating new `Site` and `ParsingDL`/`EpubDL` subclasses and stubbing them out does not constitute "a fair amount of work".  
\*\* For example, FanFiction.net stories commonly lack a genre, or characters, or both. They also don't have a chapter count if there is only one chapter. Since all FFN story details are in a single string in the HTML, rather than individual elements, it takes a bit of effort to ensure that everything is parsed correctly. Look at the [FanFictionStory.java][ffn-story-java] file to see what I mean.
</small>

[ffn-story-java]: https://github.com/bkromhout/FictionDL/blob/master/FictionDL/src/main/java/bkromhout/fdl/storys/FanFictionStory.java
[siye-story-java]: https://github.com/bkromhout/FictionDL/blob/master/FictionDL/src/main/java/bkromhout/fdl/storys/SiyeStory.java
