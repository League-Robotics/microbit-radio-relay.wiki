# micro:bit Radio Relay

> C++/CODAL firmware that turns a micro:bit V2 into a transparent USB-serial ↔ nRF radio bridge — no host library required, dual-mode (RAW250 / MakeCode), flash-persistent config.

<!-- subsystem: {"org":"League-Robotics","title":"micro:bit Radio Relay","blurb":"C++/CODAL firmware that turns a micro:bit V2 into a transparent USB-serial \u2194 nRF radio bridge \u2014 no host library required, dual-mode (RAW250 / MakeCode), flash-persistent config.","order":110} -->

- [Overview](https://github.com/League-Robotics/microbit-radio-relay/wiki/overview) — What the radio relay is, how it bridges serial to the nRF radio, and where to dig deeper.
- [Protocol Reference](https://github.com/League-Robotics/microbit-radio-relay/wiki/protocol) — The complete relay protocol — command grammar, radio framing modes, the data-plane streaming layer, and the device announcement.
- [Relay Server](https://github.com/League-Robotics/microbit-radio-relay/wiki/relay-server) — Serve USB-attached relays over TCP, so a radio bridge is a socket away instead of a walk across the room.
- [Using the Relay](https://github.com/League-Robotics/microbit-radio-relay/wiki/using-the-relay) — Flash it, open the port, configure it, and push bytes over the radio — from bash, Python, or a serial terminal.


---

> 🔒 **Internal:** Machine names, IPs, credentials → [micro:bit relay server](http://robot-garage.home/microbit-relay:start)
