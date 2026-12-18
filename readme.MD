# LightWork

## Introduction
LightWork is an open source browser Userscript that returns the old embedded Youtube player UI. It does this by loading the old player interface from before March 2026. It also allows you to do much more than just that.

### Main Features
- Old player UI  
- Play restricted videos (embedding disabled, trademarks like FIFA) straight in the player  
- Play videos in the top frame (e.g. navigate straight to https://www.youtube-nocookie.com and watch the video without errors, allowing you to easily bypass ads)  
- Compatible with almost anything (Imagus, Goodtube, etc.)
- Built in poToken extractor you can use for your own development

#### IMPORTANT NOTE
Always use the latest version. No support will be provided for older versions.

## Installation

### Chrome

  1. Go to the Chrome Web Store and install a UserScript extension:
   [TamperMonkey for Chrome](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
  2. Click **Add to Chrome** to install TamperMonkey
  3. Paste this url into your browser: `about:extensions`
  4. Toggle `Developer Mode` on
  5. Click the TamperMonkey extension and scroll down a bit. Toggle the `Allow UserScripts` option on and restart your browser
  6. Install the LightWork loader (automatic updates): [LightWork](https://raw.githubusercontent.com/YoutubeQuirks/LightWork/refs/heads/main/LightWorkLoader.user.js)
  7. Important: Configure your UserScript manager using the steps below.

### Firefox

  1. Go to the Firefox addons store and install a UserScript extension:
   [TamperMonkey for Firefox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/)
  2. Click **Add to Firefox** to install TamperMonkey
  3. Install the LightWork loader (automatic updates): [LightWork](https://raw.githubusercontent.com/YoutubeQuirks/LightWork/refs/heads/main/LightWorkLoader.user.js)
  4. Important: Configure your UserScript manager using the steps below.

### UserScript manager configuration
#### TamperMonkey
  1. Go to the TamperMonkey settings tab.
  2. Right at the top, set the config mode to "Advanced".
  3. Scroll down or search for "Content Script API" and set it to "UserScripts API Dynamic".
  4. Scroll down a bit again and click save.
  5. LightWork should now always inject reliably!

#### ViolentMonkey
  1. Go to the ViolentMonkey settings tab.
  2. Under the advanced section on the right, enable the "Synchronous page mode" setting.
  3. LightWork should now always inject reliably!

## FAQ
#### Q: Player remake or restoration?
A: LightWork fully restores the old embedded player UI by loading the old player scripts and style sheets. It does not remake or touch any part of the UI itself at all.  
#### Q: Player controls are not looking exactly as they should?
A: This is likely caused by a separate extension or a userscript. Open the video on https://youtubeembedcode.com/en/ in incognito with all extensions disabled and check if the issue persists.
#### Q: Non embeddable videos are not playing correctly?
A: This is caused by a conflicting extension, likely your adblocker. Add an exception for the embedded player (as it does not have ads by default on most sites) and reload the page. This should fix the issue. If not, open an issue.
#### Q: LightWork is injecting too late almost on every page reload?
A: This is caused by your UserScript manager configuration. To fix it, simply follow the configuration steps in the installation guide. After you change it, LightWork will almost never inject too late.
#### Q: What is the difference between the main and the backup player?
A: LightWork works by injecting the player_ias.vflset scripts, which have the old DESKTOP player UI. When backup is off, it uses the latest build version of those scripts. When its on, it uses a fixed, reliable version that requires manual patching to load the video itself, as its outdated. However, the controls and UI works perfectly fine in it. It has slower video loading, so the main player is recommended to be used (on by default).
#### Q: I am having a different player/playback issue?
A: First, toggle all your extensions off any retry. If it still persists, open https://youtubeembedcode.com/en/ in incognito with all extensions disabled and see if playback works. If it does, try clearing cookies/switching accounts in your main browser. If it doesn‘t, open an issue and provide details (open the console and send a screenshot or a complete copy paste of all the text in it).

## Contribution
Contribution to bug fixes or new features is heavily appreciated, but please don‘t use AI to code it. Any pull request containing AI code will be immediately closed.

## Issues
If you encounter any issues or bugs, please create an issue on Github by visiting this URL: https://github.com/YoutubeQuirks/LightWork/issues. Try to make the report without using AI or pasting slop generated messages, please. Provide a complete copy paste or even better, a screenshot, of the entire console when the issue occured. Also provide the browser name, userscript manager and manifest version.

## Updates
If you use the LightWorkLoader, you will automatically receive the latest version on every page load. However, if you want to use LightWork itself as a UserScript (not recommended), you will have to manually update it.

## Configuration

LightWork allows configuration via URL parameters and UserScript flags.

#### Url Parameters:
1.) `?LightWorkIgnore=1`: The player will be ignored by LightWork and the new UI loads.  
2.) `?LightWorkLanguage=LAN_CODE`: The following language will be loaded and used by the player. This has priority over the "?hl=" parameter. (e.g. en_US)

#### UserScript flags:
1.) `LightWork_useBackup`: The backup player will be loaded instead of the main one.  
2.) `LightWork_retryInjection`: If LightWork runs too late and injection fails, this flag will reload the page and retry.  
3.) `LightWork_playRestrictedVideos`: The embedded player will load videos it normally can‘t. This includes videos with embedding disabled, trademarks (like FIFA) and more. Better compatibility for this in the future! Currently does not work with the backup player.    
4.) `LightWork_playVideosInTopFrame`: The embedded player will be able to play videos even when you open it directly. For example, when you open https://www.youtube-nocookie.com/embed/QBVUjVqCW4o in a new browser tab, the video will play without any errors. Normally, Youtube will prevent playback because of an invalid origin (referrer) to fight against easy ad-free playbacks.    

#### Compatibility:
LightWork is also a solution to fix a lot of old extensions/UserScripts that broke because of the new embedded player redesign. Such include Imagus, GoodTube, and much more!  

LightWork dispatches an event called `LightWorkLoaded` on `window` when the player finishes loading. You need to define the listener at documet-start and your code needs to run inside the iframe. Example code:  
```js
window.addEventListener("LightWorkLoaded", () => {
  console.log("LightWork loaded!");
});
```
NOTE: This does not mean that DOM elements, such as `.html5-video-player`, will already be available. Instead, the event tells you that LightWork has successfully completed its job and that the old player has started loading.


### Public Project Usage
You are allowed to use LightWork in your own project (e.g. a browser extension), as long as it follows the [LICENSE](LICENSE) file.  
#### Extension manifest example:
```json
"content_scripts": [
  {
    "matches": [
      "https://*.youtube.com/embed/*",
      "https://*.youtube-nocookie.com/embed/*",
      "https://example.net/*"
    ],
    "js": ["lightwork.js"],
    "run_at": "document_start",
    "world": "MAIN",
    "all_frames": true
  }
]
```  
NOTE: If you want to make sure that LightWork is never too late, you can use the declarativeNetRequest Chrome Extension API to block certain player scripts from loading. Required rules.json:  
```json
[
{
  "id": 1,
  "priority": 1,
  "action": {
    "type": "block"
  },
  "condition": {
    "regexFilter": "/ytembeds/|player_embed_es6",
    "initiatorDomains": ["youtube.com"]
  }
}
]
```

## Copyright
Permission is granted to modify and use the script for personal or public use, provided that the modifications do not aim to
hide the script’s original identity or trademarks.
This copyright notice must remain at the top of the script and not be modified.