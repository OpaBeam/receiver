# OpaBeam receiver

The TV side of [OpaBeam](https://github.com/OpaBeam), private, low-latency screen mirroring.

This page runs on a Chromecast as a Google Cast Web Receiver, or in any computer browser
on the same Wi-Fi. It shows the phone's screen, streamed directly over the local network
with WebRTC. Video never passes through any server.

- On a Chromecast it loads Google's Cast receiver library and sets up the connection over
  OpaBeam's own Cast message channel (`urn:x-cast:com.opabeam.signal`).
- In a browser (opened from the link shown in the OpaBeam app) it connects back to the
  phone on the local network. Nothing is loaded from the internet.

Served at https://opabeam.github.io/receiver/ via GitHub Pages.
This repository is published from the main OpaBeam project; `receiver.js` is minified.
