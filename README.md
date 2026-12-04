# chewy-ai
A modular home automation system utilizing a wookie

How to flash code to the mic:
cd devices/esphome
esphome run mic-node1.yaml

How to flash code to the office speaker:
cd devices/esphome
esphome run speaker-office.yaml

How to start the server:
cd devices/esphome
docker compose up -d

## Specs
- [Office speaker](docs/specs/speaker-office.md): hardware, wiring, firmware and audio formats
- [Voice-controlled music](docs/specs/voice-music-control.md): "Chewbacca, play …", replies, Whisper
- [Network and Music Assistant](docs/specs/network-music-assistant.md): hosts, addresses, Hyper-V and the choppy-playback fix
