# LightWork

## Introduction
LightWork is an open source browser Userscript that returns the old embedded Youtube player UI. It does this by loading the old player interface from before March 2026.

### IMPORTANT NOTE
Any version below 0.84 will eventually stop working due to the new changes in Youtube player authentication.
Please either use the LightWork loader or update to 0.84+ in the main UserScript.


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

## Configuration

LightWork allows configuration via URL parameters and UserScript flags.

#### Url Parameters:
1.) `?LightWorkIgnore=1`: The player will be ignored by LightWork and the new UI loads.  
2.) `?LightWorkLanguage=LAN_CODE`: The following language will be loaded and used by the player. This has priority over the "?hl=" parameter. (e.g. en_US)

#### UserScript flags:
1.) `LightWork_useBackup`: The backup player will be loaded instead of the main one.  
2.) `LightWork_retryInjection`: If LightWork runs too late and injection fails, this flag will reload the page and retry.  
3.) `LightWork_playRestrictedVideos`: The embedded player will load videos it normally can‘t. This includes videos with embedding disabled, trademarks (like FIFA) and more. Better compatibility for this in the future! Currently does not work with the backup player.  
NOTE: You will have to disable your adblocker in the embedded player in order to use this, as it conflicts. The player is already ad-free, so you don‘t need it anyways.

#### Compatibility:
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
NOTE: If you want a 100% chance that LightWork is never too late, you can use the declarativeNetRequest Chrome Extension API to block certain player scripts from loading. Required rules.json:  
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

## Issues
If you encounter any issues or bugs, please create an issue on Github by visiting this URL: https://github.com/YoutubeQuirks/LightWork/issues.

## Updates
You can now use the LightWork loader, which automatically executes the latest version of the script. If you still want to use LightWork itself as a UserScript, you will have to manually update it via your UserScript manager.