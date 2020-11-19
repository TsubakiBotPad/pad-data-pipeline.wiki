Images and sounds (not game data) are stored in two main locations: Within the APK/IPA file, and files that the app downloads when you run it. We'll call these appfile assets and downloaded assets

In both cases, once you get the files, you can extract them using [Cody Watts's PADTextureTool](https://github.com/codywatts/Puzzle-and-Dragons-Texture-Tool).

## Asset locations ##

A few examples of assets and where they're located.

**Downloaded assets:** (When there's a data download, this is what comes in.)
* Monster images.
* Monster thumbnails.
* Music.
* Voices.
* Collab/special content: gachadra images, dungeon backgrounds, dungeon tiles, title screen background.

**Appfile assets:**
* UI parts.
* Orbs and other in-battle assets.
* General gameplay icons: Att, type, awakenings, latents.
* Monster thumbnail frames (e.g. Water att frame).
* Non-limited content assets: gachadra images, dungeon backgrounds.
* PAD W assets (maybe).

## Extracting appfile assets ##

PADTextureTool can extract textures directly from an APK (Android app) file. (No support yet for IPA (iOS app) file.) **Being a Python application, you need to download and install Python to run it.** (If it doesn't run in Python 3, install Python 2 instead.)

You can download the APK from any trusted Android APK site. The PAD Community Server on Discord recommends these two sources for the JP APK.

* http://files.wmos.info/_/apk/jp.gungho.pad
* http://pad.skyozora.com/news/Android-%E6%9B%B4%E6%96%B0%E6%AA%94

Once you download and set up PADTextureTool, and download the APK, put them into the same folder and run this command from that folder (replacing `pad.apk` with the name of your APK file).

    python PADTextureTool.py pad.apk --outdir imgs

Or on Windows:

    py PADTextureTool.py pad.apk --outdir imgs

Once you successfully run this command (it can take a while), you can browse the `imgs/` folder. Here are a few notable files:
* `EGGS.PNG`: Includes type, awakening, latent, and badge icons.
* `CARDFRAME2.PNG`: Attribute frames for monster thumbnail frames.
* `CARDFRAMECB.PNG`: Colorblind version of CARDFRAME2.
* `CARDFRAMEW.PNG`: Card frames for PAD W? Also seems to be used for monsters without main attribute.

## Extracting downloaded assets ##

These are `.bc` files inside the app's private folder.

### Getting downloaded assets ###

There are three main ways to get downloaded assets.
* Android: Using root, find the files in the `/data/data/jp.gungho.pad/files/mon2/` directory. (Replace `.pad` with `.padEN`, `.padHT`, or `.padKR` as appropriate.)
* iOS: Using jailbreak, [where are these again?].
* Grab the files when your app downloads them, using a MITM attack. (Exercise left to the reader.)
* Download the files directly from the PAD server. (This is not actually that hard or insidious, and someone can write a Python script for it. In fact, it may already be in the pipeline code.)

### Extracting images from them ###

Once you get the files onto your computer, just read Cody Watts's documentation for how to use PADTextureTool.