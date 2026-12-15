# Voice node on a Raspberry Pi

The Raspberry Pi voice node listens for "Hey Jarvis", sends what you say to your server and plays the reply. It is `jarvis-agent`, the same program as the [desktop agent](../agent/index.md), run with its Pi profile: the voice pipeline plus the ReSpeaker HAT's LEDs and button. Each server release carries it, with its installer, `install-pi.sh`.

It talks to `jarvisd`, the Jarvis Automation server, at one address: `http://<server>:7700`. Install the server first (see [Install](../install/index.md)); Jarvis Automation is a **pre-release** (release candidate rc18.20).

!!! note "The Python node is retired"
    The old Python node (`jarvis-node-setup` and its `install.sh`) is no longer the Pi node. A Pi that runs it moves to this one with the same install line, keeping its identity; see [Moving from the Python node](#moving-from-the-python-node).

## Install

You need a Raspberry Pi 4 or Pi Zero 2 W running **64-bit** Raspberry Pi OS, with the **ReSpeaker 2-Mics HAT v2.0** for the microphone, speaker, LEDs and button. On the Pi, run:

```bash
curl -fsSL https://github.com/alexberardi/jarvis-server/releases/download/v0.1.0-rc18.20/install-pi.sh | sudo sh
```

That one line downloads the node and checks it against the release's signed checksums, sets up the Pi (the HAT, audio, Bluetooth and Wi-Fi), starts the node and restarts the Pi. Run it again at any time to repair a Pi.

## Pair it with your server

After the restart, a Pi that isn't paired yet is in setup mode (on the HAT, a slow blue breath). In the [mobile app](../install/mobile-app.md), tap **Add Node** and follow the steps; [Provisioning](provisioning.md) walks through them.

- Wherever the Pi isn't connected to Wi-Fi, it opens a setup hotspot, `jarvis-<id>`. The app joins it and gives the node the Wi-Fi to use and your server's address. So you can install it at home and pair it where it will live.
- Where it is already on the Wi-Fi, it opens no hotspot: the app finds it on that network.

## Moving from the Python node

Run the same line on a Pi that runs the old Python node. The new node takes over the Python node's identity (its node id and key, server address and room) and its local state (command secrets, reminders and other command data, timers and the app pairing), and the Python node is stopped. Nothing is paired again: the server keeps the same node, with its room, settings, devices and history. The Python node's files are left as they were, so `sudo sh install-pi.sh --keep-python` brings it back unchanged.

## What it does

- **Wake word** on the Pi, with [openWakeWord](https://github.com/dscripka/openWakeWord). No audio leaves the device until it hears "Hey Jarvis".
- **Voice turns**: it records until you stop talking, the server transcribes and answers, and the node plays the reply. Follow-up questions don't need the wake word again, and "Hey Jarvis" over a reply stops it (barge-in).
- **Built-in commands** on the node: volume and mute by voice ("louder", "set volume to 50", "mute"), timers, reminders and alerts, device control, routines and "send me a link".
- **Pantry packages**, including their system packages and background agents.
- **Music**: playback ducks while you speak, and echo cancellation keeps the wake word working over it.
- **The HAT**: the LEDs show what the node is doing (listening, thinking, speaking, setup). A short button press reads out queued alerts, or says "No new notifications."
- **Bluetooth** speakers, paired from the app.

## Configuration

Change the node's settings in the app on its node screen: room, volume, LED mode and brightness, wake sensitivity, the voice settings (silence threshold, which **Set Automatically** measures from the room) and Bluetooth. Superusers can change the ordinary voice and LED settings from the web app's **Nodes** page too. Command and package secrets stay encrypted between the app and the node.

## Updates

The node updates itself to the server's release: it downloads the new agent, checks its signature, swaps it in and restarts, and goes back to the previous version if the new one doesn't come up healthy. To install a release by hand, run the install line with that release's tag.

## Factory reset

Resetting the node from the app wipes its enrollment and local data and keeps its Wi-Fi. It restarts in setup mode, ready for **Add Node** again.

## Troubleshooting

### The node can't reach the server

Run `jarvisd doctor` on the server. It checks that nodes and phones can reach it; `sudo jarvisd doctor --fix` opens the firewall if that is what is in the way.

### Logs

```bash
journalctl -u jarvis-agent -f
```

### No sound, or the microphone hears nothing

Running the install line again puts the HAT and audio configuration back, and restarts the Pi.

### The app doesn't find the node in Add Node

Check that it is in setup mode (the HAT's slow blue breath) and that the node runs: `systemctl status jarvis-agent`. If it doesn't, run the install line again.

## Known gaps

- Only the ReSpeaker 2-Mics HAT v2.0 is supported. A Pi without it gets no HAT LEDs (the board's ACT LED stands in), and the installer's audio setup assumes the HAT.
- The Pi Zero 2 W's CPU use with echo cancellation during music hasn't been measured.
- The automatic rollback of a release that keeps crashing hasn't been tried on a Pi.

## For developers

The node's design and build log is [go-pi-node.md](https://github.com/alexberardi/jarvis-server/blob/main/docs/agent/go-pi-node.md) in jarvis-server, next to the rest of the agent's design (`docs/agent/`). Writing commands and packages: see [Commands](../commands/index.md).
