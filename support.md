---
layout: default
title: Support
permalink: /support/
---

# VeroTV Support

VeroTV is a remote for the TVs in your home. It works over your Wi-Fi.

**Contact:** support@parkvero.com. Please include your phone model, your TV's brand and model, and what happened. We read every message.

## Getting started

1. Connect your phone to the **same Wi-Fi network** as your TV. Guest networks and some mesh or "AP isolation" settings keep devices apart; use the main network.
2. Turn the TV on.
3. In VeroTV, tap **Add a TV**. TVs that announce themselves appear under "On this network". If yours isn't listed, type its IP address and choose its type. The TV's IP address is usually under Settings → Network → Network status.
4. Approve the pairing **on the TV**: type the code the TV shows into VeroTV, or choose **Allow** on the TV.

**Try it without a TV:** add **Living Room (Demo TV)** from the Add a TV screen. It shows code 4F2A9C, and every control works against it.

## Each kind of TV

| TV | What to choose | What the TV asks |
| --- | --- | --- |
| Android TV / Google TV (Sony, Philips, TCL, Hisense, Xiaomi and others) | Android TV | Shows a 6-character code |
| Samsung (Tizen, 2016 and later) | Samsung | Allow / Deny prompt. Under Settings → General → External Device Manager → Device Connection Manager, access notifications should be on |
| LG (webOS) | LG | Allow prompt. Turn on **LG Connect Apps** / **Mobile TV On** if your model has it |
| Sony BRAVIA (not Android TV models) | Sony | Shows a 4-digit PIN. Turn on Settings → Network → Home network setup → **IP control** |
| Vizio SmartCast | Vizio | Shows a 4-digit PIN |
| Philips with JointSPACE (ports 1925 / 1926, mostly European models) | Philips (JointSPACE) | Shows a PIN on newer models. Philips Android TVs without JointSPACE, such as US models, use **Android TV** |
| Hisense VIDAA (older firmware) | Hisense VIDAA | Shows a 4-digit PIN. Newer VIDAA firmware isn't supported yet; the app says so |
| Amazon Fire TV | Fire TV | Turn on Settings → My Fire TV → Developer options → **ADB debugging**, then choose **Allow** on the "Allow USB debugging?" prompt |

## Common problems

- **"Can't reach the TV":** check that the phone and TV are on the same Wi-Fi and that the TV is on. Some TVs switch their network off in standby; wake them with the TV's own remote once, or enter the TV's MAC address so VeroTV can wake it with Wake-on-LAN.
- **The TV isn't found:** add it by IP address. On iPhone, check Settings → Privacy & Security → **Local Network** → VeroTV is on.
- **"The TV's identity changed" or the TV no longer recognises the phone:** this happens after a TV reset or a firmware update. Pair again; your other TVs aren't affected.
- **Typing doesn't appear:** open a text field (such as search) on the TV first, then open VeroTV's keyboard.
- **Widgets show "No TV yet":** open VeroTV once and choose a TV.

## Privacy

VeroTV has no ads, no accounts and no tracking, and it doesn't collect any data. Read the [privacy policy](https://khyal-maker.github.io/verotv/privacy/).

VeroTV is an independent app and is not affiliated with Samsung, LG, Sony, Google, Amazon, Vizio, Philips, TP Vision or Hisense.
