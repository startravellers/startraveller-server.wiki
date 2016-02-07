# Startraveller Character Manager Specs

## Some to-do items

* Draw out application screen/flow map
* Specify (i.e. in an explicit list) all the data we will need to track, as well as the responsibilities of the server vs. the client-side applications (web + Android/mobile)

## Application screens/views

* Main: go to character list view, user settings, or login screen
* Character list view: add new/select/delete characters
* Character edit view: access all "edit" sections (listed below) and also see character's current stats/choices (*needs a bit of work... should be more specified)

## Managing different characters

User can...

* Add a new character object
* Select current character from list of characters
* Store/save characters (Android -> store local copy PLUS there will be sync with server; sync will come later)
* Load characters (Android -> load from local data/save files; sync with server will be implemented separately)
* Delete characters (with a sufficient warning)

## Editing a character

User can navigate between different sections:

* Attributes (basic/demographic & "innate" such as STR, CHA, etc)
* Skills
* Race
* Classes
* Feats

For each of the above sections, user can...

* Edit appropriate fields (text box, check boxes, drop down lists...) and have those edits reflected immediately in the character pane