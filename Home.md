# FictionDL
##### A fan-fiction downloader which tries to be simple, yet flexible.

## History
I originally created FictionDL to download stories off of FictionHunt.  
The first time it was "working", it was little more than a simple HTML scraper CLI tool which saved HTML files.  
Now, it supports multiple sites, has a GUI (though I still prefer the CLI version), and saves stories as ePub files 😃

So while this started as a little personal project simply meant to help me fuel a guilty pleasure, I've enjoyed using it to try things.  
For example, this project is my first real exploration into and application of [RxJava](https://github.com/ReactiveX/RxJava), which I've really grown to enjoy using.  
I've also gained additional experience working with and manipulating HTML/XHTML, as well as a variety of other areas of Java which I don't usually have the need to venture too deeply into (Creating a jar which can serve a CLI and JavaFX version of the app is probably the most notable).

So, despite my initial hesitance to release this project to the public, I eventually decided that I shouldn't miss a chance to showcase some of my code just because the FictionDL's purpose is rather personal/potentially embarrassing for me.

If you're a person who came here to actually *use* FictionDL and are not simply a company looking through my portfolio, you probably just skipped all of that to get to this next bit 😉

## [[Supported Sites]]


## Features
* Can be run as either a [[CLI-based app|CLI]] or a GUI-based app
* Stories are downloaded and saved as ePub files
* Sites which need it have cookie-based [[login support|Login Support]]
* The [[local fics|Local Fics]] feature lets you create stories from HTML-formatted text files on your computer

## Nerdy Stuff
For those who like these kinds of details
#### Java Libraries
* [JSoup](https://github.com/jhy/jsoup)
* [RxJava](https://github.com/ReactiveX/RxJava)
* [OkHttp](https://github.com/square/OkHttp)
* [Guava](https://github.com/google/guava)
* [Apache Commons Lang](https://commons.apache.org/proper/commons-lang/)
* [Apache Commons CLI](https://commons.apache.org/proper/commons-cli/)
* [epublib](https://github.com/psiegman/epublib)

I use [IntelliJ IDEA CE](https://www.jetbrains.com/idea/) as my IDE, and [Gradle](http://gradle.org/) to manage dependencies/build.  
They're both awesome, you should use them too.

Oh, and I use a MacBook Pro, so I haven't tested any of this on Windows. But hey, it's Java right? 😉
