<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Android_Setup">Android Setup

  This setup is necessary for all the Firebase modules using Android and needs to be done once per project, and basically involves importing the ****** **<strong>google-services.json** </strong> ****** file into your project.

> **:warning: IMPORTANT**
>
> Please refer to [this Helpdesk article](https://help.yoyogames.com/hc/en-us/articles/115001368727) for instructions on setting up an Android project.

1. Click the **Settings** icon (next to Project Overview) and select **Project settings:** <em><strong><br>
          ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupProjectSettings.PNG)
</strong></em>
2. Now go to the **Your apps** ****** section and click on the **Android** button:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupYourAppsSelect.PNG)

3. On this screen you need enter your **Package name** (required), **App nickname** (optional) and Debug signing certificate SHA-1 (required if you are using Firebase Authentication).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupAndroidStep1.PNG)
You can get your package name from the [Android Game Options](https://manual.yoyogames.com/#t=Settings%2FGame_Options%2FAndroid.htm), and your **Debug signing certificate SHA-1** from the [Android Preferences](https://manual.yoyogames.com/#t=Setting_Up_And_Version_Information%2FPlatform_Preferences%2FAndroid.htm) (under Keystore):<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/keyHash.png)

4. Click on ****** **Download google-services.json** ****** (make sure to save this file as we will need it in subsequent steps).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupAndroidStep2.PNG)
 ** 

5. Ignore this screen, as this is already done in the extension.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupAndroidStep3.PNG)

6. Click on the **Continue to console** button.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupAndroidStep4.PNG)

7. Now go into GameMaker, double click the extension **FirebaseSetup** asset.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/firebaseSetupAsset.png)

8. In the extension panel just fill in the paths for the correct files (Android and/or iOS).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/firebaseSetupExtensionOptions.png)

9. You have now finished the main setup for all Firebase Android modules!<br>


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="iOS Setup">iOS Setup

  This setup is necessary for all the Firebase modules using iOS and needs to be done once per project, and basically involves importing the ****** **GoogleServices-Info.plist** ****** file into your project.

> **:warning: IMPORTANT**
>
> Please refer to [this Helpdesk article](https://help.yoyogames.com/hc/en-us/articles/115001368747) for instructions on setting up an iOS project.

1. Click the **Settings** icon (next to Project Overview) and select **Project settings:** <strong><br>
        ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupProjectSettings.PNG)
</strong>
2. Now go to the **Your apps** ****** section and click on the **iOS** button:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupYourAppsSelect.PNG)

3. Fill the form with your **iOS Bundle ID** , **App nickname** and **AppStore ID** (last two are optional).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupiOSStep1.PNG)

4. Click on ****** **Download GoogleService-info.plist** ****** (make sure to save this file as we will need it in subsequent steps).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupiOSStep2.PNG)

5. Ignore this screen, as this is already done in the extension.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupiOSStep3.PNG)

6. Ignore this screen as well, as this is also done in the extension.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupiOSStep4.PNG)

7. Click on the **Continue to console** button:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupiOSStep5.PNG)

8. Now go into GameMaker, double click the extension **FirebaseSetup** asset.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/firebaseSetupAsset.png)

9. In the extension panel just fill in the paths for the correct files (Android and/or iOS).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/firebaseSetupExtensionOptions.png)

10. Make sure to set up [CocoaPods](https://help.yoyogames.com/hc/en-us/articles/360008958858-iOS-and-tvOS-Using-CocoaPods) for your project *unless* you are only using the REST API in an extension (if one is provided -- not all extensions provide a REST API) or the Firebase Cloud Functions extension (which only uses a REST API).
11. You have now finished the main setup for all Firebase iOS modules! **** 


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Web_Setup">Web Setup

  This setup is necessary for all the Firebase modules using Web export and needs to be done once per project, and basically involves adding Firebase libraries and your Firebase values to the **index.html**  **** ****** file in your project.

1. Click the **Settings** icon (next to Project Overview) and then **Project settings:** <br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupProjectSettings.PNG)

2. Now go to the **Your apps** ****** section and click on the **Web** (``) button:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupYourAppsSelect.PNG)

3. Enter your App nickname (required):![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebStep1.PNG)

4. On this screen, just copy the **firebaseConfig** struct:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebStep2.PNG)

5. Now go back into GameMaker Studio 2 and **build** your project.
6. Choose the **Package As Zip** option:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebCreatePackage.PNG)

7. Locate the created package and **extract it** into a folder.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebExtractZip.PNG)

8. Open the extracted folder and look for an **index.html** file.<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebOpenIndexFile.PNG)

9. Open the **index.html** file in Notepad++ or Visual Studio Code (or any other text editor you prefer).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebIndexFileBefore.PNG)

10. Now we need to add the following code between the `` and `<body>`</body> tags (line 72 in the **html.index** image above):

```gml
<script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-analytics.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-database.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-firestore.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.9.1/firebase-remote-config.js"></script>

    <script>
      const firebaseConfig = {
        apiKey: "",
        authDomain: "",
        databaseURL: "",
        projectId: "",
        storageBucket: "",
        messagingSenderId: "",
        appId: "",
        measurementId: ""
      };
      firebase.initializeApp(firebaseConfig);

    </script>

```

11. Replace the **const**  **firebaseConfig** part with the one copied in step 4:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebIndexFileAfter.png)

12. Go back into GameMaker and open your **Included Files** folder.<em><strong><br>
          ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebIncludedFiles.PNG)
</strong></em> ** 
13. Press the **Open in Explorer** button:<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebOpenIncludedFilesExplorer.PNG)

14. Place your **index.html** file inside the folder that opens (/datafiles).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebIndexFileExplorer.PNG)

15. Back in GameMaker, click on the **Game Options button.** <br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebIDEConfigurations.PNG)

16. Go into the **HTML5** platform settings<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebHTML5Settings.PNG)

17. In the **Advanced** section go to the &quot;Include file as index.html&quot; dropdown and select the **index.html** option (this is the file we have just added to the included files).<br>
      ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/setupWebCustomIndexFile.PNG)

18. Press **Apply** and the main setup for all Firebase Web modules is finished!


<br><br>

---