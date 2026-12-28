---
title: "Baby Steps - Plastic Antweight Combat Robot"
date: 2026-12-21
draft: false
---
![Babysteps](/images/babysteps.png)

This is my second combat robot named Baby Steps. It's a gyroscopic shuffler that weighs 1.5lb and is the first iteration of a new bot type for me. If you are new to combat robotics please read my [Combat Robotics 101](https://ericmo.net/101-guides/combat-robotics-101/) post which explains how combat robotics works. All files are at the bottom of the page.
## Design Philosophy
This bot is all weapon and no drive, so the idea behind it is to be built like a tank, and maximize the amount of energy stored in the weapons. In addition, the electronics was to be made simpler and more robust than my last bot, Accretion Disk, to reduce weight, space, and chance of failure.
## Weight Budget
I used Excel to create a weight budget for each part of the bot.

![Excel Spreadsheet](/images/Excel.png)

## Weapon Design
The goal was to maximize energy, so I had to maximize the moment of inertia and the tip speed of this weapon. Given constraints on the electronics and a direct drive system, I set my weapon diameter to 150mm. The weapon has almost double the moment of inertia compared to my last bot, the downside being to achieve that I had to reduce the bite, which I decided was a nessecary tradeoff. Below are calculations for the weapon and screenshots of it in Orca Slicer.

![Weapon Diameter Calculations](/images/weapondiametercalcs.png)

![Weapon in Slicer](/images/weaponslicer.png)

## Electronics
To simplify the electronics and reduce weight I bought a dual brushless ESC with an integrated radio to replace most of the electronics in Accretion Disk. Because this bot is all weapon, I could also get rid of the drive ESCs, meaning that the only electronics on this bot were 2 brushless motors, the new dual ESC with integrated radio, and a 3S battery.

![Electronics](/images/babystepselectronics.png)

## Armor Design
Using the weight savings from electronics, I made the armor much thicker and more angled compared to Accretion Disk, and also increased wall count and infill in the slicer. Additionally I added 3D printed hair on the outside to act as additional ablative armor to reduce energy from spinners and maintain distance between bots.

![Armor](/images/babystepsarmor.png)

## Resources
3mf file: [Download](/downloads/Babysteps_SettingsX2D.3mf)

Dual ESC with radio: https://palmbeachbots.com/products/catalyst-dual-brushless-esc-with-rx-afhds2a

Battery: https://www.amazon.com/OVONIC-Battery-Package-Including-Batteries/dp/B0D3F6NPMF

Brushless Motor: https://www.amazon.com/dp/B08KRRWM7F?plpRedirect=mhFallback 