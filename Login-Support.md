# Login Support
FictionDL will allow you to provide login credentials for a supported site if some/any of the stories on the site cannot be accessed without first logging in.

The way it works is simple:
1. You create another text file to be a config file (if you don't already have one), let's pretend it's called `fdl-config.txt`.
2. To add login credentials for a site, you add a block like this to that file:
```
site=[site code]
u=[site username]
p=[site password]
```
where [site code] is one of the options listed below.
3. You tell FictionDL where that file is when you run it. (For the CLI, you give it the `-c` option followed by the file path. The GUI is self-explanatory.)
4. That's it! As long as you provided a site code that is from the list below (*if it isn't exactly as shown below then FictionDL won't recognize it!*) and a valid username/password combo for that site, then FictionDL should be able to download stories from that site which would require you to log in to read them.

### Site codes for sites with login support:
* MuggleNet Fan Fiction: `MuggleNet`
* The Broom Cupboard: `The Broom Cupboard`
