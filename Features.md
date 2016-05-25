All this mod does is prevent the display of chat messages from channels that you have chosen to disable. This is easily done through the options menu, accessed by pressing the colon (;) key. The key can be changed from the regular Options > Controls and under "Mod Keys".

![](http://puu.sh/io0pg/e71502a5bd.jpg)

To enable or disable a chat channel, simply click on the button to toggle it (duh). All channels and options are on by default, meaning every time Minecraft is started up.

The "Other Options" are a little different. Keeping "Always Show Staff" enabled means that no matter what channels you're ignoring, when staff members talk, they will still show up, useful maybe for when Aerryl hosts MA Archers :P Similarly, with "Show Own Name", whenever someone says your full name (not case-sensitive) in chat, it will also display.

If you attempt to talk in a channel that you have as disabled, ChannelFilter will still display the message you sent but also alert you that you are talking in a hidden channel.
![](http://puu.sh/gcRdl/ff97a93819.png)

Since ChannelFilter v1.2.1, there is also the ability to ignore all help channel, trade channel, and global channel messages from all players of a specified faction. The commands for doing so can be found [here](https://github.com/Kyzderp/ChannelFilterMod/wiki/Commands). Note that the "Show Staff" and "Show Own Name" preferences will override the faction ignoring.

Since ChannelFilter v1.3.0, personal messages (PM) can be ignored. You can toggle whether you want an automated message to be sent to anyone who tries to PM you, using the small button with the alert icon next to the PM button. If it is green, people who try to PM you will be sent a message "This user has PM disabled and cannot see your messages." Clicking the button turns the icon red and disables the automated message. In ChannelFilter v2.1.0, you can now set a whitelist for players who will be able to PM you even if you have PM disabled. Use /cf whitelist for this.

Note that this mod cancels the chat message packet completely, so if you are ignoring a chat channel, it will NOT get logged into your client logs at all, including TabbyChat logs. Disabling a chat channel will override TabbyChat, meaning it still won't show up even if your TabbyChat is tabbed onto that channel. The main downside to this is that even after you re-enable a chat channel, you will not see the previous messages that had been sent while you had it disabled.

To download and install, click [here](https://github.com/Kyzderp/ChannelFilterMod/wiki/Download-and-Installation).