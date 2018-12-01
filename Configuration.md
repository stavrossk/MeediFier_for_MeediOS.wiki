'''Setting Media and Metadata Locations'''
:'''Note:''' The settings to define media and metadata locations shown below are only applicable to the '''MeediOS''' version of the plugin. For the Meedio version, media and metadata locations are still set/configured from the plugin's configuration screen, since the MediaFolders and MetadataFolders plugins don't exist for Meedio.

::The first thing that needs to be done after installation is setting the locations of your media on disk. The first three settings on the image below are made for this task. Click on the corresponding "..." button for each media type you wish to set the locations for. On the dialog that comes up select the 'default' profile to use the default, globally used locations or select 'Custom' to define custom locations only used by this plugin.

::With the last three settings you can configure where metadata should be stored on disk (images or other types). Click on the corresponding "..." button for each media type you wish to set metadata locations for.

:http://stashbox.org/992998/Media%20and%20Metadata%20locations.jpg:

'''Simple Configuration Mode - Selecting & one-click Importing/Updating of Media Sections'''
::The first section of the importer settings on Simple mode allows you specify the libraries you wish the importer to create (if running for the first time) or update for each individual media type, as shown on the uppermost part on the screen below. The lowermost settings group allow you to select which media sections you wish the importer to update each time it runs. :::'''NOTE:''' Each 'import and update' setting combines two diferrent tasks which can be seperately enabled/disabled in Advanced mode: Importing and Updating. Importing is responsible solely for importing the media files from disk, analyzing them and possibly acquiring media information. Most other tasks including online identifying and metadata downloading are accomplished on the Updating phase as we will see later in this document.

:http://stashbox.org/993015/Simple%20-%20Media%20Sections.jpg:

'''NOTE:''' You will need to create the Libraries ''FIRST'' in order for them to appear in the drop down.

'''Advanced Configuration Mode - Media Importing'''
'''Media Importer'''

::This section controls which types of media you wish to import from disk into their corresponding library section. Simply check the box of the Media Type (Movies, Music, TV Shows, Games or RSS news) you wish to import from disk. :::'''A word about detecting media files and acquiring key information that describes them:''' :::Conventional file importers allow the user to provide a list of file extensions that he/she wishes to be imported. In MediaFairy however, the plugin automatically builds a list of file extensions which are detected to contain video or audio. So in most cases, the built list of file extensions will not need any changes. However if you wish to manually add file extensions to the known list, you can add a video extension by editing the 'video_extensions.txt' file or add an audio extension to the 'audio_extensions.txt' file. Both files are located in the plugin's installation folder in ...\MeediOS\plugins\import\MediaFairy (for MeediOS) or ...\Meedio\plugins\import\MediaFairy (for Meedio). :::General-purpose file importers also use a user-defined set of tag masks or regural expressions to extract additional information about a file and import this information into custom library tags. In MediaFairy this task is automated. The plugin finds and extracts from the file/folder structures additional information which describe the file in question, to be possibly used later to identify the file through the available online databases or just for display in the frontend.

:http://stashbox.org/993049/advanced%20-%20media%20importer.PNG:

'''Film Importing Options'''

::This settings group appears if the 'Import and update Movies' option in Simple mode or 'Import Films' option of Media Importer in Advanced mode are enabled. It contains options to define what types of local disc backups of films should be imported into library, among other options. :http://stashbox.org/993669/simple%20-%20film%20importing%20options.PNG:

::'''Import DVD images containing films''' :::Imports DVD image files that are detected to contain films. Supported file types are .iso,.img,.bin . Note that if you use an external player, it has to support direct playback of disc images.

::'''Import BluRay images containing films''' :::Imports BluRay image files that are detected to contain films. Note that if you use an external player, it has to support direct playback of disc images.

::'''Import DVD film back-ups (preserved disc structure''' :::Imports local backups of DVD films. The file/folder structure must be the same with the original disc. The folder containing the backup will be used to determine the name of the film.

::'''Import multi-part RAR archives as films''' :::Imports the first part of a multi-part RAR archive which contains a film. Note that if you use an external player, it has to support direct playback of RAR archives.

::'''Override automated film title locator''' :::If the automated film title locator fails to correctly locate the titles of your films in their paths (file name or folder name), please check this setting to manually override it.

'''RSS Importer'''

::This settings group appears if the 'Import RSS news' option of Media Importer in Advanced mode is enabled. It allows you to add the RSS feeds you wish to import and also choose if you want to download the images that the feeds contain locally: :http://stashbox.org/993877/advanced%20-%20rss%20importer.PNG:

::'''RSS feeds to import:''' :::Here you can define the URLs of the newsfeeds you wish to import into the News section.

::'''Download feed images''' :::Choose this option if you want to download the newsfeeds' images locally.

::'''RSS images location:''' :::Allows you to define the location where the images of the newsfeeds will be stored.

'''Media Analyzer'''

::This section appears if the option 'Enable media importer' is enabled. Media Analyzer is responsible for analyzing the media properties of files, and determining if they are valid media files. These media properties can later be imported into the Meedio/MeediOS library, to be used by themes which can display such information. :http://stashbox.org/993695/Advanced%20-%20media%20analyzer.png:

::'''Re-scan media files missing from library''' :::This setting determines if media files already scanned (but currently not present in any media section) will be re-scanned and re-imported. With a slight importing performance impact, this feature will resolve two problems: :::1) Items which were removed by mistake will be re-imported. :::2) If any of the root media folders are set to a location for incoming downloads and the download is not completed before MediaFairy scans the media file for the first time, it may not be detected as a media file and thus not imported. Having this option enabled however will force a re-scan of this media file on all subsequent runs until it is finally analyzed correctly and imported. If none of the above functionality is needed for your routine usage, you may disable this option for a slight importing performance gain.

::'''Import media information''' :::Modern themes for Meedio/MeediOS frontends have the capability to graphically display digital media information for films or series, for example the video/audio format or quality. Would you like the plugin to automatically import this information?

'''Additional Tags to Import'''

::This section appears if the option 'Enable media importer' is enabled. The options here allow you to import additional tags which describe the media file, such as file creation or modification dates. :http://stashbox.org/993866/advanced%20-%20additional%20tags%20to%20import.PNG:

::'''Import file creation date''' :::Imports the date the media file was created.

::'''Import file modification date''' :::Imports the date the media file was modified.

::'''Import date added to library''' :::Imports the date the media file was added to the library.

'''Media Watcher'''

::This section appears if the option 'Enable media importer' of Media Importer in Advanced mode is enabled. Media Watcher can monitor your media folders for newly added media files in real-time and import them into library almost instantly as they are created. This feature requires the MediaFairyWatcher Windows service to be installed and running. :::'''NOTE:''' Please avoid setting to watch a folder where incomplete or damaged files may reside. Doing so may compromise the performance of media importing and online identifying, since the media properties of incomplete or damaged files sometimes cannot be read properly.

:http://stashbox.org/993889/advanced%20-%20media%20watcher.PNG:

::'''Enable Media Watcher''' :::Enables or disables the Media Watcher. This setting will also start or stop the Windows service accordingly.

::'''Use root media folders as directories to watch''' :::Enable this option for Media Watcher to use your already defined media sources as the folders to watch for new media. Disable it to seperately define a different set of folders to watch.

::'''Include subdirectories''' :::Enable this setting to also watch inside subdirectories of the root media locations.

::'''Addition mode for new items:''' :::Controls if newly found media files will be imported and updated, or imported only.

::'''Organize imported files using Media Organizer settings''' :::Check this option to automatically rename/move the new media file after it is imported according to your Media Organizer preferences.

'''Archive Extractor'''

::This section appears if the option 'Enable media importer' of Media Importer in Advanced mode is enabled. Archive extractor can automatically extract .ZIP and/or .RAR archives contained in your specified media sources and import the media files they may contain.

::[[File:Advanced_-_archive_extractor.PNG]]

::'''Auto-extract compressed archives''' :::Enables or disables the archive extractor.

::'''Delete archive after extraction''' :::When an extraction process is succesful, the original archive can be optionally deleted, in order to free the disk space used by that archive.

::'''Maintain at least this amount of free space''' :::Specify here the amount of free disk space (in Megabytes, MB) you would like the plugin to always mantain. When this limit is exceeded, the extraction process in question will be skipped.

'''Advanced Configuration Mode - Media Updating'''
'''Media Updaters'''

::Media Updaters are responsible for identifying, downloading metadata for (details, images, subtitles or other) and organizing your media after they are imported from disk into your library. ::Here you can select the media types you want MediaFairy to update.

::Checking the ''Enable Media Updaters'' option will show all settings relevant to Media Updating. ::Unchecking it will hide these settings and also disable updating for all media types, regardless of your selections below to update or not a certain media type.

::[[File:Advanced_-_media_updaters.PNG]]

'''Video Identfier'''

::This section appears if the option ''Enable Media Updaters'' of Media Updaters settings group in Advanced mode is enabled. ::Video Identifier is assigned with the task of uniquely identifying you videos, in order for the plugin to be able to later download details or other metadata for them. In this settings group you can select which methods you want MediaFairy to use to identify your videos and also set the priority these methods will be used.

:::'''NOTE:''' As of v0.6, the only setting that applies to both movies and tv shows/series, is the ''Enable video fingerprint identifier'' setting. All other settings of the Video Indentifier apply to movies/films only.

::[[File:Advanced_-_video_identifier_settings.PNG‎]]

