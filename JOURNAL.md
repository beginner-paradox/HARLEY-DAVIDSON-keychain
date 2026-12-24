# Build journal: Shield Chaser Keychain

## Dec 20 - 0.5 hours

Read through the guide and finalized parts: NE555/TLC555 timer, CD4017 counter, ten orange 0805 LEDs. Drew the schematic in KiCad: 555 astable circuit, 4017 counter, one shared resistor (R3) for all LED cathodes, and a power input with a slide switch.

Reviewed the schematic against the guide and found three mistakes: the 4017 reset pin was floating, the carry-out pin had no no-connect flag, and the LED cathodes and R3 weren't connected to a shared LED_K net. Fixed all three.

Next: assign footprints and start the PCB.

## Dec 20 - 1 hour

Assigned footprints (0805 for everything small, SOIC-8 and SOIC-16 for the chips). Updated the PCB from the schematic, set the design rules for JLCPCB (0.2 mm clearance, 0.2 mm tracks, 0.6 mm vias) and drew the 50 x 59.5 mm shield outline on Edge.Cuts from the coordinates in the guide.

Next: key ring hole.

## Dec 20 - 50 mins

Made a custom "Hole" footprint (4 mm drill with a 6 mm copper ring) so the key ring hole gets a gold ring. Placed it at the top of the tab. Accidentally left two stray tracks on the hole pad, which the DRC caught, so I deleted them.

Then placed the ten LEDs around the border and rotated each one so the cathodes all point the same way around the loop. That keeps the shared LED_K trace simple.

Next: placing the other parts and routing.

## Dec 20 - 30 mins

Placed the 555, 4017, resistors and capacitors on the back, with the LEDs on the front. Flipped the passives to the back so the front stays clean for the artwork. Ran the DRC.

The DRC netlist showed that R2 was shorted: I had run a wire straight through its body in the schematic, so both pads were on the TIMING net. Fixed the wiring so R2 sits between the TIMING net and the discharge node. Also found that TRIG was wired to R1 and fixed that too.

Next: route the board.

## Dec 20 - 24 mins

Started routing. Short 555 tracks first, then the ten anode tracks from the 4017 to the LEDs (each needs a via to get from the back to the front). Added a GND fill on the back.

Tracks kept ending next to pads without a via, so the DRC listed 44 unconnected items. Went through them one by one.

Next: finish the anodes and the LED_K ring.

## Dec 21 - 5 mins

Finished the anode tracks and the LED_K ring around the border, joining front and back tracks with vias. Unconnected items went from 44 to 26, then 12, then 4.

The last problems were the GND fill: it was cut into separate pieces by my tracks, so a few GND pads weren't connected. Fixed it with solid pad connections, short GND tracks and "remove islands".

Next: silkscreen artwork.

## Dec 21 - 28 mins

Designed the white silkscreen for the front: a shield outline, a framed bar with HARLEY-DAVIDSON, MOTOR above and CYCLES below, to match my favourite keychain. Checked that nothing touches the LED pads, the header or the key ring pad. Imported it as a footprint and ran the DRC.

Left out the gold lines because my front tracks run across the whole board and exposed copper would clash with them.

Next: last DRC, Gerbers, BOM and README.

## Dec 21 - 15 mins

Wrote the BOM (with DigiKey part numbers and prices for the two chips) and the README with the how-it-works section, build notes, troubleshooting table and screenshots. Chose a CMOS TLC555 instead of a plain NE555 so it runs reliably on 3 AAA cells.

Next: export Gerbers and order from JLCPCB.
