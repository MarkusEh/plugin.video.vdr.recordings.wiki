The plugin supports the KODI video library. For that, file structures as required by KODI (https://kodi.wiki/view/Naming_video_files) are created. Note: The VDR files will neither be copied nor be moved, just .strm files pointing to the actual video files will be created.

### Here is the howto:

**Music videos:**

If you have music videos, make sure to not mix them with other recordings in one folder.
Mark all folders containing music videos using the context menu. No automated detection.

**TV shows:**

If you have TV shows, make sure to not mix them with other recordings in one folder.
The plugin will automatically add SxxExx to the title of each TV show. If this is missing, mark the folder using the context menu. The SxxExx values are automatically created based on the recording time, starting with S01E01 for the first recording in the folder. If this is wrong, you can manually set the season and / or episode number for each recording. SxxExx of subsequent recordings will be updated automatically.

**Movies:**

This is the default. Except for folders, that only contain recordings with the same title. If this happens for a movie, for example because you recorded the same movie twice, you can change the content type of the folder with the context menu.

Once this is done, use the context menu of any folder to create the .strm files in:

* special://home/userdata/addon_data/Movies
* special://home/userdata/addon_data/TV shows
* special://home/userdata/addon_data/Music videos

After these files are generated, you can add the paths to your video library and scrap.

Note: The manual set information (folder content type, season and episode number) are saved in the VDR directory structure in files named "kodi". For that, you need write authorization in the VDR directory structure. There will be no other changes in the VDR directory structure