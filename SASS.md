# Prerequisites

## Downloads / Command Prompt Lines
* First, you will want to download node.js [here](https://nodejs.org/en/) (just download the LTS version), as we will be utilizing npm (a tool needed to be installed that's part of node) to actually install sass.
* This line of code is just used to check that you actually have npm installed (can be done locally):
```
npm
```
* Next you will use this line to actually install sass :
```
npm install -g sass
```
* Once finished, you will want to go to the corresponding folder where your styles.scss is stored and run this line of code for it. It's basically going to watch the scss file for changes and apply them to the css file. (If you are having trouble go to your command prompt and then access the subsequent folder to run this line).
```
sass styles.scss:styles.css --watch
```
## Required Plugins
* You will need the SASS and File Watchers Plugins. To download them, press Ctrl + Alt + S and access the plugin page by searching for it like this:
![image](https://user-images.githubusercontent.com/72889453/149644430-22757673-f31e-4d31-bc86-bc384fbf3a09.png)
* With the file watchers plugin, you will now be met with this message at the top of your scss file. Make sure to press yes.
![image](https://user-images.githubusercontent.com/72889453/149644494-621ed29a-7fc3-46e7-a004-73e244145cd7.png)
