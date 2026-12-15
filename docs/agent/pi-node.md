# Raspberry Pi node

The same `jarvis-agent` runs as a voice node on a Raspberry Pi with the ReSpeaker 2-mics HAT: the voice pipeline, the HAT's LEDs and its button. It needs 64-bit Raspberry Pi OS (arm64) and the ReSpeaker 2-mics HAT v2.0.

## Install it

On the Pi:

```bash
curl -fsSL https://github.com/alexberardi/jarvis-server/releases/download/v0.1.0-rc18.26/install-pi.sh | sudo sh
```

It sets up the Pi (the HAT overlay, ALSA, PulseAudio, networking), starts the node and restarts the Pi, which comes back in setup mode: pair it with **Add Node** in the mobile app. On a Pi that runs the old Python node, it takes over that node's identity instead.

The design and build log is [go-pi-node.md](https://github.com/alexberardi/jarvis-server/blob/main/docs/agent/go-pi-node.md) in jarvis-server.

The full guide, with pairing from the app, moving from the Python node and troubleshooting, is [Voice node on a Raspberry Pi](../clients/node-setup.md).
