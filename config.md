0.1
(This article is not designed to be viewed in a web browser)

LoveShell's config is stored in the ~/.config/Love/shell.conf file.

You can change the settings in two ways.

1. Through the prompt
You can edit the settings directly from LoveShell using the LoveShell Settings prompt. 
After entering the prompt you may invoke the command:
set [property] [value] (alternative names: save, write)

You can check the property's value by invoking:
get [property] (alternative names: load, read)

2. By hand
You can edit the file directly using your favorite text editor, for example:
vim ~/.config/Love/shell.conf

Currently, the config file should include the following properties/keys:
* clock: [24h/12h/off]
* powerline: [on/off]
* pl_style: [sharp/round/pixels/ramp-up/ramp-down/fire/trapezoid]
* git_status: [left/right/off]
* floating_prompt: [on/off]
* help_line: [on/off]
* help_tip [on/off]
* legacy_symbol: [on/off]
* translate: [on/off]
* hist_length: [Integer]
* color_scheme: [one of the color_schemes from the ~/.config/Love/schemes.conf file]

For more info on every property look through the config file, you'll find comments 
describing every property there.