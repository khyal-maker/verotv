---
layout: default
title: Support
permalink: /support/
---

# Vero Support

Vero is a remote for the TVs in your home. It works over your Wi-Fi.

**Contact:** support@parkvero.com. Please include your phone model, your TV's brand and model, and what happened. We read every message.

## Getting started

1. Connect your phone to the **same Wi-Fi network** as your TV. Guest networks and some mesh or "AP isolation" settings keep devices apart; use the main network.
2. Turn the TV on.
3. In Vero, tap **Add a TV**. TVs that announce themselves appear under "On this network". If yours isn't listed, type its IP address and choose its type. The TV's IP address is usually under Settings → Network → Network status.
4. Approve the pairing **on the TV**: type the code the TV shows into Vero, or choose **Allow** on the TV.

**Try it without a TV:** on the Add a TV screen, under **Try without a TV**, add the **Demo TV**. It shows code 4F2A9C, and every control works against it.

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

## Can't find my TV?
{: #cant-find-tv}

Vero finds TVs on your home network. If none show up, Vero's **Add a TV** screen tells you what it noticed. Here is what each message means.

- **"This device isn't on Wi-Fi":** Vero can't reach TVs over mobile data. Join the same Wi-Fi network as your TV.
- **"A VPN is on":** a VPN sends your traffic away from home, so the TV can't be seen. Turn the VPN off while you use Vero, or turn on your VPN app's option to allow local network (LAN) access.
- **"Your Wi-Fi didn't give this device an address":** the phone joined the Wi-Fi, but the router didn't hand it an address, so it can't talk to anything at home. Try these in order:
  1. Turn Wi-Fi off and on, or forget the network and join it again.
  2. Android: open the network's settings and set **Privacy** to **Use device MAC**. iPhone: Settings → Wi-Fi → ⓘ next to your network → turn off **Private Wi-Fi Address**. Some routers refuse the random addresses phones use for privacy.
  3. Restart your router.
- **"Allow Vero to find TVs" (iPhone):** turn on Settings → Privacy & Security → **Local Network** → Vero.
- **"No TVs found yet":** check that:
  - the TV is on (some TVs switch their network off in deep standby; wake them with their own remote);
  - the TV and phone are on the **same** network, not a guest network, an extender with its own name, or a separate 2.4 GHz / 5 GHz network;
  - your router doesn't have **AP isolation** or **client isolation** turned on.

**Still nothing? Add the TV by its IP address.** Find it on the TV under Settings → Network → Network status (or About), for example 192.168.1.40. In Vero, enter it under **Or enter its IP address**, choose the TV type and tap **Add TV**.

## Common problems

- **"Can't reach the TV":** check that the phone and TV are on the same Wi-Fi and that the TV is on. Some TVs switch their network off in standby; wake them with the TV's own remote once, or enter the TV's MAC address so Vero can wake it with Wake-on-LAN.
- **The TV isn't found:** see [Can't find my TV?](#cant-find-tv) above.
- **"The TV's identity changed" or the TV no longer recognises the phone:** this happens after a TV reset or a firmware update. Pair again; your other TVs aren't affected.
- **Typing doesn't appear:** open a text field (such as search) on the TV first, then open Vero's keyboard.
- **Widgets show "No TV yet":** open Vero once and choose a TV.

## Privacy

Vero has no ads, no accounts and no tracking, and it doesn't collect any data. Read the [privacy policy](https://khyal-maker.github.io/verotv/privacy/).

Vero is an independent app and is not affiliated with Samsung, LG, Sony, Google, Amazon, Vizio, Philips, TP Vision or Hisense.
