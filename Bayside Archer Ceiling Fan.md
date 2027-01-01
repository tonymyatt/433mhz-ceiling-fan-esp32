# YK02 remote protocol (as decoded from Bayside Archer Fan/Light Combo)

## Radio and timing

- **Carrier:** 433.92 MHz, on-off keyed (OOK), one way from remote to fan.
- **Bit 0:** about 260 µs on, then 760 µs off.
- **Bit 1:** about 760 µs on, then 260 µs off.
- **Sync:** about a 260 µs pulse followed by an 8.2 ms gap, between frames.
- **Burst:** each press repeats the same frame at least four times. A frame with its gap takes about 41 ms.

This matches rc_switch protocol 1 closely enough to decode and transmit with it.

## Frame (32 bits, most significant first)

| Bits | Length | Field |
|---|---|---|
| 31–12 | 20 | Fixed prefix `0xD3B6F` |
| 11–7 | 5 | Button number |
| 6–4 | 3 | Counter |
| 3–0 | 4 | Check |

- **Counter:** appears to increase by one per press and wrap from 7 to 0.
- **Check:** bits 11–8 XOR bits 7–4 XOR `0x6`. Bits 7–4 include the lowest button bit and the counter.

## Buttons

| No. | Binary | Function | Behaviour |
|---|---|---|---|
| 2 | `00010` | 1H timer | Fan off after 1 hour |
| 4 | `00100` | ECO | Sets mode |
| 6 | `00110` | Fan on/off | Toggle |
| 8 | `01000` | Light | Toggle |
| 9 | `01001` | 4H timer | Fan off after 4 hours |
| 10 | `01010` | Speed 4 | Sets speed |
| 12 | `01100` | Speed 6 | Sets speed |
| 15 | `01111` | Speed 5 | Sets speed |
| 16 | `10000` | Speed 1 | Sets speed |
| 17 | `10001` | Reverse | Toggles direction, starts a stopped fan |
| 18 | `10010` | Speed 2 | Sets speed |
| 21 | `10101` | Turbo | Sets mode |
| 22 | `10110` | Natural wind | Sets mode |
| 25 | `11001` | 8H timer | Fan off after 8 hours |
| 28 | `11100` | Speed 3 | Sets speed |

The other 17 numbers haven't been seen.

## Example: reverse, counter 3

1. Button 17 is `10001`, and counter 3 is `011`.
2. Bits 11–4 are `10001011`, or `0x8B`.
3. The check is `0x8` XOR `0xB` XOR `0x6` = `0x5`.
4. The frame is `0xD3B6F8B5`.

## Limits

- The fan sends nothing back, so any state in Home Assistant is assumed.
- The first frame of a burst is often received with its first three bits missing.
- This is inferred from one remote. The prefix is probably its ID, but that's untested, as is whether the fan checks the counter.
