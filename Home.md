# Introduction

TabbyChat is a client-side mod for Minecraft that aims to make the multiplayer chat interface more organized, managable, and user-friendly.  It can be installed (or loaded) into the Minecraft client by patching minecraft.jar or loaded at runtime via several different supported APIs.

## Primary Features

The primary feature of TabbyChat is to organize chat messages into different channels, and to represent those channels via [tab-like buttons](wiki/Tabs) displayed above the chat interface.  There are several different ways to configure TabbyChat to organize chat, including:
* [Auto-searching](wiki/Server-Settings#auto-search-for-new-channels) for new chat channels or PM messages
* Selecting the appropriate [Chat-Channel delimiters](wiki/Chat-channel-Delimiters) and [manually creating](wiki/Server-Settings#default-channels) the desired [tabs](wiki/Tabs)
* Using custom filters to direct messages matching the desired expression to a specific [tab](wiki/Tabs)

##### Custom Filters

Custom filters allow the user to tell TabbyChat to perform various actions when a chat message matches the defined Regular Expression.  These actions include the following:
* Highlight the matching text (with color and/or formatting)
* Play a notification sound
* Send the message to a specific [tab](wiki/Tabs)
* Send the message to all [tabs](wiki/Tabs)
* Prevent the message from displaying

## Additional Features

* [Unread Message Notifications](wiki/Unread-Notifications)
* [Timestamps](wiki/Timestamps) prepended to chat messages
* Suppress [spammed chat](wiki/Spammed-Chat) messages
* [Log all chat](wiki/General-Settings#log-chat-to-file) to logfile [with timestamps](wiki/Timestamps)
* Force [Unicode font rendering](wiki/Unicode-Rendering)
* [Interactive scroll bar](wiki/Dynamic-Chatbox#interactive-scrollbar)
* [Dynamically movable/resizable chat box](wiki/Dynamic-Chatbox)
* Customize the [number of messages retained](wiki/Advanced-Settings#chat-history-to-retain) (displayed) for each [tab](wiki/Tabs)
* Customize the [length of time a message remains on-screen](wiki/Advanced-Settings#chat-fade-time) during normal gameplay
* Each tab can have a ['command prefix'](wiki/Tabs#tab-settings) that can be applied to your messages
* [Multi-line chat](wiki/Multi-line-Chat) with [configurable transmission delay](Advanced-Settings#multi-chat-send-delay)
* New mouse controls and Key-binds added for interacting with TabbyChat

## Settings Interface

All TabbyChat settings are accessed and managed through the graphical settings interface.  These settings are split into the following categories:
* [General settings](wiki/General-Settings)
* [Server settings](wiki/Server-Settings)
* Custom Filter management
* [Advanced settings](wiki/Advanced-Settings)
* [Chat Channel settings](wiki/Tabs#tab-settings)

## Mouse/Keyboard Controls