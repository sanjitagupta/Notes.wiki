To Build App on ipad desktop -> Choose Product -> Scheme -> Edit Scheme. Change the Build Configuration under the Info tab. Choose Run-> Build Configuration - release
-----------------------------------------------------------------------------------------------------
App Icons -> Create right size icons(very important) -> click file->New->File-> select Asset Catalog -> Create new and add images. Then in project build setting select new asset that is created.
-----------------------------------------------------------------------------------------------------
cordova
Sanjitas-MBP:cordova guptasan$ cordova create ipad_lldev com.ibm.ipad_lldev ipad_lldev
Creating a new cordova project.
Sanjitas-MBP:cordova guptasan$ cordova create audiotelerik com.yourname.audiotelerik audiotelerik
Creating a new cordova project.
Sanjitas-MBP:cordova guptasan$ cd audiotelerik
Sanjitas-MBP:audiotelerik guptasan$ cordova platform add ios
Sanjitas-MBP:audiotelerik guptasan$ cordova build
** BUILD SUCCEEDED **

** BUILD SUCCEEDED **
Sanjitas-MBP:audiotelerik guptasan$ 

cordova create slldev1 com.sanjita.slldev1 slldev1 cd slldev1

cordova plugin add cordova-plugin-device
cordova plugin add cordova-plugin-camera

Overall Version – find yours by typing:

$ cordova -v

cordova plugin add cordova-plugin-file-transfer cordova-plugin-console cordova-plugin-contacts
cordova plugin add cordova-plugin-device cordova-plugin-dialogs cordova-plugin-file0 cordova-plugin-inappbrowser
cordova plugin add cordova-plugin-media cordova-plugin-media-capture cordova-plugin-splashscreen cordova-plugin-vibration
cordova plugin add cordova-plugin-whitelist cordova-plugin-camera

cordova platform update iOS
cordova build
$cordova run --debug --emulator ios

platform add browser --usegit
 cordova run browser

1st create a project -> add iOS platform —> add all plugins needed —> copy the plugins folder and cordova.js file under iOS platform to the
website folder —> add these files in index.php file when user is using iOS. 

sanjita>newfolder->slldev1->platform->ios->   this has the project which takes to the website and show audio/video .
 Website is lledv.watson.ibm.com/sanjita1/navigator/index.html

sampleaudio1 has the latest plugins and app for inclusion

------------------------------------------------------------------
platforms->ios-> this will have Xcode

cordova->test1 is the app for capture audio - final app

test project for cordova are in
Documents->cordova->

Other projects are in 
Documents->sanjita->new folder
----------------------------------------------------------------------------------------------------
phonegap
phone gap is installed at users->guptasan folder
i created a phone gap app names sanapp for testing purpose
sanjitas-mbp:~ guptasan$ phonegap create sanapp
Creating a new cordova project.

Downloading hello-world-template library for www...

Download complete

sanjitas-mbp:~ guptasan$ 

-------------------------------------------------------------------------------------------------------
—> created cordova app then its iOS and then copied file from ios->www to project that was created from phone gap project
-------------------------------------------------------------------------------------------------------
cordova->really has the login and it calls tales demo auth.php for login purpose
------------------------------------------------------------------------------------------------------
cordova-testaudio will record and upload file in lldev/useraudio folder
-------------------------------------------------------------------------------------------------------
guptasan/documents/sanjita/newfolder/netbeanscordova - this is iOS project with uploading file on led
platforms->ios-> netbeanscordova.xcodeproj
-------------------------------------------------------------------------------------------------------
copied content from slldev->platforms->ios->plugins, cordova files   — this has plugins which is then copied to 
sanjita1->navigator folder
 then after testing they were copied to lldev_app->plugins, cordova, cordova_plugin, cordova-js-src
-------------------------------------------------------------------------------------------------------
file:///Users/guptasan/Documents/sanjita/NewFolder/slldev3/platforms/browser/www/index.html
websit with working browser audio video
