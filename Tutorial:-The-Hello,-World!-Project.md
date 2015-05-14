The given above information is enough to write test code, but to wire up all these details into a clear picture, I offer you a small tutorial which writes a test from the grounds up.

*The example we are going to write will launch the Android Wi-Fi settings page and will check that the Wi-Fi connection signal is excellent*.

First of all, the PyDev project setup for dummies. Skip it if you know how to do it. I use Eclipse 4.3, check specs for other versions though I think the steps should be similar.

## 1. Set Up the PyDev Project ##

### 1.1. Add the project to workspace ###
Start from **File** > **Import** > **Git** > **Projects from git** and providing these details:
![Provide the repo settings][20]

During the wizard, specify the project destination inside your workspace:
![Add the path within your workspace][21]

Click **Next** like hell and **Finish** in the end.

The sad news is that this wizard will fail to complete (crash-boom-bang). The good news is that it has created the directory and cloned the code into it, so we only need to create a new project associated with the code.

Do it by running **File** > **Import** > **Existing Projects into Workspace**. In the form that opens specify the name corresponging to the path you've used to clone the repo (*imagrium* in our example) and  _Jython_ as the interpreter. Click the *Please configure your...* link and click *New*. The interpreter executable (`jython.jar`) is found in the `env/` directory within the project root, you need to provide it when configuring the project interpreter.

**Note**: I add the pysrc package as I believe it serves for debugging purposes, so please add it too.

![The interpreter settings][22]

This time it creates the project we need, but it reports the problem with the interpreter. Go to **Properties** (right-click the project root) > **PyDev - Interpreter/Grammar** and provide the interpreter you've just configured. Again :)

### 1.2. Add a Run Configuration ###

Check that Eclipse uses the x64 JVM by navigating to **Window** > **Preferences** > **Java** > **Installed JREs** (the x64 version must be given in bold).

Create a Run Configuration by navigating to **Run options (the arrow next to the green icon with a triangle)** > **Run Configurations**. Click **Jython run** and provide the project (*imagrium*) and the main module (`run.py`):

![Run configuration parameters][23]

... and in the **Arguments**, specify the config file you'll use:

![enter image description here][24]

**IMPORTANT1**: Check that your `conf/android_settings.conf` file has **debug = True**. This flag tells the system not to create a snapshot before launching tests and will save you a minute or two each time you would like to launch a test for some verification/demonstration/debugging purposes.

**IMPORTANT2**: For the demo purposes, I use the Nexus 4.2 hdpi (480x800) emulator and highly recommend you to use the same device to avoid collisions with os-specific resources for now.

Click **Run**. The system should find the simulator borders by outputting these lines to the output:
```
Loading resource: res/pages/android/hdpi/core/verticalBorder.png
Loading resource: res/pages/android/hdpi/core/horizontalBorder.png
```
and without throwing the AssertionError exception... And then **it should fail** to launch an app as we hasn't yet specificed it.

If the system is having problems with finding the emulator frame, view and update the resources in `res/pages/android/hdpi/core`. If the system cannot run the launch script, check that your emulator/app is correctly described in  `conf/android_settings.conf`. 

Weeee! I've created your first project! Good work so far! 

Enough for buttons and windows! Let's get busy with coding!

## 2. Add App Pages 
### 2.1. Adding The First Page
Imagrium is all about pages, so let's write some pages first. Before writing new pages, let's get rid of the legacy pages in the project you've got from Github. Don't be shy to remove the contents of `src/pages` (leave only **\_\_init\_\_.py** in the dir root, Jython needs this file to discover modules). 

We are going to run on Android, so the page should additionally have the respective Android class (refer to [Pages Hierarchy][25]).

Hands in code! Add the `wifi_settings.py` to `src/pages` with the following contents:

``` python
from src.core.page import Page, ResourceLoader
from src.core.r import Resource

class WifiSettingsPage(Page):    
           
    def __init__(self, box, settings):
        super(WifiSettingsPage, self).__init__(box, settings)
              

class WifiSettingsPageAndroidHdpi(WifiSettingsPage):
    pass
```

this is the backbone of any page - a constructor and the Android version of the page.
### 2.2. Adding Resources and Other Pages
The second step is to connect the Wi-Fi properties icon ![The Wi-Fi icon][26] to the `WifiSettingsPage` page.

For this, firstly we need to save the associated asset to a directory within our project. Grab the icon using your favorite graphics editor, create a new directory `res/pages/android/hdpi/wifi_settings` and put the icon (we called it `connectionPropertiesIcon.png`) into the directory.

Then declare the icon in `WifiSettingsPage` to be able to manage it by adding the `ResourceLoader` declaration (see [Resource Definition][27]).

The updated class will look like:

``` python
class WifiSettingsPage(Page):    
    
    connectionPropertiesIcon = ResourceLoader(Resource.connectionPropertiesIcon)           
    
    def __init__(self, box, settings):
        super(WifiSettingsPage, self).__init__(box, settings)
```

Additionally, you need to map the `Resource.connectionPropertiesIcon` variable to the image path in the file `src/core/r.py`, inside the `Resource` class (you can add it just to the first line after the class declaration).

``` python
class Resource:
    connectionPropertiesIcon = "res/pages/android/hdpi/wifi_settings/connectionPropertiesIcon.png"
``` 

One more note: It is a good practice to verify that the page actually has this icon as more or less this assures us that we are on the page we wish. To verify the icon presence, update the `__init__` method to look like:

``` python
class WifiSettingsPage(Page):    
    
    connectionPropertiesIcon = ResourceLoader(Resource.connectionPropertiesIcon)           
    
    def __init__(self, box, settings):
        super(WifiSettingsPage, self).__init__(box, settings)
        self.connectionPropertiesIcon = self.box #limits the search region to the emulator frame
        self.checkIfLoaded(['connectionPropertiesIcon']) #checks that all resrouces in the list are present
```


Fine, the Wi-Fi properties icon is declared, it's time to wire it with the properties page. For this, we need to add a new method `openConnectionProperties` to the `WifiSettingsPage` class so that the class will be updated to:

``` python
class WifiSettingsPage(Page):    
    
    connectionPropertiesIcon = ResourceLoader(Resource.connectionPropertiesIcon)           
    
    def __init__(self, box, settings):
        super(WifiSettingsPage, self).__init__(box, settings)
        self.connectionPropertiesIcon = self.box
        self.checkIfLoaded(['connectionPropertiesIcon'])
        
    def openConnectionProperties(self):
        self.connectionPropertiesIcon.click()
``` 
We're almost done, but as we use PageObject, we need another page - `ConnectionPropertiesPage`.

Again, add the new file `connection_properties.py` next to `wifi_settings.py` and add the page skeleton:

``` python
from src.core.page import Page, ResourceLoader
from src.core.r import Resource


class ConnectionPropertiesPage(Page):    
    connectionStatusLabel = ResourceLoader(Resource.excellentStatusLabel)

    def __init__(self, box, settings):
        super(ConnectionPropertiesPage, self).__init__(box, settings)
        self.waitPageLoad()
        self.connectionStatusLabel = self.box #limit the search area to the emulator box
        self.checkIfLoaded(['connectionStatusLabel'])              

class ConnectionPropertiesPageAndroidHdpi(ConnectionPropertiesPage):
    pass
```
As you can see, we've addded the `connectionStatusLabel` resource and assigned the `Resource.excellentStatusLabel` path to it. Please add the resouce and mapping as you did in the previous step.

A user should see `connectionStatusLabel` when they open the page, so it is reasonable to add the check-up of this resource to the page initialization phase, but before that we need to be sure that the page is loaded. These two thoughts are implemented in `self.waitPageLoad()` and `self.checkIfLoaded()` calls of the code above. 

The last step is to tie the two pages together. Update the `openConnectionProperties` method of `WifiSettingsPage` to look as follows:

``` python
    def openConnectionProperties(self):
        self.connectionPropertiesIcon.click()
        return ConnectionPropertiesPage.load(self.box, self.settings)
```
Now we have two pages, and the first one, the Wi-Fi settings page, returns the connection properties page on calling `openConnectionProperties()`. 

## 3. Add a Test
Our test will simply checks that the connection status is *Excellent*. Before writing a test, please remove the contents of the `tests/` directory. When done, add the file `wifi_connection_status.py` to `tests/` and update it to look like:

``` python
from src.core.app_launcher import AppLauncher
from src.core.testcase import AppTestCase
from src.pages.wifi_settings import WifiSettingsPage


class CheckWifiConnectionStatus(AppTestCase):
       
    def testConnectionStatus(self):
        wifiSettingsPage = WifiSettingsPage.load(AppLauncher.box, self.settings)
        wifiSettingsPage.openConnectionProperties()
```
Nothing new here. The system loads the first page and this page requests the connection settings. Exciting! Time to configure and run this test.
## 4. Run a Test
Before we run this test, make sure your configuration file (`conf/android_settings.conf`) has these settings:
[OS]
debug = True

----------

[App]
name = com.android.settings/.wifi.WifiSettings

----------

[Page]
launchPageClass = src.pages.wifi_settings.WifiSettingsPage

----------

[System]
testcaseFilter = 

The first setting tells not to run the whole snapshot preparation routine, the second asks to launch the Wi-Fi settings activity, the third asks the system to launch the respective page on the activity start, and finally the last parameter requests to run all tests we have in the `src/tests` directory.

Now you can start the emulator, wait till it is loaded, and then click **Run** in Eclipse.
You should see this:
 [![Hello, World Mobile App Test Automation Run](http://img.youtube.com/vi/ztDw4O-rK_Y/0.jpg)](http://www.youtube.com/watch?v=ztDw4O-rK_Y)

If you are lazy to write code, [get the ready code here][28] and substitute the directories of the default github project with the archive contents.

  [1]: http://www.sikuli.org/ "Sikuli"
  [2]: http://www.jython.org "Jython"
  [3]: http://ant.apache.org/ "Apache Ant"
  [4]: http://pydev.org/ "PyDev"
  [5]: http://jenkins-ci.org/ "Jenkins"
  [6]: http://www.genymotion.com "Genymotion"
  [7]: http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
  [8]: https://www.virtualbox.org/wiki/Downloads
  [9]: http://www.genymotion.com "Genymotion"
  [10]: http://developer.android.com/sdk/index.html
  [11]: https://code.google.com/p/tesseract-ocr/ "Tesseract OCR"
  [12]: http://ant.apache.org/ "Apache Ant"
  [13]: https://github.com/phonegap/ios-sim
  [14]: https://www.npmjs.org/
  [15]: http://brew.sh/
  [16]: https://drive.google.com/file/d/0B0RtsuDjIW5BQ0ZVYUNVQlZqMms/edit?usp=sharing
  [17]: https://drive.google.com/file/d/0B0RtsuDjIW5BdFJma3lVSTdmT0k/edit?usp=sharing
  [18]: http://doc.sikuli.org/match.html
  [19]: https://docs.python.org/2/library/configparser.html
  [20]: http://i.imgur.com/6zpDrDr.png "Create a git project dialog"
  [21]: http://i.imgur.com/Ro3VwAf.png
  [22]: http://i.imgur.com/vSuFKLH.png
  [23]: http://i.imgur.com/fI0x6P6.png
  [24]: http://i.imgur.com/GYLWqFm.png
  [25]: #pages-organization
  [26]: http://i.imgur.com/QCTOE6b.png
  [27]: #field-definition-and-localization
  [28]: https://drive.google.com/file/d/0B0RtsuDjIW5BLWZLbGxWTGh6M1k/edit?usp=sharing