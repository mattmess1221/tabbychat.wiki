'Spammed chat' refers to instances where a player may chat the same message over and over, likely making use of the built-in send history to repeat their message very quickly.

![spammed chat](http://i.imgur.com/DCCRLbs.png)

'Consolidate spammed chat' is an option available in the General Config screen.  When this option is enabled, occurrences like those seen above are now displayed like this:

![spammed chat](http://i.imgur.com/dT0D7Ln.png) fix this

A check is performed for message content equality (minus any present timestamps) on a [tab](wiki/Tabs) by tab basis.  If two consecutive messages are equal, a counter is appended to the end of the message instead of displaying the new message.