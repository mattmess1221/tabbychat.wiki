Unicode rendering is an included feature in vanilla 1.7, so it has been removed from TabbyChat. This page will stay in its current state for reference.

Unicode font rendering refers to an alternate method for displaying text that is built-in to the native Minecraft client.  This method uses a large collection of glyph images (packaged inside minecraft.jar) as the source of character images instead of the image typically supplied with texture packs (such as the default).

Typically, the application of this method is handled by Minecraft itself - the glyph images are referred to when necessary for special characters.  For certain supported languages that make common use of special characters, unicode font rendering is always enabled.  For other languages, such as English, it is not.

![unicode rendering example](http://i.imgur.com/5pXl0gR.png)

This option, found in the Advanced menu, allows you to forcefully apply the unicode fonts to all TabbyChat GUI objects as well as the chat interface.  TabbyChat will restore the font renderer to whichever method it would normally employ outside of these situations.