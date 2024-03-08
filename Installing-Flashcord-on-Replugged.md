# Notice:
This page will soon be replaced by the interactive "Flashcord Installer" web page. It won't be as in detail as this page but it will make it easier for new client modifications users.

## ℹ️ Flashcord STRONGLY RECOMMENDS Installing [OpenAsar](https://openasar.dev/) along with Replugged.
To install OpenAsar along with Replugged, you must **Install OpenAsar BEFORE installing Replugged**.
Flashcord recommends OpenAsar as it strongly helps with performance issues.

## ⬇️ Installing Flashcord
Before you can Install Flashcord, make sure to decide **which branch of Flashcord you'd like to use**. This choice is really important as you'll choose between **stability or new features**. Flashcord has two branches:

🦺 **Stable (STB)**, which as the name implies, is a more stable and tested version of Flashcord, updates are frequent on a weekly basis. Stable is perfect for those who want a "it just works" theme. **Please note that Stable is usually insanely out of date. The specified variables or modules in the wiki may not exist or have changed name.**

🔥 **Unstable (SID)**, is exactly what it sounds like. New code gets pushed every night, broken or not. Certain features can get added and removed a version later. SID is truly for the bleeding edge fans. **⚠️ Warning: Replugged will automatically update Flashcord SID when you open Discord.**

### 🦺 Installing Flashcord **Stable (STB)** (@Import Method)
Notice: Stable is broken beyond recognition and is insanely out of date. I'm not planning to update it in a while due to how SID is being updated so slowly. Please use SID.
- Open your User Settings
- Click on the "QuickCSS" Tab
- Paste the following line of code at **the very top of your QuickCSS**
```
@import url("https://sirio-network.com/flashcord/stable.css");
```

### 🔥 Installing Flashcord **Unstable (SID)** (@Import Method)
- Open your User Settings
- Click on the "QuickCSS" Tab
- Paste the following line of code at **the very top of your QuickCSS**
```
@import url("https://sirio-network.com/flashcord/sid.css");
```
- Click the "Apply Changes" button.
Congratulations, you have installed Flashcord SID!

### 💪 Force Updating Flashcord for the @Import Method
Sometimes when something horribly goes wrong after an update, a Hotfix (HF) update will happen, however Replugged doesn't always update immediately Flashcord in those cases.

- Open your User Settings
- Click on the "QuickCSS" Tab
- Open Discord's DevTools by pressing **CTRL + SHIFT + I**
- Navigate to the "Network" Tab
- Make sure that the "Disable cache" checkbox is blue
- Click the "Apply Changes" button.

Flashcord SID should now be updated no matter what. If you are still unable to update, please follow the announcements in the [SGN Discord Server](https://discord.gg/z93kHwGuZt) and or ask for support.

### 😀 Enabling the Channel Emojis Experiment
Flashcord was built around the "Channel Emojis" Experiment, it is **HEAVILY recommended** to enable it.
- Open your User Settings
- Click on the "General" Tab in the Replugged Section
- Check the "Enable Discord Experiments" toggle and ignore the warning, **no one has been banned for using custom Discord clients or experiments**, you will be safe
- Reopen your User Settings
- Scroll down and click on the "Experiments" Tab
- Type in the search box "Channel Emojis"
- Click on the experiment and change the "Bucket Override" from whatever it was to "Treatment 2".
Congratulations! You now have the required minimum for a good Flashcord Experience!

### 💉 Required Plugins
Thanks to the help of certain developers, Flashcord can work much better thanks to them! The following plugins are required:

- [ThemeHooker](https://github.com/SiriusBYT/ThemeHooker) by [SiriusBYT](https://github.com/SiriusBYT) [(Click here to Install)](https://replugged.dev/install?identifier=SiriusBYT/ThemeHooker&source=github)

This plugin is an absolute necessity if you're considering to use Advanced Themes such as Iridescent Mode Light/Dark or Transparent Mode.

- [Magnificent](https://github.com/Socketlike/Magnificent) by [Socketlike](https://github.com/Socketlike) [(Click here to Install)](https://replugged.dev/install?identifier=lib.evelyn.Magnificent)

This plugin is required because **otherwise, zooming into images by hovering on them will be extremely blurry**, having this plugin prevents you from thus having to take a trip back to your web browser to see small images.

- [LegalDiscordBypasses](https://github.com/Tharki-God/LegalDiscordBypasses) by [Tharki-God](https://github.com/Tharki-God) [(Click here to Install)](https://replugged.dev/install?identifier=dev.tharki.LegalDiscordBypasses)

If you do not have Discord Nitro, this plugin is required as certain **Flashcord themes such as the Custom Background Image Theme is actually set to a Discord Nitro Theme internally** (which helps me to not make it ultra-jank to activate it), this plugin lets you activate those themes without Nitro.

### 💉 Recommended Plugins
These plugins are not really vital, but Flashcord was built with these in mind.

- [Greentext](https://github.com/lexisother/replugged-plugins/tree/master/plugins/greentext) by [lexisother](https://github.com/lexisother) [(Click here to Install)](https://replugged.dev/install?identifier=dev.alyxia.greentext)

The [4Chan Chat Effect](https://github.com/SiriusBYT/flashcord/wiki/Chat-Effects#%EF%B8%8F-4chan-chat-effect-httpflashcord4chan) works better with this plugin as it automatically enables itself if a message contains Green Text.

# What happened to the Addon-Style installation method?
Simply put, I cannot be bothered anymore to update Flashcord for the Replugged Store, at least for both the SID and STB branch. The Replugged Team does not care about Flashcord anymore, I'm pretty sure they hate it even. It's not worth me fighting over getting into the Replugged Store.

I've been now working on my own ["store"](https://sirio-network.com/flashcord/store) which allows way more things than they do, albeit while it is sketchy, my store now has plugins that have not been approved to their store. If you're a plugin developer and can't post your plugin to the Replugged store, feel free to contact me and I'll put yours on my own store.

## Next Step: [🎉 Chat Effects](https://github.com/SiriusBYT/flashcord/wiki/Chat-Effects)