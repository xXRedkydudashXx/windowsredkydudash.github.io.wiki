Here is all of the exclusif JS functions from Windows Redkydudash.

# Windows
Used to create red virtual windows.

Functions
## CreateWindow(Width, Id, Title, HasCloseButton, HasMinimizeButton, HasMaximizeButton, HasHelpButton, BodyText, MessageIcon, MarginLeft, MarginTop, Button1, Button1Function, Button2, Button2Function, PlaySound)

* Width: the width of the window
* Id: a id that can be used for purpose
* Title: the title that is showed in the window
* HasCloseButton: determine by true/false if the window has a close button (that work)
* HasMinimizeButton: same but with a minimize button (that don't work)
* HasMaximizeeButton: same but with a maximize button (that don't work)
* HasHelpButton: same but with a help button (that don't work)
* BodyText: the text inside the window
* MessageIcon: if the window is a message box, then here is the icon from the left of the box. the icons are:
`"error"`: critial error icon
`"warning"`: warning icon
`"information"`: info bubble icon
`"question"`:  question bubble icon
* MarginLeft/MarginTop: the position of the window. if set `false`
* Button1: the text inside the center button, put `null` to have no center button
* Button1Function: the function of the button. for now, only 1 and 10 work but in the futur, js functions will work.
* Button2: the text inside the right button, put `null` to have no left button
* Button2Function: the function of the button. for now, only 1 and 10 work but in the futur, js functions will work.
* PlaySound: if there's a message icon then a sound will be played if set to `true`. the sounds are:
`"error"`: critial error sound
`"warning"`: error sound
`"information"` and `"question"`: exclamation sound.