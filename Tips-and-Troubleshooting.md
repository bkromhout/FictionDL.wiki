# Tips and Troubleshooting
I've done my best to include any tips or common issues (and possible solutions) here. If you have something you think should be added, don't hesitate to tell me!

## Tips

#### Running FictionDL in verbose logging mode<a name="verbose-mode"/>
If you're going to open an issue, I'd usually appreciate it if you include a copy of your verbose log (and if you don't, I will likely ask you for it anyway 😉).  
Or, maybe you just like logs, like I do.  
Either way, here's how to run FictionDL in verbose logging mode:
* **For the CLI**, simply run it with the `-v` option
* **For the GUI**, you need to start the GUI through the CLI so that you can add the `-v` option. You would do that by running this command:  
`java -jar "path/to/FictionDL.jar" -g -v`  
(The `-g` option tells it to start the GUI)

#### CLI alias (for OS X/Linux/Cygwin users)
If you're like me, and you prefer the CLI version of FictionDL, you probably *aren't* a fan of having to type all of the file paths every time you use it. So, create an alias for it in your `.bashrc` file, something like this:
```
alias fdl="java -jar \"path/to/FictionDL.jar\" -i \"path/to/fdl-input.txt\" -o \"path/to/Output Folder\" -c \"path/to/fdl-config.txt\""
```
Just replace the parts you need to so that they point to the correct locations, then you'll be able to simply run `fdl` from your terminal to run FictionDL.


## Troubleshooting
Categorized by feature, if applicable.

### Downloading and Saving Stories
#### The ePub file created for [story] from [site] is invalid/has weird characters
If FictionDL is giving you a bad ePub for a story on a supported site, please [open an issue here][issue-broken-story]. Be sure to include the info [in brackets] in that template, and I'll try to be as quick as possible in helping you out.

### Login Support
#### Stories from sites FictionDL logs into aren't working
If the site you're logging into has support for multiple themes, it's possible that the cookie that FictionDL gets when it logs in as you is making the site return HTML that doesn't use the default site theme.  
Some non-default themes change the HTML structure of a site too much, and I developed FictionDL to use the default site skin's HTML. The only solution I can think of is for you to change back to the default site skin.

### Miscellaneous
#### Weird log output/FictionDL crashed?!
It happens, no program is bug-free after all (I try my best though!).  
Run FictionDL again in [verbose mode](#verbose-mode), then [open an issue here][issue-gen] and be sure to paste a copy of your verbose log output.

[issue-gen]: https://github.com/bkromhout/FictionDL/issues/new
[issue-broken-story]: https://github.com/bkromhout/FictionDL/issues/new?title=Broken%20Story%20on%20[Site%20name%20here]&body=[Insert%20a%20link%20to%20the%20broken%20story%20here,%20and%20try%20to%20describe%20what%20is%20wrong%20with%20the%20ePub%20that%20FictionDL%20is%20making]&labels=Broken%20Story
