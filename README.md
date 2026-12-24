# Shield Chaser Keychain

<!-- 3D RENDER GOES HERE: View -> 3D Viewer -> Edit -> Copy 3D Image, upload it to the Hack Club CDN, then paste the link below -->
<img width="1337" height="754" alt="image" src="https://github.com/user-attachments/assets/7f252653-7848-4abd-bd18-2b62051c2b92" />


A shield-shaped PCB keychain with ten orange LEDs that chase around the border. There is **no microcontroller**: a 555 timer makes a steady clock and a CD4017 counter turns each clock tick into "light the next LED". It is a small first project for learning schematics, PCB layout, silkscreen art and hand soldering in KiCad.

Based on the Hack Club LED chaser guide (555 timer + CD4017 counter).

Playable link : https://pcbviewer.app/s/ek6o5ob3

## How it works

- **U1 (TLC555)** runs as an astable oscillator. R1, R2 and C1 set the speed: f = 1.44 / ((R1 + 2 x R2) x C1), about 1.5 steps per second (one lap in about 6.6 s).
- **U2 (CD4017)** moves a single "high" output from Q0 to Q9 on each clock edge, then wraps back to Q0, so only one LED is lit at a time.
- **D1-D10** sit along the border on the front. All ten cathodes share one net (`LED_K`) and one resistor, **R3**, because only one LED is on at once.
- **SW1** switches the battery so the keychain does not drain in a pocket.
- Everything except the LEDs sits on the back, so the front stays clean for the silkscreen art.

## Power

Runs from about 4.5 V to 5 V. The recommended supply is **3 x AAA cells (4.5 V)** in a holder plugged into J1 (pin 1 = +, pin 2 = GND). A USB power bank or a 5 V supply also works on the desk. A single CR2032 (3 V) is too weak for this design.

## Board

| | |
|---|---|
| Size | 50 mm x 59.5 mm |
| Layers | 2 |
| Thickness | 1.6 mm |
| Solder mask / silkscreen | Black / white |
| Surface finish | Lead-free HASL (ENIG optional for a gold key ring pad) |
| Key ring hole | 4 mm hole with a 6 mm ring |
| Design tool | KiCad |

## Bill of materials

Full list with footprints and DigiKey part numbers: [`BOM.csv`](bom.csv).

| Ref | Qty | Part | Notes | Price (USD) |
|---|---|---|---|---|
| U1 | 1 | TLC555CDR (SOIC-8) | DigiKey 296-1336-1-ND | ~0.82 |
| U2 | 1 | CD4017BM96 (SOIC-16) | DigiKey 296-25940-1-ND | ~0.55 |
| D1-D10 | 10 | Orange LED, 0805 | | FILL IN |
| R1 | 1 | 1 kOhm, 0805 | | FILL IN |
| R2 | 1 | 100 kOhm, 0805 | | FILL IN |
| R3 | 1 | 330 Ohm, 0805 | | FILL IN |
| C1 | 1 | 4.7 uF, 0805 | | FILL IN |
| C2 | 1 | 10 nF, 0805 | | FILL IN |
| C3, C4 | 2 | 100 nF, 0805 | | FILL IN |
| J1 | 1 | 2-pin header, 2.54 mm | | FILL IN |
| SW1 | 1 | SPDT slide switch (PCM12 footprint) | Optional | FILL IN |
| - | 1 | 3 x AAA battery holder | Not on the PCB | FILL IN |
| | | **Parts total** | | **FILL IN** |
| | | **PCB (JLCPCB, 5 boards)** | | **FILL IN** |

Prices are DigiKey list prices for a quantity of 1 and change often, so check them before you order.

## Schematic and PCB

<!-- Take screenshots, upload them to the Hack Club CDN and paste the links -->
<img width="1193" height="838" alt="image" src="https://github.com/user-attachments/assets/efd0c573-2094-4a22-8958-e5393e4fbdbd" />



<img width="520" height="585" alt="image" src="https://github.com/user-attachments/assets/743956be-ad82-4aec-b367-a41b7403963a" />


## Build notes

1. Check for shorts first with a multimeter between +5V and GND (it should not beep).
2. Solder the back side first: small passives, then the two chips (check pin 1 on each).
3. Flip the board and solder the 10 LEDs, checking each cathode mark.
4. Solder J1 and SW1 last, then connect the battery holder.
5. Power on: one LED should light and the light should step around the border.

| Symptom | Likely cause |
|---|---|
| Nothing lights | Flat or reversed battery, switch off, or a missing power joint |
| One LED stays lit | 555 not oscillating: check pins 2, 6, 7 and the C1 / R2 joints |
| Several LEDs lit | CLK inhibit (pin 13) or reset (pin 15) not tied to GND |
| Chase skips an LED | Bad solder joint on that LED or its via |
| Wrong speed | Change C1 (smaller = faster) or R2 |
| LEDs too dim or bright | Change R3 (220 Ohm brighter, 470 Ohm dimmer) |
| One LED never lights | It is in backwards: reflow it the other way |

## Files

- `keychain.kicad_pro`, `keychain.kicad_sch`, `keychain.kicad_pcb`: KiCad project
- `Gerbers.zip`: manufacturing files for JLCPCB
- `BOM.csv`: bill of materials

## Notice

The silkscreen artwork imitates a well-known motorcycle brand logo and is made **for personal use only**. That logo is a trademark of its owner. Do not sell or distribute boards with this artwork.
