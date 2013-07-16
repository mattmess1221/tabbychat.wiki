The custom 'Filters' settings menu contains the interface for creating, configuring, and managing user-defined filters.  These filters are stored on a server-by-server basis (same as [Server Settings](Server-Settings)).

The collection of custom filters for a server are saved in a file called 'filters.cfg' located in a separate folder for each server, where the server folders can be found in _.minecraft/config/tabbychat_.  For server-folder naming convention, see [Server Settings](Server-Settings).

![Filter Interface](http://i.imgur.com/2N0YTPE.png)

####Filter Name
***
The name given to a filter.  The only purpose to this name is to help the user remember the purpose or function of the filter itself.

####Send matches to tab
***
When an incoming chat message matches a filter, these options are some of several available defining an action TabbyChat can take.  In particular, these options define additional places the matching messages should appear in.
* **All tabs**: Incoming messages matching the filter expression will be displayed in all currently-existing tabs
* **Tab Name**: Matching messages will be displayed in a [tab](Tabs), which is created if it doesn't already exist, with the defined name.

####Hide matches from chat
***
When this option is enabled, incoming messages that match the filter will only be displayed in the master tab, and will not appear in any other tabs.  (See Notes)

####Highlight matches
***
This option forms a set of options along with the following 'Color' and 'Format' options.  Using this, when the filter's expression matches a portion of an incoming message, the matching portion will be displayed with the defined text color and style.

####Audio notification
***
This option forms a set along with the following 'Sound' option.  Using this, when the filter's expression matches a portion of an incoming message, the sound defined in the 'Sound' option will be played.

####Inverse match
***
With this option enabled, TabbyChat will the consider the filter to be matching an incoming message if the expression doesn't match **any** portion of an incoming message.

####Case sensitive
***
When this option is enabled, TabbyChat will apply the filter expression in a manner that the letter case must match as well.  By default, expressions are case-insensitive.

####Expression
***
This is the **single most important setting** for a custom filter.  The text box here contains the Regular Expression (in conventional Java syntax) which should be applied to each incoming message in order to locate a match for the filter. (See Notes, References)


##Notes
***
In order to provide predictable and sensible behavior, some options may be disabled depending on the state of other options.  Here is a list of situations where some options are disabled:
* 