# You shouldn't be seeing this yet.
## TLDR of what this page is:
Flashcord's next major update is bringing in a ridiculous amount of under the hood changes, most notably a **complete change in variable names** (this was voted by the community).

# 📜 Variables
In order to modify any Flashcord Variable, you must add this **at the end of your QuickCSS**.

Flashcord variables will always have their default value next to their respective name in the code blocks.

## 🎯 Primary Variables
These variables drastically change the look and feel of Flashcord when modified.
### 🚦Animation Control
As the name implies, these variables control the speed of animations in Flashcord, please note that they're different from **transitions**, animations cannot be controlled by the user depending on what they're doing. An example of an animation is the fading in of certain elements.

Despite what their names say, no these values are indeed not multipliers, they used to, but not anymore because it made no sense since no one knew the original values. The same can be said for Transition Variables.
```
:root {
/* Flashcord Animation Control */
    --Flashcord-AnimMult-XFast: 62.5ms;
    --Flashcord-AnimMult-Fast: 125ms;
    --Flashcord-AnimMult-Normal: 250ms;
    --Flashcord-AnimMult-Slow: 500ms;
    --Flashcord-AnimMult-XSlow: 1s;
    --Flashcord-AnimMult-XTSlow: 2s;
    --Flashcord-AnimMult-XTXSlow: 4s;
/* This is just a coding artifact from Flashcord Alpha,
it is only used now for extremely specific animations. */
    --Flashcord-Animations: 1;
}
```
### 🚥 Transition Control
This is very similar to animations, except the elements affected are those who get modified if the user is doing something specific. An example of a transition is the user hovering the channel list, causing it to slide to reveal itself.
```
:root {
/* Flashcord Transition Control */
    --Flashcord-TransMult-XFast: 62.5ms;
    --Flashcord-TransMult-Fast: 125ms;
    --Flashcord-TransMult-Normal: 250ms;
    --Flashcord-TransMult-Slow: 500ms;
    --Flashcord-TransMult-XSlow: 1s;
}
```
### 👓 Blur Control
These variables controls if you're blind or not. Okay maybe not unfortunately, Flashcord isn't a cure for vision problems (unfortunately). An example of where blur is used is when you are hovering on a focused image. **Flashcord's blurs are a major performance issue on really low-end systems, disable them by setting each variable to 0.**
```
:root {
/* Flashcord Blur Control */
    --Flashcord-Blur-Heavy: 16px;
    --Flashcord-Blur-Medium: 8px;
    --Flashcord-Blur-Light: 4px;
}
```
## 💥 Miscellaneous Variables 
Theses are random variables that still drastically changes Flashcord's looks:
```
```

## 🎨 Color Variables 

## 🌅 Theme Specific Variables
These variables are responsable for modifying specific elements of the advanced Flashcord themes such as Custom Background Mode, Iridescent Light/Dark Mode (also called Bloat Mode) and Transparent Mode. 

### 🖼️ Custom Background Mode
```
:root {
}
```

### 🌈 Iridescent Mode (ThemeHooker) [⚠️ HIGH-END SYSTEMS ONLY]
TBD

### 👻 Transparent Mode (ThemeHooker)
TBD

## 🍉 Secondary Variables
TBD


## Next Step: [🏗️ Flashcord Modules](https://github.com/SiriusBYT/flashcord/wiki/Flashcord-Modules), or if you're in a hurry: [🤷 Broken Friends Tab](https://github.com/SiriusBYT/flashcord/wiki/Common-Issues#-broken-friends-tab)