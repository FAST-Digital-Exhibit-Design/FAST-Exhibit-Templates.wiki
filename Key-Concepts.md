## Activity

An activity is shorthand for the digital exhibit experience.

* The activity software is the executable that results from building the Unity project.
* The activity directory is the root folder that contains all the files and folders needed to run the executable.
* Etc.

## Assets

Assets are the media files that are loaded from the file system at runtime. These could be images, videos, or audio. 

## Content Skin

A content skin is a named collection of assets about a specific content topic. Each content skin is like a themed version of the activity.

## Template

A template implements an activity in a way that is content agnostic and is skinnable. It loads a content skin at runtime.

## Languages

Each content skin can be translated into multiple languages and those languages are loaded at runtime.

## Settings

Settings are defined in XML files and can be used to specify what content skin to use, what languages to load, what IO connections should be made, etc. Most settings are defined per content skin, since each skin is a variation of the underlying activity.