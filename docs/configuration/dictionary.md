# Dictionary
![Main page](../assets/config_dictionary.png)
An essential part of the game is to proof the validity of placed words. Additionally, the computer can generate a move only with access to a proper dictionary.

This tab lists all dictionaries available either locally or for download. Locally available dictionaries have a version number at the _Installed_ column. The files are shared on [https://github.com/Scrabble3D/Dictionaries](https://github.com/Scrabble3D/Dictionaries) and downloaded into the user space:

* Windows: <User>\AppData\Local\Scrabble3D\4 (the AppData folder is hidden)
* Linux: ~/.config/Scrabble3D/4
* macOS: ~/Library/Preferences/Scrabble3D/4

You can delete local files per right-click/long-press context menu.

Click an entry and use the action button to load the data, or to download the file first. The button is grey if the selecteded dictionary is loaded, green if you can load it directly, and light blue if you need to download first. The progress will be shown per progressively filled button background.

If the dictionary provides a default [letter list](letters.md), and if the configuration is different, a confirmation dialog allows to update the settings.

Dictionaries have been provided by the community for a couple of languages. The English dictionary, for example, contains the Collins Scrabble words list 'CSW2024' as well as the NASPA word list 'NWL2023'. You can switch these categories on/off for tournaments according the US/UK/AU/etc. standards.

Dictionaries may contain special characters like English phonetics or math. The latter consists of formulas like 1+1=2 and your tiles are 1,2,3,+ etc.

Changes to the dictionary become immediately effective also for running games.
