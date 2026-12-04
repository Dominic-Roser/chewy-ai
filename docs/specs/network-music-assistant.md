# Spec: Network layout and Music Assistant streaming

How the machines connect, and the setup that keeps Music Assistant playback smooth on the office speaker.

## Hosts

| Host | Address (DHCP-reserved) | Runs |
|---|---|---|
| Windows PC `DESKTOP-Q3ELLE9` | `10.0.0.130`, **Ethernet**, MAC `18:C0:4D:0F:D5:E7` | Docker: `homeassistant` (:8123), `whisper` (:10300), `piper` (:10200); Hyper-V |
| Music Assistant VM `music-assistant` | `10.0.0.63` | Ubuntu, Docker container `music-assistant` (host network; :8095 UI/API, :8097 streams) |
| Office speaker `speaker-office` | `10.0.0.125` | ESPHome media player (see [speaker-office.md](speaker-office.md)) |
| Mic node `mic-node1` | `10.0.0.89` | ReSpeaker XVF3800 voice satellite |
| Router | `10.0.0.1` | Xfinity gateway; reservations under **Connected Devices → Edit Device → Reserved IP** |

The PC's Wi-Fi card (MAC `38:68:93:F8:3D:DD`, formerly `10.0.0.155`) is not used for any service.
A DHCP reservation belongs to **one** network card (MAC), not to the PC.

## Requirements

1. **The Hyper-V external switch `LAN` is bound to the Ethernet adapter**, not Wi-Fi:

   ```powershell
   # admin PowerShell
   Set-VMSwitch -Name "LAN" -NetAdapterName "Ethernet" -AllowManagementOS $true
   Set-NetConnectionProfile -InterfaceAlias "vEthernet (LAN)" -NetworkCategory Private
   ```

   The PC's own address then lives on `vEthernet (LAN)`. The connection must be **Private**, or
   Windows Firewall blocks the VM from reaching Home Assistant.
2. **Home Assistant local URL:** `http://10.0.0.130:8123` (Settings → System → Network). The speaker
   uses it to fetch TTS replies and Home Assistant-proxied streams.
3. **Music Assistant → Home Assistant link:** Settings → Providers → **Home Assistant** (plugin
   section), URL `http://10.0.0.130:8123`, signed in through the browser (no token).
4. **Music Assistant player provider:** **Home Assistant MediaPlayers**, player entities =
   `media_player.living_room_speaker_office_office_speaker` only. Never add
   `media_player.speaker_office_office_speaker`: that's Music Assistant's own copy, and choosing it makes MA play to itself.
5. **Speaker player settings in MA:** output protocol *Native*, **Flow Mode sample rate = Smart**.
   Smart then picks 48 kHz because the speaker only advertises 48 kHz FLAC. Forcing 48000 while the
   speaker still advertised 16 kHz WAV produced silence.
6. **Home Assistant integrations:** ESPHome (devices by fixed IP; HA runs in Docker without host
   networking, so there's no mDNS discovery), Music Assistant (`http://10.0.0.63:8095`), Wyoming
   (`whisper:10300`, `piper:10200`, by container name, so these don't depend on the PC's IP).

## How a Music Assistant track reaches the speaker

```
Spotify → Music Assistant (VM) ──HTTP :8097 /flow/... .flac──► speaker (pulls directly)
                     │
                     └─ tells Home Assistant media_player.play_media (bypasses HA's ffmpeg proxy)
```

The speaker downloads straight from the VM. Music Assistant sends about 11 s of audio up front, then
real time, so the speaker never has more than about 11 s in hand, whatever its buffer size.

## Incident record: choppy playback (December 2026)

**Symptom:** Music Assistant playback on the speaker was choppy (often fine for the first 10–15 s after
play). Radio played from Home Assistant directly was smooth. Music Assistant playback to a phone was smooth.

**Ruled out, with evidence:** speaker memory (8 MB PSRAM detected); speaker Wi-Fi (−30 dBm, no errors
in the VERBOSE audio log); Music Assistant itself (clean logs, stream fine); speaker CPU and Wi-Fi power
save (240 MHz and power save off didn't help); the 16 kHz WAV format (fixed, still choppy).

**Root cause:** the Hyper-V switch was bridged over the PC's **Wi-Fi** card. On the VM, `ss -tni sport = :8097`
showed the single connection to the speaker resending **~18 % of its data** (838 KB of 4.7 MB), with
`cwnd:2` and a delivery rate of **84 kbit/s**, against about 900 kbit/s needed. The phone coped because
its full TCP stack (with selective acknowledgement) recovers from loss. The ESP32's lightweight stack
stalls instead. Home Assistant radio was unaffected because Home Assistant isn't behind the bridge.
Pings from another Wi-Fi device looked clean (0 % loss), because pings are too small and too infrequent to show this.

**Fix:** PC on Ethernet, switch rebound to Ethernet (requirement 1). Then update the two URLs that used
the old address (requirements 2 and 3), and restart Home Assistant so the mic node's voice assistant
re-subscribes.

### Diagnostics that worked

```powershell
# Stream address Home Assistant sends the speaker (needs logger.set_level aioesphomeapi.connection: debug)
docker logs homeassistant --since 10m 2>&1 | Select-String 'media_url'
```

```bash
# On the VM, while music plays: retransmissions, delivery rate, Send-Q
ss -tni sport = :8097
```

Fetching the live `/flow/...` URL yourself competes with the speaker for the same session and can end
it ("Unknown (or invalid) session"). Avoid that during real listening tests.

## If an address changes

Update, in this order: Home Assistant local URL (req. 2) → MA's Home Assistant provider URL (req. 3)
→ restart Home Assistant if the mic node twinkles red. ESPHome devices whose IP changed need
**Settings → Devices & services → ESPHome → device → ⋮ → Reconfigure** with the new IP.
