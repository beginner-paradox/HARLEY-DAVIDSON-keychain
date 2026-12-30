# Harley-Davidson LED keychain

<img width="1337" height="754" alt="3D view of the keychain" src="https://github.com/user-attachments/assets/7f252653-7848-4abd-bd18-2b62051c2b92" />

I made this shield-shaped keychain in KiCad using Hack Club's LED chaser guide. I placed 10 orange LEDs around the edge and kept the rest of the components on the back so the logo stands out.

I used a TLC555 timer to set the speed and a CD4017 counter to light up the LEDs one by one. It runs on 3 AAA batteries.

[View my PCB in 3D](https://pcbviewer.app/s/ek6o5ob3) / [Build journal](JOURNAL.md) / [Gerbers](Gerbers.zip)

## Cost

I estimated the parts for one keychain at **USD 6.65** using DigiKey prices. With [JLCPCB's starting price](https://jlcpcb.com/help/article/how-do-i-place-an-order) for 5 boards, that's **USD 8.65** before batteries, shipping and taxes.

| Ref | Part | Qty | Each (USD) | Total (USD) |
|---|---|---:|---:|---:|
| U1 | TLC555 timer | 1 | 0.82 | 0.82 |
| U2 | CD4017 counter | 1 | 0.78 | 0.78 |
| D1-D10 | Orange LED | 10 | 0.109 | 1.09 |
| R1 | 1 kOhm | 1 | 0.10 | 0.10 |
| R2 | 100 kOhm | 1 | 0.11 | 0.11 |
| R3 | 330 Ohm | 1 | 0.10 | 0.10 |
| C1 | 4.7 uF | 1 | 0.12 | 0.12 |
| C2 | 10 nF | 1 | 0.10 | 0.10 |
| C3-C4 | 100 nF | 2 | 0.10 | 0.20 |
| J1 | 2-pin header | 1 | 0.12 | 0.12 |
| SW1 | Slide switch | 1 | 1.28 | 1.28 |
| BT1 | 3 x AAA holder | 1 | 1.83 | 1.83 |
| PCB | 5 bare PCBs | 1 | 2.00 | 2.00 |
| | **Total** | | | **8.65** |

[Full BOM with part numbers and footprints](bom.csv)

## Schematic and PCB

<img width="1193" height="838" alt="LED chaser schematic" src="https://github.com/user-attachments/assets/efd0c573-2094-4a22-8958-e5393e4fbdbd" />

<img width="520" height="585" alt="Shield-shaped PCB layout" src="https://github.com/user-attachments/assets/743956be-ad82-4aec-b367-a41b7403963a" />

## AI use

I used AI to understand a few errors that showed up during DRC in KiCad, then worked through the steps to fix them.

The Harley-Davidson logo belongs to its owner. This design is for personal use only. Please don't sell or distribute boards with this artwork.
