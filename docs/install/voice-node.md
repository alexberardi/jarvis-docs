# Voice node

A voice node is a Raspberry Pi with the ReSpeaker 2-Mics HAT that listens for "Hey Jarvis", sends what you say to your server and plays the reply. Install the server first and finish its [setup wizard](setup-wizard.md); the node then needs only the server's address, `http://<server>:7700`.

Jarvis Automation is a **pre-release** (release candidate rc18.26). Builds are on the [releases page](https://github.com/alexberardi/jarvis-server/releases); each one is marked *Pre-release*, so open the newest and look under **Assets**.

## Install it

On a Raspberry Pi running 64-bit Raspberry Pi OS:

```bash
curl -fsSL https://github.com/alexberardi/jarvis-server/releases/download/v0.1.0-rc18.26/install-pi.sh | sudo sh
```

It installs the node, starts it and restarts the Pi. Then pair it from the [mobile app](mobile-app.md): tap **Add Node** and follow the steps. Wherever the Pi isn't on Wi-Fi it opens a setup hotspot (`jarvis-XXXX`) that the app joins to give it the Wi-Fi and the server's address, so you can install it at home and pair it where it will live; a Pi already on the Wi-Fi is found on that network. [Provisioning](../clients/provisioning.md) walks through each step, and [Voice node on a Raspberry Pi](../clients/node-setup.md) covers the node itself.

A Pi that runs the old Python node (`jarvis-node-setup`) moves over with the same line and keeps its identity, room and settings; see [Moving from the Python node](../clients/node-setup.md#moving-from-the-python-node).

## If the node can't reach the server

Run `jarvisd doctor` on the server. It checks that nodes and phones can reach it; `sudo jarvisd doctor --fix` opens the firewall if that is what is in the way.
