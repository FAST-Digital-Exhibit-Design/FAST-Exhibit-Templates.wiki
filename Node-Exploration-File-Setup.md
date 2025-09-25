## Before You Begin

* Follow the [Installation](installation) instructions to download and install the FAST Node Exploration sample experience.

## Procedure

1. Navigate to the root folder where you installed the FAST Node Exploration sample experience.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Root.png)

1. Open the **config.xml** file
    
    ``` XML
    <?xml version="1.0"?>
    <ConfigSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <skin>ClimateImpacts</skin>
    </ConfigSettings>
    ```

1. Change the value of `<skin>ClimateImpacts</skin>` to match your new skin name.

    ``` XML
    <skin>YourNewSkin</skin>
    ```

1. From the root folder, navigate to the **Assets** folder.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Assets.png)

1. Copy the **ClimateImpacts** skin folder and then rename it to your new skin.
    
    ![A screenshot of the Assets folder directory structure listing Geology and YourNewSkin](images/NodeExploration-FileSetup-CopySkin.png)

1. From the Assets folder, navigate to your new skin folder.

    ![A screenshot of the new skin folder directory structure listing EN, Shared, ClimateImpacts-Node-settings.xml, and ClimateImpacts-settings.xml](images/NodeExploration-FileSetup-NewSkin-OldSettings.png)

1. Manually replace **ClimateImpacts** with your new skin name in the file name of the 3 XML files.

    ![A screenshot of the new skin folder directory structure listing EN, Shared, YourNewSkin-Node-settings.xml, and YourNewSkin-settings.xml](images/NodeExploration-FileSetup-NewSkin-NewSettings.png)

1. No changes are needed for the Activity settings XML file **`YourNewSkin`-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <activityId>NodeExplorationTable</activityId>
        <logSettings>
            <isLogging>true</isLogging>
            <numberOfLogs>10</numberOfLogs>
        </logSettings>
        <assetSettings>
            <languages>
                <string>EN</string>
            </languages>
            <prefixFileName>#Skin-#Language-</prefixFileName>
            <suffixFileName />
            <prefixErrorMessage />
            <replacementErrorMessage />
            <suffixErrorMessage />
        </assetSettings>
        <!-- Other activity settings removed for brevity -->
        <dialEventsPerSecond>8</dialEventsPerSecond>
    </ActivitySettings>
    ```

1. Open the Node settings XML file **`YourNewSkin`-Node-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <NodeSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <PixelNode name="FenwayPark" x="453" y="682" />
        <GeoNode name="RapaNuiMoai" latitude="-27.12601" longitude="-109.277031" />
        <GeoNode name="SanFelipeDeBarajasCastle" latitude="10.4225" longitude="-75.53927" />
        <!-- Other node settings removed for brevity -->
    </NodeSettings>
    ```

1. Add, remove, or edit the `<PixelNode name="" x="" y =" />` or `<GeoNode name="" latitude="" longitude="" />` items until they match the number, names, and positions of the nodes in your new skin.

    - The `<PixelNode>` settings define a node position using `x`, `y` Cartesian coordinates in pixel screen space. The `<GeoNode>` settings define a node position using `latitude`, `longitude` geographic coordinates. You can mix and match the usage of these nodes, if you want. The top-down order of each `<PixelNode>` or `<GeoNode>` will determine the their selection order in the activity.
        - The `name` must exactly match the same name used in asset files.
            -  We don't recommend using spaces and suggest using `-` or `_` instead.

    ``` XML
    <PixelNode name="YourNewNode-1" x="200" y="400" />
    <PixelNode name="YourNewNode-2" x="960" y="600" />
    <PixelNode name="YourNewNode-3" x="1720" y="800" />
    ```