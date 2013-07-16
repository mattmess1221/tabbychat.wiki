![Example of tabs displayed above chatbox](http://i.imgur.com/ns1NqVJ.png)

Example of tabs displayed above chatbox
***

The [tabs](Tabs) displayed above the chat box represent the different containers for chat messages.  They are only displayed when the chat box  is 'focused' (i.e. by hitting 't' or '/', depending on configured client keybinds).  To 'activate' a different [tab](Tabs) (display its chat), simply click on  it.  Multiple [tabs](Tabs) can be activated by holding down the Control key while clicking.  [Tabs](Tabs) can be deleted altogether by holding down Shift while clicking.  The currently-active [tabs](Tabs) are displayed in blue while [tabs](Tabs) containing [unread chat](Unread-Notifications) are red (this is cleared by activating the [tab](Tabs)).

The Master [tab](Tabs), denoted by an asterisk, is a special case and exempt from most of the rules that are applied to the other [tabs](Tabs).  Every chat message will always be sent to the master [tab](Tabs), with no exception.  The master [tab](Tabs) will never display any [unread notifications](Unread-Notifications).  Additionally, the master [tab](Tabs) cannot be deleted, and it always displays first in order.  Shift-clicking on the master [tab](Tabs) results in the settings interface for TabbyChat being displayed.
***

### Tab Settings
![Tab settings interface](http://i.imgur.com/9nwCQq7.png)

The tab settings window can be accessed by Right-clicking on a tab (excluding the master).  This window will contain the name of the tab displayed at the very top (which cannot be changed).  The settings that can be configured through this window are as follows:
* Alias: An alternate display name for the [tab](Tabs)
* [Unread Notifications](Unread-Notifications): Enable/Disable unread notifications for this tab here
* Chat command prefix: If this [tab](Tabs) is the only one currently active and the chat interface is entered (e.g. by hitting "t"), the contents of this box (followed by a space) will be automatically entered into the chat input box, and placed at the beginning of each transmission for multi-line messages that require multiple transmissions.
* Hid prefix while typing: With this enabled, a defined command prefix will not be entered in the input box while the user is entering text.  Instead, TabbyChat will prepend the command prefix to any chat messages just before they are sent to the user.  However, if the user enters a message that begins with a forward-slash, TabbyChat will abort this attempt and ignore the command prefix.
* Position: Use the "<<" and ">>" keys to change the order this tab is displayed in.  Note that no tab besides the master tab can be in position #1.