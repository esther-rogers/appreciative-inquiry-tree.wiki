This webapp is intended for deployment to a [platform-as-a-service (PaaS)](https://www.fullstackpython.com/platform-as-a-service.html). For this setup tutorial we'll use [PythonAnywhere](https://www.pythonanywhere.com/).

### Download the zip file

You will need to [download the zip file](https://github.com/esther-rogers/appreciative-inquiry-tree/archive/main.zip).

### PythonAnywhere account setup

If you haven't already, [create a new account](https://www.pythonanywhere.com/pricing/). A free beginner's account will be more than sufficient, unless you require a custom domain name.

After a quick tutorial, you'll be taken to your Dashboard. Click the **Web** link near the top right.

![Imgur](https://i.imgur.com/axqLyEL.png)

Add a new web app to your account.

![Imgur](https://i.imgur.com/7detHGR.png)

This app uses the [Flask](https://flask.palletsprojects.com/en/1.1.x/) framework, and Python 3.8.

![Imgur](https://i.imgur.com/kK1JhjG.png)
![Imgur](https://i.imgur.com/SsDWUp2.png)

Specify the directory for the main ```.py``` file. The default is fine as we'll change it later anyway.

![Imgur](https://i.imgur.com/YDRlyS3.png)

After a moment, PythonAnywhere will confirm your webapp has been set up.

![Imgur](https://i.imgur.com/GPrigQ7.png)

### Upload files.

Click the **Files** link near the top right.

Upload the [.zip file](https://github.com/esther-rogers/appreciative-inquiry-tree/archive/main.zip).

![Imgur](https://i.imgur.com/qI6kbNn.png)

You should see it in your root directory. 

![Imgur](https://i.imgur.com/YAUdIUl.png)

Click the **Consoles** link towards the top right.

Start a new Bash console, if you don't have one active already.

![Imgur](https://i.imgur.com/YGtxumF.png)

Enter ```unzip appreciative-inquiry-tree-main.zip```

![Imgur](https://i.imgur.com/QvcglDT.png)

(Be sure the filename matches your zip file; if it is called something other than ```appreciative-inquiry-tree-main```, alter the above command accordingly. If you're seeing ```unzip:  cannot find or open appreciative-inquiry-tree-main.zip```, mismatching names are most likely the cause.)

Close the console and return to the **Files** tab. You should see a new directory containing the necessary files.

![Imgur](https://i.imgur.com/qXHOBVy.png)

### Set source code location.

Go back to the **Web** tab, and scroll down to the **Code** section.

Click on the ```/home...``` link next to source code, and change the directory to appreciative-inquiry-tree-main (or whatever your zip file and newly created folder are called).

![Imgur](https://i.imgur.com/iFqckUi.png)

Open the WGSI configuration file and likewise change the project location.

![Imgur](https://i.imgur.com/HqAgtjN.png)


### Install required packages.

PythonAnywhere has many common modules [already installed](https://www.pythonanywhere.com/batteries_included/), however the [Dropbox Python SDK](https://pypi.org/project/dropbox/) is not one of them.

Open the Bash console, and enter ```pip3.8 install --user dropbox``` Note that the command is literally ```--user```; do not replace this with your username.

### Connect with Dropbox.

If not already done, you will need to [register your app with Dropbox](https://www.dropbox.com/developers).

![Imgur](https://i.imgur.com/ArzUgGT.png)

Once registered, it will look like this:

![Imgur](https://i.imgur.com/i09Hkup.png)

OAuth is not currently supported; you will need to generate an access token.

![Imgur](https://i.imgur.com/SLXx4DX.png)

Be careful to keep this token safe; if posting code publicly or passing it on to others, be sure to remove this token first.

In the **Files** tab of PythonAnywhere, open up ```flask_app.py```. Set ```token = "your token"```. Don't forget the quotation marks!
![Imgur](https://i.imgur.com/y7GPZLN.png)

Reload the page (top right).

![Imgur](https://i.imgur.com/gTUt7LU.png)

That should be everything! Not working? Check out [[Troubleshooting]].

## Optional additional steps:

### Change the explanatory text.
There is a short blurb at the top of the page explaining how the metaphor of the tree reflects the values of Appreciative Inquiry. This may be customised. You will need to upload a ```.txt``` file named ```blurb.txt``` to the Appreciative Inquiry folder in your Dropbox (the same place as each session's folder); the app will render this text instead of the default. Alternatively, you can alter ```get_fallback_blurb()``` within ```flask_app.py```; this is the text rendered when ```blurb.txt``` cannot be found in Dropbox.

### Adding images.
Images can also be displayed underneath the tree. A suggested use of this feature is including photos of Dreams projects.

To do this, place the images in the folder corresponding to the session report you wish them to be displayed in. Due to image hosting limitations imposed by Dropbox, only shared images with *anyone with this link can view* permission can be displayed, as the app depends on these links to display images.

### Source code control.
If you're editing code within the PythonAnywhere environment, you can enter git commands into the Bash console. See [this guide](https://blog.pythonanywhere.com/121/#keeping-our-code-under-control).