WIP PAGE

## 🖼️ Custom Background Mode
The Custom Background Mode is an advanced theme that lets you choose any background image you want, the following variables lets you change the image and also edit how blurry and dark it is. To edit the default background and the filter you must add this at the end of your QuickCSS:
```
:root {
/* Replace the URL with the URL of your image, the URL must be in quotes. Below is the default value. */
    --Flashcord-CBM_Image: url("https://sirio-network.com/flashcord/bgr-test.jpg");
/* By default, the brightness value is 0.5 which is half as bright. Feel free to edit the brightness and blur values. */
    --Flashcord-CBM_Filter: blur(16px) brightness(0.5);
}
```