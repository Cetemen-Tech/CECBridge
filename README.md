<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="CECBridge app icon">
</p>

<h1 align="center">CECBridge</h1>

<p align="center">
  <b>For Macs that use a TV as their screen.</b><br>
  Your TV's volume, power and remote on your Mac's keyboard.
</p>

<p align="center">
  <a href="https://cecbridge.com">Website</a> ·
  <a href="https://cecbridge.com/download/">Download</a> ·
  <a href="https://cecbridge.com/pricing/">Pricing</a> ·
  <a href="https://cecbridge.com/help/">Help</a> ·
  <a href="https://cecbridge.com/support/">Support</a>
</p>

> [!NOTE]
> **There is no source code here.** CECBridge is a closed-source, paid macOS app made by
> [Cetemen Tech](https://github.com/Cetemen-Tech). This repository is the public place for bug reports, feature
> requests and release notes. To get the app, use the [download page](https://cecbridge.com/download/).

![The small CECBridge TV open below the macOS menu bar, showing the TV's volume](assets/menubar.jpg)

## What it does

- **Volume keys for your TV.** macOS can't change the volume of a TV connected with HDMI. CECBridge sends your
  keyboard's volume and mute keys to the TV over your local network, while the TV is your Mac's sound output.
- **A small TV in the menu bar.** Volume, mute, power and remote, one click away.
- **Turn the TV on and off.** ⌥⌘M turns it on and switches it to your Mac, ⌥⌘X turns it off. Needs a Mac with
  HDMI-CEC.
- **Your keyboard is the remote.** ⌥⌘K puts a remote control on the screen: arrows, OK, back, home, channels,
  playback and apps. Tested with Samsung.
- **Type on the TV.** Press Tab in remote mode to type into a text box on the TV, such as its search. Some apps don't
  accept typed text.
- **Next HDMI input.** ⌥⌘⇥ switches the TV to its next input, also on Macs without HDMI-CEC.
- **Private.** No account, no analytics. Your TV is controlled over your local network.
- **Native.** Notarized by Apple, runs natively on Apple silicon and Intel Macs.

All shortcuts can be changed or turned off in Settings.

| Volume | Remote | Settings |
|---|---|---|
| ![Changing the TV's volume from the small TV](assets/volume.jpg) | ![The remote control that the keyboard drives](assets/remote.jpg) | ![The settings window](assets/settings.jpg) |

## Does it work with my TV?

| TV | Status |
|---|---|
| Samsung | Tested |
| LG webOS, Sony, Roku, Google TV / Android TV | Support is included, still being tested |
| Other TVs that accept volume control over the network (DLNA) | Volume may work |

What works differs from brand to brand. See [Before you start](https://cecbridge.com/help/before-you-start/), and use
the free trial to check your own TV. If you have one of the brands still being tested,
[tell us how it goes](../../issues/new/choose).

Not possible yet: changing the TV's brightness, choosing a certain HDMI input, controlling an AV receiver.

## Pricing

- **Free trial:** everything for 7 days. It starts inside the app, needs no payment and nothing renews.
- **License:** a one-time purchase of **$12.99**, for up to 3 of your Macs, with updates for CECBridge 1.x. Full refund
  within 14 days, and longer if your TV doesn't work and you told us within them. No subscription.

A Mac App Store version is coming soon. Details on the [pricing page](https://cecbridge.com/pricing/).

## Requirements

- **Mac:** macOS 15 or later, Apple silicon or Intel.
- **TV:** on the same network as the Mac.
- **Turning the TV on and off:** a Mac with HDMI-CEC, such as a Mac mini with M4, a MacBook Pro with M3 Pro or later,
  a Mac Studio (2025), or an Apple silicon Mac with an Apple or Belkin USB-C to HDMI adapter. HDMI-CEC must be on in
  the TV's settings (Samsung calls it Anynet+, LG SimpLink, Sony BRAVIA Sync). Volume keys work without it.

## Questions

**Is CECBridge open source?**<br>
No. It is a closed-source, paid app. This repository holds no code; it is here for support and release notes.

**Which permissions does it ask for?**<br>
Local Network, to find and control your TV. For the volume keys, Accessibility in System Settings > Privacy &
Security (macOS 27 calls it Device Control and Data Access).

**The volume keys don't change the TV's volume.**<br>
Check that the TV is your Mac's sound output and that the permission above is on, then quit CECBridge and open it
again. See [Volume keys](https://cecbridge.com/help/volume-keys/).

**The TV doesn't turn on or off.**<br>
Both your Mac and your TV need HDMI-CEC. See
[Turning the TV on and off](https://cecbridge.com/help/turning-the-tv-on-and-off/).

## Help

- [Before you start](https://cecbridge.com/help/before-you-start/)
- [Keyboard shortcuts](https://cecbridge.com/help/keyboard-shortcuts/)
- [Controlling the TV from the keyboard](https://cecbridge.com/help/controlling-the-tv-from-the-keyboard/)
- [Switching HDMI inputs](https://cecbridge.com/help/switching-hdmi-inputs/)

## Support

- **Found a bug or want a feature?** [Open an issue](../../issues/new/choose). Please include your CECBridge version
  (shown in About CECBridge), macOS version, Mac model, TV brand and model, and how the Mac is connected to the TV.
- **Your TV doesn't respond?** Choose Settings > Create Report… and email the report to
  [support@cecbridge.com](mailto:support@cecbridge.com). It contains network details such as IP addresses and device
  names, so don't paste it into a public issue.
- **Licenses, purchases and refunds:** email [support@cecbridge.com](mailto:support@cecbridge.com). Never post license
  keys, order numbers or personal files in a public issue.

---

© 2026 Cetemen Tech. All rights reserved.
Mac and macOS are trademarks of Apple Inc. Samsung, LG, Sony, Roku, Google TV and Android TV are trademarks of their
respective owners. CECBridge is not affiliated with or endorsed by them.
