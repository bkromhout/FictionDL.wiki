# History and Motivation
Fanfiction stories have been a guilty pleasure for me for a while now. I enjoy seeing what people can create when they choose to pick up an author's universe and run with it.  
Now, I won't deny that there is *a lot* of really terrible stuff in the world of fanfiction, and as such, it doesn't have the best rep. But it's one of the best feelings when you find a story which achieves the same level of quality as canon does, and those stories are what make fanfiction worth it.

I originally created FictionDL as "FictionHuntDL" to download stories off of (surprise!) FictionHunt. The first time it was working, it was little more than a simple HTML-scraping CLI tool which saved HTML files that only contained story text HTML without the rest of the page layout. I would then use those files with [Sigil](https://github.com/Sigil-Ebook/Sigil) in order to create ePubs for stories.

But of course, I wanted it to do *more*.

It's come a long way from there. It now supports multiple fan-fiction sites, the code structured in a way that is conducive to adding new sites, it has a GUI (though I still prefer the CLI version), and saves stories as ePub files all by itself 😃.

So while FictionDL started as a little personal project simply meant to help me fuel a guilty pleasure, I've enjoyed developing it, and have used it to learn new things and to increase my knowledge.  
For example, this project is my first real exploration into the Observer pattern through the use of ReactiveX's  [RxJava](https://github.com/ReactiveX/RxJava). While it's a rather fiddly thing at times, I've come to enjoy using it a lot.  
I've also gained additional experience working with and manipulating HTML, especially in the area of CSS selector strings thanks to [JSoup](https://github.com/jhy/jsoup).
It's given me a great excuse to venture into a variety of other areas of the Java API which I don't usually have any real reason to use as well. The most significant examples that I can think of being reflection and JavaFX, both of which I had never directly worked with before.

So, despite my initial hesitance to release this project to the public, I eventually decided that I shouldn't miss a chance to showcase some of my code just because FictionDL's purpose is rather personal and potentially embarrassing for me.

If you're a person who came here to actually *use* FictionDL and are not simply a company looking through my portfolio, thanks for taking the time to read this 😉.
