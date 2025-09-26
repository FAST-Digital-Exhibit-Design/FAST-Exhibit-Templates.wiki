# Start Screen
![](images/FAST-ObjectInvestigation-StartScreen.png)

Visitor is prompted to remove the object from the scanner to get a new challenge. This screen is skipped if there is no object in the scanner.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Start-Image-1.png | 1500 x 900 | Frame 1 of 2 for a background keep alive animation. |
| EN | Start-Image-2.png | 1500 x 900 | Frame 2 of 2 for a background keep alive animation. |
| EN | Start-Prompt.png | 1500 x 900 | Instructs the visitor to remove the object from the scanner. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| EN | Start-Prompt-Narration.mp3 | Instructs the visitor to remove the object from the scanner. |


# Teaser Screen
![](images/FAST-ObjectInvestigation-TeaserScreen.png)

Visitor is prompted to find and submit a specific object based on information about the object.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Teaser-Background.png | 1500 x 900 | Provides a backdrop for the screen. Must be consistent across each object. |
| EN | Teaser-Question-1.png | 1500 x 900 | Starts off the question. Must be consistent across each object. |
| EN | Teaser-Question-2-`ObjectName`.png | 1500 x 900 | Completes the question so that it is specific to the current object. Should be different for each unique object.  |
| EN | Teaser-Image-`ObjectName`.png | 1500 x 900 | Gives a visual indication of something related to the question. |
| EN | Teaser-Prompt.png | 1500 x 900 | Instructs the visitor the place the object. Must be consistent across each object. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| EN | Teaser-Question-1-`ObjectName`-Narration.mp3 | Starts off the question. Must be consistent across each object.  |
| EN | Teaser-Question-2-`ObjectName`-Narration.mp3 | Completes the question so that it is specific to the current object. Should be different for each unique object. |
| EN | Teaser-Prompt-Narration.mp3 | Instructs the visitor the place the object. Must be consistent across each object. |


# Hint Screen
![](images/FAST-ObjectInvestigation-HintScreen.png)

Visitor is informed that their object selection is incorrect, key details about the object are reviewed, and then prompted to try again.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Hint-Background.png | 1500 x 900 | Provides a backdrop for the screen. |
| EN | Hint-Incorrect-.png | 1500 x 900 | Feedback about how the object the visitor selected is incorrect. |
| EN | Hint-Reminder-`ObjectName`.png | 1500 x 900 | Rephrase the teaser question as a reminder about the object the visitor is looking for. |
| EN | Hint-Image-`ObjectName`.png | 1500 x 900 | Gives a visual indication of something related to the object. |
| EN | Hint-Observe.png | 1500 x 900 | Instructs the visitor to look for features of the object. |
| EN | Hint-Feature-1-`ObjectName`.png | 1500 x 900 | A feature of the object that the visitor should notice. Max 3 features. |
| EN | Hint-Feature-2-`ObjectName`.png | 1500 x 900 | A feature of the object that the visitor should notice. Max 3 features. |
| EN | Hint-Feature-3-`ObjectName`.png | 1500 x 900 | A feature of the object that the visitor should notice. Max 3 features. |
| EN | Hint-Prompt.png | 1500 x 900 | Instructs the visitor to try another object. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| Shared | Hint-Incorrect-SoundEffect.mp3 | An earcon that sounds like an incorrect or error effect. |
| EN | Hint-Incorrect-1-Narration.mp3 | Feedback about how the object the visitor selected is incorrect. |
| EN | Hint-Incorrect-2-`ObjectName`-Narration.mp3 | Rephrase the teaser question as a reminder about the object the visitor is looking for. |
| EN | Hint-Incorrect-3-Narration.mp3 | Instructs the visitor to look for features of the object. |
| EN | Feature-1-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Summary screen. |
| EN | Feature-2-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Summary screen. |
| EN | Feature-3-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Summary screen. |
| EN | Hint-Incorrect-4-Narration.mp3 | Instructs the visitor to try another object. |


# Skip Screen
![](images/FAST-ObjectInvestigation-SkipScreen.png)

Visitor is informed that their object selection is incorrect and prompted to try a new challenge.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Skip-Background.png | 1500 x 900 | Provides a backdrop for the screen. |
| EN | Skip-Incorrect.png | 1500 x 900 | Feedback about how the object the visitor selected is incorrect. |
| EN | Skip-Prompt.png | 1500 x 900 | Instructs the visitor to try another object. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| Shared | Skip-Incorrect-SoundEffect.mp3 | An earcon that sounds like an incorrect or error effect. |
| EN | Skip-Incorrect-1-Narration.mp3 | Feedback about how the object the visitor selected is incorrect. |
| EN | Skip-Incorrect-2-Narration.mp3 | Instructs the visitor to try another object. |


# Reward Screen
![](images/FAST-ObjectInvestigation-RewardScreen.png)

Visitor is rewarded for finding the correct object and provided information that tells a story about the object.

### Videos
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Reward-Video-`ObjectName`.mp4 | 1500 x 900 | An immersive video that shows the object in a rewarding and narrative way. On screen text and audio narration should match and be included in the video. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| Shared | Reward-Correct-SoundEffect.mp3 | An earcon that sounds like a correct or success effect. |


# Summary Screen
![](images/FAST-ObjectInvestigation-SummaryScreen.png)

Visitor is prompted to observe specific features and information about the object.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Summary-Observe.png | 1500 x 900 | Instructs the visitor to look for features of the object. |
| EN | Summary-Image-`ObjectName`.png | 1500 x 900 | An image of the object. |
| EN | Summary-Feature-1-`ObjectName`.png | 1500 x 900 | A callout or closeup image showing a feature of the object. Max 3 features. |
| EN | Summary-Feature-2-`ObjectName`.png | 1500 x 900 | A callout or closeup image showing a feature of the object. Max 3 features. |
| EN | Summary-Feature-3-`ObjectName`.png | 1500 x 900 | A callout or closeup image showing a feature of the object. Max 3 features. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| EN | Summary-Observe-Narration.mp3 | Instructs the visitor to look for features of the object. |
| EN | Feature-1-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Hint screen. |
| EN | Feature-2-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Hint screen. |
| EN | Feature-3-`ObjectName`-Narration.mp3 | A feature of the object that the visitor should notice. Max 3 features. Shared with Hint screen. |


# Any Screen
![](images/FAST-ObjectInvestigation-AnyScreen.png)

These are visual and auditory cues about scanning or where to find the objects that can appear on any screen.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Scanner-Info.png | 1500 x 900 | Informs the visitor that the object is being scanned. |
| Shared | Scanner-Progress.png  | 125 x 125 | Informs the visitor of how long it will take to scan the object. |
| Shared | Scanner-Spotlight.png  | 125 x 125 | Visually highlights the scanner area. |
| Shared | Tray-Spotlight.png  | 1200 x 114 | Visually highlights the tray area where the objects are stored. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| Shared | Scanner-SoundEffect.mp3 | An earcon that sounds like a continuous scan. |
| EN | Scanner-YourObject-Narration.mp3 | Informs the visitor that an object is being scanned, only on the first guess to a teaser. |
| EN | Scanner-NewObject-Narration.mp3 | Informs the visitor that a new object is being scanned, after a previously incorrect scan. |


# Language Screen
![](images/FAST-ObjectInvestigation-LanguageScreen.png)

Visitor is informed of the current language.

### Images
| Language | Base File Name | Dimensions | Description |
| :--- | :--- | :--- | :--- |
| EN | Language-Info.png | 1500 x 900 | Informs the visitor of the current language setting. |

### Audio
| Language | Base File Name | Description |
| :--- | :--- | :--- |
| EN | Language-Info-Narration.mp3 | Informs the visitor of the current language setting. |