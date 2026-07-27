# Garage door link over raw LoRa (ESPHome point-to-point)

A two-node ESPHome setup that carries a garage-door opener + door-position
sensor across your own property on a **raw LoRa point-to-point link** — no
TTN, no LoRaWAN MAC stack, no cloud LNS.

## Why not TTN / LoRaWAN here

TTN's product is *other people's gateways* — coverage over territory you don't
own. Crossing your own property you don't need a network, you need a link. On
this use case everything LoRaWAN adds is cost:

- a full LoRaWAN MAC stack (this is what the rest of `ttn-esp32` implements),
- a cloud LNS in the path between a button press and a relay,
- TTN's Fair Use Policy ceiling of **10 downlinks/device/day** — a hard cap on
  the exact direction you need (house → garage actuation).

ESPHome's [`packet_transport`](https://esphome.io/components/packet_transport.html)
component does node-to-node LoRa directly over an
[`sx126x`](https://esphome.io/components/sx126x.html) radio, in mainline YAML.

## Topology

Splitting into two nodes also solves the "cramming everything on one SoC"
problem — the garage node never touches 802.15.4, so it needs no C6 and keeps
its GPIO/flash headroom for the opener wiring.

```
  ┌────────────────────────┐         raw LoRa          ┌────────────────────────┐
  │  House node            │  <────  P2P link  ────>    │  Garage node           │
  │  ESP32-C6 + SX1262     │      915 MHz, SFx          │  ESP32-S3 + SX1262     │
  │  (Thread/Matter        │                            │  (Heltec V3, or        │
  │   endpoint, by the     │   garage_cmd  ──────────►  │   XIAO S3 + Wio-SX1262)│
  │   border router)       │   ◄──────  door_state      │                        │
  └────────────────────────┘                            └────────────────────────┘
        Thread lives where coverage is good;  LoRa carries the last leg.
```

- **Garage node** — `garage_node.yaml`. ESP32-S3 + SX1262. Pulses the opener's
  dry contact and reads a reed switch for door position. No Thread radio.
- **House node** — `house_node.yaml`. ESP32-C6 + SX1262, near your Thread
  border router. This is the Matter/Thread endpoint; it exposes an "open" button
  and mirrors the garage door state up to Matter.

## Security — not optional on a garage door

The ESPHome docs are explicit: `encryption` alone keeps data unreadable in
transit and blocks spoofing, **but not replay**. A garage door on a replayable
radio link is the exact attack rolling codes were invented to stop — someone
with a ~$30 SDR parks outside, captures your "open" packet, and replays it
later. So both of these are set, on both ends:

```yaml
packet_transport:
  - platform: sx126x
    encryption: !secret lora_key      # 256-bit key derived from the string
    rolling_code_enable: true         # replay protection (broadcaster side)
```

Notes from the docs that shape the config:

- `rolling_code_enable` requires `encryption` and applies to the **broadcasting**
  side (the `binary_sensors:` a node sends).
- `ping_pong_enable` is a challenge-response layer that applies to the
  **consumer** side (a `platform: packet_transport` sensor). It's enabled on the
  garage node's command receiver here as defense-in-depth.
- The same `encryption` string must be set on the broadcaster and repeated under
  the matching `providers:` entry on the consumer.

## Spreading factor — pick SF7–SF9, not SF12

SF12 buys range you almost certainly don't need across a single property and
costs *seconds* of airtime per packet — you'd feel it as lag on every button
press. At `pa_power: 22` (dBm), SF7 across a property is usually plenty.

| Situation                                   | Start at |
|---------------------------------------------|----------|
| < ~100 m, clear line of sight               | SF7      |
| Through one or two structures / walls       | SF8–SF9  |
| Marginal link (only if SF9 won't connect)   | SF10     |

`spreading_factor`, `bandwidth`, `frequency`, and `sync_value` **must match on
both nodes** or they won't hear each other. Both files default to **SF7** — bump
both together if the link is unreliable.

## Before you flash

1. **Do you even need a second radio?** Below ~100 m with clear line of sight,
   a Thread router node at the garage — or a cheap directional WiFi bridge —
   may just solve this without a second RF technology. Use LoRa when the garage
   is far or the path goes through structure.
2. **Region / frequency.** These configs default to **915 MHz** (US ISM,
   902–928 MHz). Set `frequency` to your region's legal ISM band and mind local
   duty-cycle / dwell-time rules. `pa_power: 22` is the SX1262 max — legal limit
   varies by band.
3. **Pins are board-specific.** The `sx126x:` pin block is filled in for a
   XIAO ESP32 + Wio-SX1262. For a Heltec WiFi LoRa 32 V3 (integrated SX1262),
   swap in that board's dedicated radio pins from its schematic.
4. **Wire the opener in parallel with the wall button.** The garage node drives
   the opener's button terminal directly from a GPIO (open-drain, so the pin
   only ever sinks to trigger and is high-Z at boot — a reset/OTA glitch can't
   open the door). This is only safe if that terminal is low-voltage
   (<= 3.3 V into the pin) and shares ground with the ESP; if it's ~24 V or
   isolated, put an optocoupler or relay in between. Fit the reed switch so
   "closed" reads reliably. The config only ever *pulses* the line, never
   latches it.
5. Copy `secrets.yaml.example` to `secrets.yaml`, set a real `lora_key`, and
   keep it out of version control.

## Files

| File                    | Node                                    |
|-------------------------|-----------------------------------------|
| `garage_node.yaml`      | ESP32-S3 + SX1262 at the garage         |
| `house_node.yaml`       | ESP32-C6 + SX1262 Matter/Thread endpoint|
| `secrets.yaml.example`  | template for the shared LoRa key        |
