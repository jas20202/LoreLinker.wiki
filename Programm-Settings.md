# Customizability

LoreLinker should be able to adapt to a users preferences. Even if the customizabilizy is limited to a few options, users will be able to change the following to their preferences:
- Language
- Colors
- Shortcuts

## Language
The default language of the programm will be English. An early implementation of a logic for language-modul should make it easier to make more language packages for the programm as time progresses.

Following languages will be incoorporated in early development:
- English
- German

Other languages (like French for example) might follow in late development. Further languages require help of other native speakers.

## Colors
Just like the language setting, the color setting should be considered in early development.
LoreLinker will include a setting for both dar and light mode. Both modes come with three different primary colors (purple, blue, green). Other Primary colors might be added in late development.

Additionally the dark mode might also get a Mixed Theme variant.

## Shortcut
Every efficient user needs their shortcuts. This setting will be considered in early development only to the extend of being able to finally incooporate it in late development.

# Implementation

To be able to allow for all this settings an individual settings window will be implemented. Additionally a settings object will suply all usersettings during runtime. The settings will be read from a file (maybe a JSON?) while start of the programm (maybe it will have to validate the file too, I am not sure?). 