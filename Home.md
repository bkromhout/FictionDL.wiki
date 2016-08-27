# FictionDL
##### A fanfiction downloader which strives to be simple, yet flexible.

## Usage
**You need Java 8 installed to run FictionDL.**

Basic usage of FictionDL is simple; you create a plaintext file with links to stories from [Supported Sites](../../wiki/Supported-Sites), one per line, and tell FictionDL where that file is. It will download those stories and save them as ePub files.

It can be run as a CLI app by running `java -jar FictionDL-{version}.jar`, or as a GUI app by double-clicking the jar (Or, if you're feeling really adventurous, you can run the CLI app with the `-g`/`--gui` option).  
For help with the CLI app, run it with the `-?`/`--help` command.

## [[Supported Sites]]

## Features
* Can be run as either a CLI-based app or a GUI-based app
* Stories are downloaded and saved as ePub files
* Sites which need it have cookie-based [[login support|Login Support]]
* The [[local stories|Local Stories]] feature lets you create stories from HTML-formatted text files on your computer
* The [[detail tags|Detail Tags]] feature allows you to manually specify (and override) story details in the input file

## [[History and Motivation]]

## Nerd Stuff
For those who like these kinds of details
#### Libraries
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
