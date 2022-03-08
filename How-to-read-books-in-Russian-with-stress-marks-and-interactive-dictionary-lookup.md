### You want to read any Russian ebook like this, with stress marks and a dictionary that instantly translates any word?
<img src="https://user-images.githubusercontent.com/29223849/157286864-8683d76f-40b6-470e-91b5-0ecd00573e88.jpg"  height="500" />

Here are the necessary steps (if you are stuck at any step, you can open an [issue](https://github.com/Vuizur/add-stress-to-epub/issues/new) and ask for help). None of the tools cost money of course:
1. (Optional) First, follow the steps described [here](https://github.com/Vuizur/add-stress-to-epub) to add stress marks to the book.

2. Download the [Russian-English dictionary in Stardict format](https://github.com/Vuizur/ebook_dictionary_creator/releases/download/v1.0.0/Russian-English-Stardict.zip) und unpack the file to receive the russian_stardict folder

3. Then you need a program that can display ebooks and supports dictionaries.

**For Android Tablets**, I can recommend [KOReader](https://f-droid.org/en/packages/org.koreader.launcher.fdroid/). Install the app, then connect your tablet to the PC using a cable. Then unlock the screen of your tablet (and, depending on your tablet, also enable the file transfer option which might be in a notification). Then copy the russian_stardict folder into the /koreader/data/dict folder (and of course the ebooks you want to read into some other folder).

Then start the KOReader app and select any ebook. Now any long press on a word will give you the translation!

**For Windows**, one option is to use the [Goldendict](http://goldendict.org/) program. Be sure to install and open it. Then in the menu bar select Edit -> Dictionaries... and click on Add..., selecting the russian_stardict folder you gained in step two. Now, click on the magic wand symbol to enable translation popups (and maybe on the zoom symbol to increase the text size). Now you translate any text (even on web pages) by selecting it and pressing Ctrl + C + C !

You can now use this with ebooks by opening them in Calibre (simply double-clicking on the Epub file), marking words there, and pressing Ctrl + C + C

**For Linux** KOReader should also work. I am sure you will figure it out. 
