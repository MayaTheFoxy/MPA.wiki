# Maya's Petplay Additions

## Installation
 - FUSAM: Open the FUSAM addon manager, search for MPA and select the version you want to use, Stable or Dev.
 - Violentmonkey or Tampermonkey: Clicking on the loader link will take you a page to install the script. Make sure the script is enabled. If you are logged into the club when you install, you will need to refresh the page for it to load.
    - Stable: https://github.com/MayaTheFoxy/MPA/raw/refs/heads/main/loaders/mpaStable.user.js
    - Dev: https://github.com/MayaTheFoxy/MPA/raw/refs/heads/main/loaders/mpaDev.user.js
 - Bookmarklet: Make a new bookmark, name it MPA or whatever you want. You will need to use the bookmarklet each time you log into the club. For the URL paste in the `javascript:(...`
    - Stable`javascript:(()=>{fetch("https://mayathefoxy.github.io/MPA/stableBundle.js").then(r=>r.text()).then(r=>eval(r));})();`
    - Dev: `javascript:(()=>{fetch("https://mayathefoxy.github.io/MPA/devBundle.js").then(r=>r.text()).then(r=>eval(r));})();`

Stable vs dev? All new features are pushed to dev first to work out any kinks. Dev branch will have experimental and potentially buggy content. Choose this one if you want all the content at the small risk of a worse experience. Pick stable if you hate bugs. If you find an issue in either branch, please report it!

## Discord

Join the [MPA Discord](https://discord.gg/9GHwmHEMAS)! Report bugs or errors, suggest new ideas, or chat and get ideas with other petplay lovers.

## Features

### [[Authority|Authority]]
Hand out control of your MPA settings to others or revoke your own access.

### [[Profile|Profile]]
Settings relating to the overall theme of your experience using MPA.

### [[Clicker|Clicker]]
Give your pet immediate positive reinforcement with clicker training.

### [[Virtual Pet|Virtual-Pet]]
Become a virtual pet! Requiring food, water, sleep, and affection.

### [[Miscellaneous|Miscellaneous]]
For things I don't know where else to put.