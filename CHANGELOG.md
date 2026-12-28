# Improvements to speech bubbles

Speech bubbles will now mimic the layout they would have in a chat like Whatsapp or Instagram.

Bubbles `- [0]` to `- [7]` are colored and sit on the right, like the messages you send. `- [8]` and `- [9]` are grey and sit on the left, like the messages you receive. It's still possible to create colored messages on the left by swapping the `-` with `1.` (ordered list item) so the syntax for a red message on the left would be `1. [0] text`.

See https://github.com/AnuPpuccin/AnuPpuccin/discussions/404 for more info.

# Other changes
- New design for the style settings page
- Fixed the windows titlebar button colors
- Fixed issues with tables
	- #401 #402 : Spacing issues when editing tables (fixed with help from @mercilesstutor-alt)
	- #330 : Table outlines were too dark
- Fixed issues with headers (with the help of @evictedcucumber)
	- #198 : Headers had a weird behavior when there was more than one line of text 
	- #365 : Custom header colors did not appear in previews
- Fixed issue where the hide comments setting would hide comments inside code blocks too (#344)
- The bold weight setting is now actually applied (#342)
