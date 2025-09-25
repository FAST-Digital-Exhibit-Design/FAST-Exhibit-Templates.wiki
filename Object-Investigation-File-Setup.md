## Before You Begin

* Follow the [Installation](installation) instructions to download and install the FAST Object Investigation sample experience.

## Procedure

1. Navigate to the root folder where you installed the FAST Object Investigation sample experience.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Root.png)

1. Open the **config.xml** file
    
    ``` XML
    <?xml version="1.0"?>
    <ConfigSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <skin>Geology</skin>
    </ConfigSettings>
    ```

1. Change the value of `<skin>Geology</skin>` to match your new skin name.

    ``` XML
    <skin>YourNewSkin</skin>
    ```

1. From the root folder, navigate to the **Assets** folder.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Assets.png)

1. Copy the **Geology** skin folder and then rename it to your new skin.
    
    ![A screenshot of the Assets folder directory structure listing Geology and YourNewSkin](images/ObjectInvestigation-FileSetup-CopySkin.png)

1. From the Assets folder, navigate to your new skin folder.

    ![A screenshot of the new skin folder directory structure listing EN, ES, Shared, Geology-MarkerTracking-settings.xml, Geology-Object-settings.xml, and Geology-settings.xml](images/ObjectInvestigation-FileSetup-NewSkin-OldSettings.png)

1. Manually replace **Geology** with your new skin name in the file name of the 3 XML files.

    ![A screenshot of the new skin folder directory structure listing EN, ES, Shared, YourNewSkin-MarkerTracking-settings.xml, YourNewSkin-Object-settings.xml, and YourNewSkin-settings.xml](images/ObjectInvestigation-FileSetup-NewSkin-NewSettings.png)

1. Delete the **ES** folder with Spanish assets if you're only planning to make English assets.

    ![A screenshot of the new skin folder directory structure with the ES folder selected](images/ObjectInvestigation-FileSetup-NewSkin-DeleteSpanish.png)

    The new skin folder should look like this when you're done:
    ![A screenshot of the new skin folder directory structure listing EN, Shared, YourNewSkin-MarkerTracking-settings.xml, YourNewSkin-Object-settings.xml, and YourNewSkin-settings.xml](images/ObjectInvestigation-FileSetup-NewSkin-EnglishOnly.png)

1. Open the Activity settings XML file **`YourNewSkin`-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <activityId>ObjectInvestigationTable</activityId>
        <logSettings>
            <isLogging>true</isLogging>
            <numberOfLogs>10</numberOfLogs>
        </logSettings>
        <assetSettings>
            <languages>
                <string>EN</string>
                <string>ES</string>
            </languages>
            <prefixFileName>#Skin-#Language-</prefixFileName>
            <suffixFileName />
            <prefixErrorMessage />
            <replacementErrorMessage />
            <suffixErrorMessage />
        </assetSettings>
        <!-- Other activity settings removed for brevity -->
    </ActivitySettings>
    ```

1. Remove the `<string>ES</string>` entry for Spanish if you're only planning to make English assets.

    All other settings can be kept as is for now.

    ``` XML
    <languages>
        <string>EN</string>
    </languages>
    ```

1. Open the Tangible Object settings XML file **`YourNewSkin`-Object-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <ObjectSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <Object name="SharkTooth" />
        <Object name="Conglomerate" />
        <Object name="Scoria" />
        <Object name="Granite" />
        <Object name="Marble" />
        <Object name="Gneiss" />
        <MaximumNumberOfGuesses>6</MaximumNumberOfGuesses>
    </ObjectSettings>
    ```
1. Add, remove, or edit the `<Object>` items until they match the number and names of the objects in your new skin.

    - The `<Object>` settings define the Tangible Objects. The top-down order of each `<Object>` will determine the order they are used in the activity as a teaser.
        - The `name` must exactly match the same name used in asset files.
            -  We don't recommend using spaces and suggest using `-` or `_` instead.

    ``` XML
    <Object name="YourNewObject-1" />
    <Object name="YourNewObject-2" />
    <Object name="YourNewObject-3" />
    ```

1. Adjust the `<MaximumNumberOfGuesses>`, which defines the number of times a teaser can be guessed incorrectly before it is skipped and the activity moves on to the next teaser.

    - Consider using the number of objects in your activity because trying all the incorrect objects and still missing the correct object might indicate visitor confusion.

    ``` XML
    <MaximumNumberOfGuesses>3</MaximumNumberOfGuesses>
    ```

1. Open the Marker Tracking settings XML file **`YourNewSkin`-MarkerTracking-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <MarkerTrackingSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <UdpConnectionId>Computer Vision</UdpConnectionId>
        <MaximumNumberOfMarkers>24</MaximumNumberOfMarkers>
    </MarkerTrackingSettings>
    ```

1. No changes should be needed, but confirm your Marker Tracking settings match the ones shown above. If not, edit the file to match.

    - The `<UdpConnectionId>` setting defines the name of the UDP connection to use. Don't change this value unless you are editing the source code because the application is compiled with a UDP connection set to this name. The default value should be `<UdpConnectionId>Computer Vision</UdpConnectionId>`.
    - The `<MaximumNumberOfMarkers>` setting defines the maximum number of number of unique IDs in the marker set that can possibly be detected. This value should match the *Dictionary Size* parameter in the [FAST Computer Vision](https://github.com/FAST-Digital-Exhibit-Design/FAST-Computer-Vision/blob/main/fast-computer-vision/doc/UserManual.md) application.