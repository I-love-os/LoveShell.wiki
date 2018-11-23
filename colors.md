0.1
(This article is not designed to be viewed in a web browser)

LoveShell (and other LoveX apps) store their shared color schemes in the ~/.config/Love/schemes.conf file.

There are two ways to modify and create color schemes.

1. You can use our dedicated app - LoveColor.

2. You can also edit the file directly by hand using your favorite text editor, for example:
vim ~/.config/Love/schemes.conf

We use hexadecimal color codes to express colors in the schemes, for example, #{"#FF0000".colorize(:red)} is red.
The syntax of each scheme is as follows:

scheme_name: {
  machine_color: "#FFFFFF"
  dir_color: "#FFFFFF"
  git_color: "#FFFFFF"
  git_diff_color: "#FFFFFF"
  font_color: "#FFFFFF"
}
(Of course those color codes are all white, it's just an example of how a scheme should be layed out.)

There is also one special color scheme, the no_truecolor color scheme. It is used when the terminal
you're using doesn't support true color.
That theme doesn't accept hexadecimal value. It uses color names instead. List of available colors 
is as follows:
* black
* white
* red
* green
* yellow
* blue
* magenta
* cyan/aqua
* light-gray/light-grey
* dark-gray/dark-grey
* light-red
* light-green
* light-yellow
* light-blue
* light-magenta
* light-cyan

! To be clear: you CAN'T use the color names in the normal schemes, and you can't use hexadecimal
! color values in the no_truecolor color scheme. The shell WILL crash.