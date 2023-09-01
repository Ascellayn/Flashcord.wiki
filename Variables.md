# THIS PAGE IS A WORK IN PROGRESS

# 📜 Variables
In order to modify any Flashcord Variable, you must add this **at the end of your QuickCSS**, below is an example of how it should look like:
```
@import url("https://sirio-network.com/flashcord/sid.css");

:root {
    /* Insert your variables here.
    Here is a valid example (that you aren't supposed to modify lol): */
    --Flashcord-Splash: "I edited the Splash Text, \A I'M INVINCIBLE NOW MUHAHAHA!";
}
```
Flashcord variables will always have their default value next to their respective name in the code blocks.

## 🎯 Primary Variables
These variables drastically change the look and feel of Flashcord when modified.
### 🚦Animation Control
As the name implies, these variables control the speed of animations in Flashcord, please note that they're different from **transitions**, animations cannot be controlled by the user depending on what they're doing. An example of an animation is the fading in of certain elements.

Despite what their names say, no these values are indeed not multipliers, they used to, but not anymore because it made no sense since no one knew the original values. The same can be said for Transition Variables.
```
/* Flashcord Animation Control */
    --Flashcord-AnimMult-XFast: 62.5ms;
    --Flashcord-AnimMult-Fast: 125ms;
    --Flashcord-AnimMult-Normal: 250ms;
    --Flashcord-AnimMult-Slow: 500ms;
    --Flashcord-AnimMult-XSlow: 1s;
    --Flashcord-AnimMult-XTSlow: 2s;
    --Flashcord-AnimMult-XTXSlow: 4s;
/* This is just a code artifact from Flashcord Alpha,
it is only used now for extremely specific animations. */
    --Flashcord-Animations: 1;
```
### 🚥 Transition Control
This is very similar to animations, except the elements affected are those who get modified if the user is doing something specific. An example of a transition is the user hovering the channel list, causing it to slide to reveal itself.
```
/* Flashcord Transition Control */
    --Flashcord-TransMult-XFast: 62.5ms;
    --Flashcord-TranMult-Fast: 125ms;
    --Flashcord-TranMult-Normal: 250ms;
    --Flashcord-TranMult-Slow: 500ms;
    --Flashcord-TranMult-XSlow: 1s;
```
### 👓 Blur Control
These variables controls if you're blind or not. Okay maybe not unfortunately, Flashcord isn't a cure for vision problems (unfortunately). An example of where blur is used is when you are hovering on a focused image. **Flashcord's blurs are a major performance issue on really low-end systems, disable them by setting each variable to 0.**
```
/* Flashcord Blur Control */
    --Flashcord-Blur-Heavy: 16px;
    --Flashcord-Blur-Medium: 8px;
    --Flashcord-Blur-Light: 4px;
```
## 💥 Miscellaneous Variables 
Theses are random variables that still drastically changes Flashcord's looks:
```
/* Adjusts the rounded corners of certain elements.
This variable sets itself to 0 when certain themes are
enabled that are meant to not have rounded corners.
(Replugged only, refer to the theme compatibility list page) */
    --Flashcord-Border_Radius: 25px;
```

## 🎨 Color Variables 
These are a VERY work in progress and only affect a very small part of Flashcord right now.
```
/* Theses accent colors are mainly used in Iridescent Mode */
--Flashcolord-Light_Accent: rgba(0,155,255,0.5);
--Flashcolord-Dark_Accent: rgba(255,55,0,0.5);
```


## 🌅 Theme Specific Variables
These variables are responsable for modifying specific elements of the advanced Flashcord themes such as Custom Background Mode, Iridescent Light/Dark Mode (also called Bloat Mode) and Transparent Mode. 

### 🖼️ Custom Background Mode (ThemeHooker)
⚠️ Due to limitations, the "ChatSlide" Module will be a lot more laggy than on basic themes. Refer to the Flashcord Modules section of the wiki for more information.

The Custom Background Mode is an advanced theme that lets you choose any background image you want, the following variables lets you change the image and also edit how blurry and dark it is. To edit the default background and the filter you must add this at the end of your QuickCSS:
```
/* Replace the URL with the URL of your image, the URL must be in quotes. Below is the default value.
Any image that can be opened in a web browser should work, this means that yes, GIFs and animated PNG/WEBM will work. */
    --Flashcord-CBM_Light-Image: url("https://sirio-network.com/flashcord/bgr-test.jpg"); /* Light Mode */
    --Flashcord-CBM_Dark-Image: url("https://sirio-network.com/flashcord/hypernner.jpg"); /* Dark Mode */
/* By default, the brightness value is 0.5 which is half as bright. Feel free to edit the brightness and blur values. */
    --Flashcord-CBM_Light-Filter: blur(8px) brightness(1); /* Light Mode */
    --Flashcord-CBM_Dark-Filter: blur(16px) brightness(0.5); /* Dark Mode */
/* These are the colors used for the background of certain pop-up menus. */
    --Flashcolord-CBM_Light-Floating: rgba(255,255,255,0.5);
    --Flashcolord-CBM_Dark-Floating: rgba(0,0,0,0.5);
```

### 🖼️ Custom Background Mode
**WARNING: Do not use theses variables with ThemeHooker, they won't work.**
```
/* Replace the URL with the URL of your image, the URL must be in quotes. Below is the default value.
Any image that can be opened in a web browser should work, this means that yes, GIFs and animated PNG/WEBM will work. */
    --Flashcord-CBM_Image: url("https://sirio-network.com/flashcord/bgr-test.jpg");
/* By default, the brightness value is 0.5 which is half as bright. Feel free to edit the brightness and blur values. */
    --Flashcord-CBM_Filter: blur(16px) brightness(0.5);
```

### 🌈 Iridescent Mode (ThemeHooker) [⚠️ HIGH-END SYSTEMS ONLY]
TBD

### 👻 Transparent Mode (ThemeHooker)
TBD

## 🍉 Secondary Variables
TBD

## 🤡 funi variables
You aren't supposed to edit those. But you can.

No support is guaranteed if you edit these.
```
/* Technical Flashcord Information,
No support will be provided if you edited these
as they greatly help with troubleshooting. */
  --Flashcord-Branch: "Flashcord Beta";
  --Flashcord-Channel: "bSID";
  --Flashcord-Version: "230831";

/* Debug Information,
No support will be provided if you edited these
as they greatly help with troubleshooting. */
  --FlashCore-Client
  --FlashCore-OS
  --FlashCore-Theme
  --FlashCore-Discord_Branch
  --FlashCore-Import_Method


/* Splash Text Information,
These are used to show the small yellow text
inside the "Control" Module. */
  --Flashcord-Splash: "screw replugged store \A we have chinese knockoff";
  --Flashcord-SplashSca: 0.9;
  --Flashcord-SplashTrX: 0px;
  --Flashcord-SplashTrY: 0px;
  --Flashcord-SplashMAR: 40px;

```

## Next Step: [🏗️ Flashcord Modules](https://github.com/SiriusBYT/flashcord/wiki/Flashcord-Modules)