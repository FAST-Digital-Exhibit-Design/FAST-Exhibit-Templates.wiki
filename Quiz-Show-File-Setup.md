## Before You Begin

* Follow the [Installation](installation) instructions to download and install the FAST Quiz Show sample experience.

## Procedure

1. Navigate to the root folder where you installed the FAST Quiz Show sample experience.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Root.png)

1. Open the **config.xml** file
    
    ``` XML
    <?xml version="1.0"?>
    <ConfigSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <skin>Mars</skin>
    </ConfigSettings>
    ```

1. Change the value of `<skin>Mars</skin>` to match your new skin name.

    ``` XML
    <skin>YourNewSkin</skin>
    ```

1. From the root folder, navigate to the **Assets** folder.

    ![A screenshot of the root folder directory structure listing Application, Assets, Licenses, Logs, config.xml, and Readme.md](images/FileSetup-Assets.png)

1. Copy the **Mars** skin folder and then rename it to your new skin.
    
    ![A screenshot of the Assets folder directory structure listing Geology and YourNewSkin](images/QuizShow-FileSetup-CopySkin.png)

1. From the Assets folder, navigate to your new skin folder.

    ![A screenshot of the new skin folder directory structure listing EN, Shared, Mars-quiz-settings.xml, and Mars-settings.xml](images/QuizShow-FileSetup-NewSkin-OldSettings.png)

1. Manually replace **Mars** with your new skin name in the file name of the 3 XML files.

    ![A screenshot of the new skin folder directory structure listing EN, Shared, YourNewSkin-quiz-settings.xml, and YourNewSkin-settings.xml](images/QuizShow-FileSetup-NewSkin-NewSettings.png)

1. No changes are needed for the Activity settings XML file **`YourNewSkin`-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <activityId>QuizShowTable</activityId>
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
    </ActivitySettings>
    ```

1. Open the Quiz settings XML file **`YourNewSkin`-quiz-settings.xml**

    ``` XML
    <?xml version="1.0"?>
    <QuizSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <Question name="MarsRover" type="text">
            <Options>
                <Option name="One" slot="1" />
                <Option name="Six" slot="2" />
                <Option name="Four" slot="3" />
                <Option name="Zero" slot="4" />
            </Options>
            <Answers>
                <Answer slot="4" />
            </Answers>
        </Question>
        <Question name="ThinAtmosphere" type="video">
            <Options>
                <Option name="True" slot="1" />
                <Option name="False" slot="4" />
            </Options>
            <Answers>
                <Answer slot="1" />
            </Answers>
        </Question>
        <!-- Other node settings removed for brevity -->
    </QuizSettings>
    ```

1. Add, remove, or edit the `<Question>` items until they match the number of questions in your new skin.

    - The `<Question>` settings define the quiz questions. The top-down order of each `<Question>` will determine the order they are used in the activity.
        - The `name` must exactly match the same name used in asset files.
            -  We don't recommend using spaces and suggest using `-` or `_` instead.
        - The `type` can be `text`, `image`, or `video`.
            - The `text` type will just show the question as text, the answer options will be text.
            - The `image` type will show an intro image before the question as text, the answer options will be images with text.
            - The `video` type will show an intro image before playing the video, the answer options will be text. 
            the video and the question as text.
    - The `<Option>` settings define the question answer options to choose from.
        - The `name` must match the same name used in asset files.
        - The `slot` determines which button will map to the option, where the numbers can be `1` through `4` corresponding to left-to-right position.
            - You must have 4 options for multiple choice questions.
            - For 2-option or True/False questions you must use slot `1` and `4`
    - The `<Answer>` settings define which slots have the correct answer to the question. Use more than one `<Answer>` if there are multiple answers.
        - The `slot` specifies a slot with a correct answer.

    ``` XML
    <Question name="YourNewQuestion-1" type="image">
        <Options>
            <Option name="YourNewOption-1" slot="1" />
            <Option name="YourNewOption-2" slot="2" />
            <Option name="YourNewOption-3" slot="3" />
            <Option name="YourNewOption-4" slot="4" />
        </Options>
        <Answers>
            <Answer slot="2" />
        </Answers>
    </Question>
    <Question name="YourNewQuestion-2" type="video">
        <Options>
            <Option name="YourNewOption-1" slot="1" />
            <Option name="YourNewOption-2" slot="2" />
            <Option name="YourNewOption-3" slot="3" />
            <Option name="YourNewOption-4" slot="4" />
        </Options>
        <Answers>
            <Answer slot="3" />
        </Answers>
    </Question>
    <Question name="YourNewQuestion-3" type="text">
        <Options>
            <Option name="YourNewOption-1" slot="1" />
            <Option name="YourNewOption-2" slot="4" />
        </Options>
        <Answers>
            <Answer slot="1" />
        </Answers>
    </Question>
    ```