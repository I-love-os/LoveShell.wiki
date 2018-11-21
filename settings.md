0.1
(This article is not designed to be viewed in the browser.)

You can enter the LoveShell settings prompt by entering the command "SETTINGS", "CONFIG" or "WIZARD".
While inside the prompt, you can invoke some special commands:
* get [property]         - Prints the value of the given property. (alternative names: read, load)
* set [property] [value] - Changes the given property to the given value. (alternative names: write, save)
* help [topic]           - Views the help article on the given subject (alternative names: get help)
* regen [option]         - Regenerates the given file. Available options are: config/configuration/settings, and 
                           colors/colors/schemes/colorschemes/color_schemes.

There are a couple of files on your system that are crucial for LoveShell to work. These files are stored in the ~/.config/Love/ directory. 
shell.conf has all the LoveShell's configuration inside it. You can regenerate it by using the "regen config" command. 
schemes.conf stores all the color schemes LoveShell and other LoveX apps use. You can regenerate it by using the "regen colors" command.
For more info on those two files and how to edit them, from the prompt or by hand, use "help config" and "help colors".

