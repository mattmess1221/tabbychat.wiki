The 'General' settings menu contains several of the more important TabbyChat configurable settings.  In particular, these settings apply globally, to each and every server and/or world TabbyChat is used on.

The general settings are saved in a file called 'general.cfg', which can typically be found in _.minecraft/config/tabbychat_.

![General Settings](http://i.imgur.com/jZF2VCF.png)

#### TabbyChat Enabled
***
When enabled, TabbyChat provides the full functionality described here and throughout the rest of this documentation.  However, when disabled, TabbyChat will do it's best to affect as little as possible, restoring nearly all the behavior of vanilla Minecraft.  When disabled, the "*" [tab](Tabs) will still appear to allow continued access to the TabbyChat settings such that it could be re-enabled.

<a name="log-chat" style="text-decoration: none; color: #000;"><h4>Log Chat to File</h4></a>

***
When enabled, all chat received by the client will be recorded inside _.minecraft/TabbyChatLogs_.  The logs will be created as text files, with one text file per day, named following the scheme *TabbyChatLog_mm-dd-yyyy.txt*.  Each time the user connects to a different server, the line

> BEGIN CHAT LOGGING FOR \<Server Name\>(\<Server Ip\>) -- MM/DD/YY HH:MM

will be placed in the chat log to note the change.

#### Timestamp Chat
***
See the [Timestamps](Timestamps) page for more info.

#### Consolidate spammed chat
***
See the [Spammed Chat](Spammed-Chat) page for more info.

#### Default unread notification flashing
***
See the [Unread Notifications](Unread-Notifications) page for more info.