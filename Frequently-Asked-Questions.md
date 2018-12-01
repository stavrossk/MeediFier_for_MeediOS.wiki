The plugin says at startup that it can't connect to OSDb (opensubtitles.org). Can it still get susbtitles or identify videos by hash?

Yes, in this case MediaFairy will resort to an alternative method of performing these tasks instead of using the standard OSDb API.
What is the purpose of those media snapshots the plugin creates the first time I run it?

The media snapshots contain the list of files that the plugin analyzes the first time it is run. This keeps the plugin from re-analyzing the same files, thus reducing significantly the import time on subsequent runs.
I deleted all items from my library and started to re-import them but the media snapshot was recreated. I thought this should only happen the first time?

When all items are deleted from a library, the media snapshots will be re-created from scratch. This behavior is intentional.
I changed some settings in Simple configuration mode but when I switched back to Advanced mode some settings disappeared! What can I do to bring them back?

Uncheck and re-check the parent setting of the option you are missing. In most cases, the "Enable Media Importer" and "Enable Media Updaters" parent settings are the culprits.
In previous versions the plugin could distinguish different media types in directories which contained mixed content. Why did you remove this feature?

I removed it because the automated media type detector was not 100% accurate and sometimes confused some users. Besides, after I added support for MediaFolders general plugin, the user would have to explicitely define the locations of their diferrent media types anyway, so there wasn't much use of this feature anymore.
I'm receiving an error message when i try to open the plugin's configuration screen.

Most probably you have installed a Windows GUI changer/styler (Windowblinds or similar). Please add the MeediOS/Meedio configuration application to the program's exlusions list, temporarily disable it or uninstall it.