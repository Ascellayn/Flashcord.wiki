# ⚠️ This page is awfully unfinished.
This page of the Wiki covers how to create your own Flashcord Module or Replugged Plugin.

**[Get the Flashcord Store Template here.](https://github.com/SiriusBYT/Flashcord-Store-Template)**

# The FlashConfig Python Script
The ["FlashCFG.py"](https://github.com/SiriusBYT/Flashcord-Store-Template/blob/main/FlashCFG.py) file is what you always wanna deal with first regardless if you're publishing a Flashcord Module, Replugged Plugin or Replugged Theme. It should work with any version of Python.

You should only modify the following part of the script:

```
# Edit the following things
IsPlugin = False
Name = "Epic Flashcord Module"
Short_Description = "This module was created using the Flashcord Store Quick Config Python Script!"
Version = "v6.9"
License_Year = "2024"
License = "License dz nuts"


GitHub_Profile = "SiriusBYT"
GitHub_Repo = "Flashcord"
GitHub_Contributors = "SiriusBYT"

Discord = "https://discord.gg/404"
SNDL_Theme = "Dark"
Embed_Color = "#FF0000"

Store_Page_Name = "module_template.html" # NO capitals! Underscores only! CANNOT HAVE "-files" AT THE END!
Folder_Name = "module_template-files" # NO capitals! Underscores only! Must have "-files" at the end!
Embed_FileName = "embed-banner.png" # Notice: GIFs work!
Store_Embed_FileName = "embed-banner.png" # I would still suggest against it due to AuraCloud-E2A's limited space.
```

It should be rather obvious what each variable means, but I'll still explain some: 
- SNDL_Theme has two options available: "Light" and "Dark", they are responsible for setting the global SNDL Theme. If this made no sense at all, have those epic screenshots which should indicate what this option does:

| SNDL-Light | SNDL-Dark |
|:---:|:---:|
![](https://sirio-network.com/flashcord/wiki/store-template/sndl-light.png) | ![](https://sirio-network.com/flashcord/wiki/store-template/sndl-dark.png)

SNDL-Light is recommended if you're not going to set a custom background. Otherwise SNDL-Dark would be a better choice.

- Embed_Color changes the "Spine" color when Discord displays an embed. It is the thin colored line (or curved line) on the left of the embed.
![](https://sirio-network.com/flashcord/wiki/store-template/embed-color.png)

## Flashcord Module: Where the bloody hell do I put my CSS code?
You put it [here](https://github.com/SiriusBYT/Flashcord-Store-Template/blob/main/flashcord/store/modules/module_template-files/main.css), you have absolute total freedom of what you want Flashcord to be with modules, it can be a **simple configuration**, **patches** (ex: making advanced themes work on Vencord) or, well, **entirely new modules** ! (Ex: new "blackout" animation, adding new features, chat effects, etc.)

## Replugged Plugin
Once you're done with configuring your store page with FlashCFG, you're honestly already done. Send away a ping to me at [#flashcord-modules](https://discord.com/channels/501708824990711830/1146158299247562987) on the SGN Discord server and you're good to go! (I don't know how to code plugins so expect the approval process to take significantly longer as I'm asking other people to lend a hand verifying code.)

## Finishing touches
TBD

## [Expert] Customizing your Store Page with SNDL __***MANUALLY***__
The raw code of SNDL can be found at https://sirio-network.com/bin/SNDL-App_Base.css.

You can view a preview of SNDL at https://sirio-network.com/design-language/about

SNDL comes currently with **no real documentation and will remain this way for a long time**. Please note that it will seriously take you a while to understand how it works. You can absolutely create absolutely insanely good looking pages with it if you dedicate yourself to it however.

## Next Step: [🛒 The Flashcord Store](https://github.com/SiriusBYT/flashcord/wiki/The-Flashcord-Store)