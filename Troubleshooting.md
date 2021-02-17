## PythonAnywhere is giving an Unhandled Exception error.

The best place to start is your error log.

![Imgur](https://i.imgur.com/FoS4Fda.png)


Some common errors:

* ```ImportError: cannot import name 'app' from 'flask_app'```. 
This is likely because the WSGI is not configured correctly. In the **Web** tab, open the WSGI file ```...pythonanywhere_com_wsgi.py``` by clicking on its address. Check ```project_home``` contains the correct address of your ```.py``` file. In most cases this is ```/home/yourusername/appreciative-inquiry-tree-main```. If not, locate the ```.py``` file in the **Files** tab and note its address.

* ```ImportError: No module named [module]```. 
This is likely because the module is not installed. Open a Bash console and enter ```pip3.8 install --user [modulename]"```, replacing ```[modulename]``` with the name of the module from the error message. Note that it is literally ```--user```; do not replace this with your username.

## Something else is wrong.

* **The homepage at yourusername.pythonanywhere.com is blank.** <br> This is likely because the app is not finding any folders in your dropbox containing Excel files. The app expects each Appreciative Inquiry session to be in its own folder, and for that folder to contain only one Excel file. It expects them to be located in Dropbox/Apps/Appreciative Inquiry (or whatever you named your app when registering it with Dropbox). The Appreciative Inquiry folder icon should contain a small puzzle piece, indicating that it is linked with your app. Check the file structure of your dropbox, and whether your app is [linked with your dropbox](https://www.dropbox.com/developers) correctly.

* **The app is pulling data from the wrong Excel file.** <br> The app expects only one Excel file in each folder, and will read from the first one it finds. Ensure all Excel files you wish the app to read are in their own unique folders, and any Excel files you do not wish it to read are stored somewhere other than Dropbox/Apps/Appreciative Inquiry.

* **The wrong text is appearing on the tree / text is missing from the tree.** <br> This is likely because your Themes are not where the app expects them within your Excel workbook. Check your data entry structure matches the  [provided template](https://github.com/esther-rogers/appreciative-inquiry-tree/blob/main/excel_template.xlsx).

* **Images are not showing up.** <br> Ensure images are placed in their session's folder. Images also must be shared, with *anyone with this link can view* permission. <br>
Dropbox doesn't support image hosting such that they can be linked to directly and embedded in apps or HTML content. This app uses a workaround that is dependent on retrieving shared links and altering them to bypass the Dropbox preview content page. It is possible that future updates to Dropbox may prevent this workaround.

* **I've made changes, but they're not showing up.** <br> PythonAnywhere requires you to reload within its development environment before changes show up. You can do this in two ways:
	* In the file editor: Click the blue refresh button in the top left.
	* In the **Web** tab: Click the green Reload button at the top of the page.<br>
Alternatively, your browser may need a [hard refresh](https://en.wikipedia.org/wiki/Wikipedia:Bypass_your_cache#Bypassing_cache), forcing it to clear the cache and retrieve the page again. 