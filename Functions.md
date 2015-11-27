Here is a list of functions you can use when adding features to PolyExtend and creating add-on scripts. They should do mostly the same thing on both Beam and Twitch.

## addMessage(`name`, `message`, *`id [optional]`*)
This function prints a message in the chat, without actually sending it to other people. Useful for alert messages and for re-displaying deleted messages.

- `name` -
	The username that appears beside the message.
- `message` -
	The message itself.
- *`id [optional]`* -
	The #id that will be added to the message.

Example:

	addMessage("Matt", "Lasers are cool.", "chatmessage-c7d242a0-6c2a-11e5-86eb-6757f754213a");