![AIRAVAT]![AIRAVAT](https://www.google.com/imgres?imgurl=https%3A%2F%2Fcdn.dribbble.com%2Fusers%2F1959710%2Fscreenshots%2F4491073%2Felephent1.jpg&imgrefurl=https%3A%2F%2Fdribbble.com%2Fshots%2F4491073-white-Elephant-mascot-logo&tbnid=rbHAf67hByzFAM&vet=12ahUKEwjN1M7Jv-j4AhX6hNgFHYvsA1AQMygkegUIARCtAg..i&docid=gY9MhlcNkhsJHM&w=800&h=600&q=white%20elephant%20logo&client=ms-android-xiaomi-rev1&ved=2ahUKEwjN1M7Jv-j4AhX6hNgFHYvsA1AQMygkegUIARCtAg)Welcome to the Cyberteron wiki!

AIRAVAT![AIRAVAT](https://www.google.com/imgres?imgurl=https%3A%2F%2Fcdn5.vectorstock.com%2Fi%2F1000x1000%2F93%2F04%2Felephant-king-mascot-logo-black-and-white-version-vector-35579304.jpg&imgrefurl=https%3A%2F%2Fwww.vectorstock.com%2Froyalty-free-vector%2Felephant-king-mascot-logo-black-and-white-version-vector-35579304&tbnid=c2avvgy5I9_yvM&vet=12ahUKEwjN1M7Jv-j4AhX6hNgFHYvsA1AQMygXegUIARCJAg..i&docid=_4bW8cM4TPuntM&w=1000&h=1080&q=white%20elephant%20logo&client=ms-android-xiaomi-rev1&ved=2ahUKEwjN1M7Jv-j4AhX6hNgFHYvsA1AQMygXegUIARCJAg)

A multifunctional Android RAT with GUI based Web Panel without port forwarding.
Features
Read all the files of Internal Storage
Download Any Media to your Device from Victims Device
Get all the system information of Victim Device
Retrieve the List of Installed Applications
Retrive SMS
Retrive Call Logs
Retrive Contacts
Send SMS
Gets all the Notifications
Keylogger
Admin Permission
Show Phishing Pages to steal credentials through notification.
Steal credentials through pre built phishing pages
Open any suspicious website through notification to steal credentials.
Record Audio
Play music in Victim's device
Vibrate Device
Text To Speech
Change Wallpaper
Run shell Commands
Pre Binded with [Instagram Webview Phishing](https://github.com/Cyberteron/PI)
Runs In Background
Auto Starts on restarting the device
Auto Starts when any notification arrives
No port forwarding needed
Requirements
Firebase Account
[ApkEasy Tool](https://apk-easy-tool.en.lo4d.com/windows) ( For PC ) or [ApkTool M](https://maximoff.su/apktool/?lang=en) ( for Android)
How to Build
Firebase Setup
Create an Firebase Account and afterwords create a new project with any name.
Enable Firebase Database and Firebase Storage.
In Firebase Database Click on the rules and set .read and .write to true
    {
     "rules": {
             ".read": "true",
             ".write": "true"
              }
    }
In Firebase Storage allow reads and writes for all paths.
  rules_version = '2';
  service firebase.storage {
  match /b/{bucket}/o {
      match /{allPaths=**} {
         allow read, write 
        }
    }
 }
Now Go to project overview and create an Android App and download the google-services.json file.
Also create a web app and copy the config of webapp.
Panel Setup
You can use Github Pages or any Hosting Website for hosting the panel.
Open [index.html](https://github.com/Th30neAnd0nly/AIRAVAT/blob/main/WEB%20PANEL/index.html) File and from [line number 16](https://github.com/Th30neAnd0nly/AIRAVAT/blob/302dca641bb04c6bed72d1b2cebdfc79ccfbb046/WEB%20PANEL/index.html#L16) replace the config with your web app config which you have created on Step 6.
Save the file , Your Panel Setup is completed.
Android RAT
Download [Instagram.apk](https://github.com/Th30neAnd0nly/AIRAVAT/blob/main/ANDROID%20APP/Instagram.apk)
Decompile it using any Decompiler recommend above.
Now open res/values/strings.xml file.
Replace values of firebase_database_url , google_api_key , google_app_id , google_storage_bucket , project_id with your Firebase Account using google-services.json file which you have downloaded on step 5
Example
<string name="firebase_database_url">https://your_database_url.firebase.com</string>
<string name="google_api_key">your_api_key</string>
<string name="google_app_id">your_app_id</string>
<string name="google_storage_bucket">your_storage_bucket_url</string>
<string name="project_id">project_id</string>
Now compile the code with appt2.
Install the app in victim's device and give all the permissions after that the connection will show up in web panel.
❤️Supporters❤️
Stargazers repo roster for @cyberteron/AIRAVAT

Forkers repo roster for @cyberteron/AIRAVAT

AIRAVAT PRO 
Read , Delete files from victim's device
Encrypt any file in victim's device
Lock Victims Device with 4 digit Pin Code
Capture Photo from Camera
Get Sim Card Information
Ransomware (encrypt all the files and show the notification demanding for ransom)
Auto Start Permission for all chinese vendors.
Hidden App without Foreground service notification (full stealth mode)

Contact Info
[Email](airavat@cyberteron.com)
DISCLAIMER
TO BE USED FOR EDUCATIONAL PURPOSES ONLY

The use of the AIRAVAT is COMPLETE RESPONSIBILITY of the END-USER. Developers assume NO liability and are NOT responsible for any misuse or damage caused by this program. Please read [LICENSE](https://github.com/cyberteron/AIRAVAT/blob/main/LICENSE).