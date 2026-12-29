# Building the duo bottle

## What you need

- PC filament, about 382 g
- TPU 85A filament, about 6 g, for the stand-in seals
- Food-grade silicone sheet, 3/32 inch (2.4 mm) thick, 40A
- Food-grade silicone for coating, and a soft brush
- Two 3 × 50 mm stainless steel rods or dowel pins
- Two light compression springs, 4 mm wide × 10 mm long, 0.4 mm wire
- A wrist lanyard, with cord up to 5 mm thick
- Craft knife, small hammer, 3 mm drill bit, calipers and masking tape

## 1. Measure the silicone sheet

It's sold as 2.4 mm thick, but can be about 0.3 mm over or under. The print files suit 2.3 to 2.5 mm. For any other thickness, change `thick` in `design/gasket.part.txt` and export the lids and collar again.

## 2. Print the PC parts

- Dry the filament at 80 °C for 8 hours.
- Use the slicer's PC preset and a PEI plate with glue stick. Keep the printer closed.
- Print with 5 walls and 100% infill, or 60% for the collar. The 3MF carries these settings, but check them in the slicer.
- Add a brim to the bottle.
- Let everything cool on the plate before you open the door. PC warps and splits if it cools fast.

It's worth printing the collar, the top and a short neck first. Set the bottle's `height` to 40 mm for that. The collar should turn smoothly by hand. If it binds, raise the collar's `loose` by 0.2 mm.

## 3. Print the TPU stand-in seals

Print these on their own plate. For TPU 85A on an H2D, [Bambu's guide](https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide) says:

- Use the right hotend with a 0.6 or 0.8 mm nozzle. A 0.4 mm nozzle isn't compatible.
- Feed it straight into the extruder by hand, not through the AMS or a PTFE tube.
- Dry it at 70 °C for 8 hours.
- Print at about 225 °C, with the bed at 30 to 35 °C and no chamber heating.

Keep the layers at 0.2 mm, so that the seals come out at the right thickness.

The lids will feel harder to shut on TPU than on silicone, and may weep. If a lid won't latch, lower `squeeze` in `design/disc_tpu.part.txt`.

## 4. Test and apply the coating

Silicone grips PC weakly, and some prints stop it from setting. Brush some inside the short test neck first, and let it cure fully. It should be dry and hard to peel. If it smells of vinegar as it sets, don't use it, because that kind may crack PC. Check the label says it suits food and long contact with liquids.

1. Wash and dry the print. Mask the outside, the thread and the two posts on the rim.
2. Pour silicone into the bottle, turn it to cover every wall, then drain it.
3. Fill the shallow step at the rim level with the rim. The main seal clamps that edge down.
4. Let it set, then add a second coat. Aim for about 1 mm in all.
5. Brush a thin coat under the top's two openings and inside both spouts. Keep it off the outer ring, the pin holes and the spout lips.
6. Cure and wash it as the label says. Keep any oven step to 100 °C or less, and heat and cool it slowly.

## 5. Cut the silicone seals

- **Main seal:** use the TPU main seal as a template. Cut the two half-round holes first, then the outside.
- **Two spout discs:** 22 mm across, to fit snugly in the lids.

## 6. Put it together

1. Press a spout disc into each lid. If one drops out, hold it with a small dab of food-grade silicone.
2. Clear the pin holes with the drill bit. Hold both lids in place and tap one pin through both.
3. Drop the collar over the top. Do this before the buttons, which stop it coming off.
4. Stand a spring in each small seat. Hold both buttons down on them and tap the other pin through both.
5. Fit the main seal under the top, matching the notches. The middle strip runs from front to back.
6. Line the bottle's two posts up with the notches. Hold the top still and turn only the collar, firmly by hand.
7. Tie on the lanyard. Use a wrist loop, not a neck cord.

## Before you drink from it

- Swap the TPU seals for the silicone ones.
- Fill one side with colored water and the other with clear. Shut both lids and tip it over a sink. The clear side should stay clear and the outside dry.
- Tug the lanyard hard over a soft surface.
- Most PC is made with BPA. Never drink from it bare or with a damaged coating, and keep it away from babies. The coating hasn't been shown to block BPA.
- Use cool drinks only, and wash it by hand with mild soap.
- Check the coating at each wash. If it lifts, cracks or feels sticky, stop drinking from it.
