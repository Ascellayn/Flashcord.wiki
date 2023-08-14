# 🧨 Common Issues

## 🤷 Broken Friends Tab
You have too many friends, what a flex... Anyways just add this to your QuickCSS and it should entirely remove the Friends Tab redesign, fixing the problem.
```
:root {
    --FlashCore-Friends: FC-VOID;
}
```

## 😭 Lag
Flashcord Beta has been optimized to the absolute maximum possible, if your PC is still struggling to run it, then unfortunately you have to live with it. Your PC is way too under-powered and you had your expectations way too high. The main causes of lag is an under-powered CPU. There are several modules you can however disable which may improve performance a little bit.

The modules you may want to disable are: 
- FlashCore-GuildNav_Notification: FC-GuildNav_Animated;
    - Solution: Set the variable to "FC-GuildNav_Static".
- FlashCore-ChannelNav_Notification: FC-ChannelNav_Animated;
    - Solution: Set the variable to "FC-ChannelNav_Static".
- Flashcord-Chat_Effects: FC-ChatEffects_Animated;
    - Solution: Set the variable to "FC-VOID" or "FC-ChatEffects_Text".
- FlashCore-Focus: FC-Focus;
    - Solution: Set the variable to "FC-VOID" or disable blur with "Flashcord-Blur-Medium".

- FlashCore-ChatSlide: FC-ChatSlide_Legacy; (IF USING CUSTOM THEME BACKGROUND)
    - Solution: Set the variable to "FC-VOID".
- Flashcord-Badges: FC-Badges;
    - Solution: Set the variable to "FC-VOID".
- FlashCore-MGM-Control: FC-ControlPanel;
    - Solution: Set the variable to "FC-VOID".

If after all of this Flashcord is still literally unsuable, you should seriously upgrade your Pentium 4 CPU or something. And be happy that Flashcord no longer performs like ["Flashcord Legacy"](https://github.com/SiriusBYT/flashcord-legacy).

In other words, your PC cannot run Crysis nor Flashcord.

## ⚠️ Disabling Warnings
⚠️ WARNING: This is a warning and you MUST KNOW ABOUT IT MUHAHAHAHA-

Add this to your QuickCSS below your @import line if you are using Flashcord with said method.
```
:root {
    --Flashcord-Warnings: FC-VOID;
}
```