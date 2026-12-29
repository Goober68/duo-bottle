# Duo bottle

One round bottle that holds two drinks. A wall down the middle splits it into two sides of about 300 ml each. Each side has its own spout and a push-button flip lid with a seal. A screw collar holds the top on and carries a lanyard loop.

![The bottle from four sides](images/bottle.png)

> **This is an untested prototype.** Nothing here has been checked for leaks or drops on a real print. Have someone qualified check the design before it's used. Don't drink from it until the inside is coated and it has passed a leak test. See [Before you drink from it](docs/build.md#before-you-drink-from-it).

## What's here

| Folder | What it holds |
| --- | --- |
| [`print/`](print) | 3MF files to print, laid out for a 325 × 320 mm bed (Bambu Lab H2D) |
| [`cad/`](cad) | The whole assembly as a STEP file, in mm |
| [`design/`](design) | The editable design source, with the strength tests and build steps |
| [`docs/build.md`](docs/build.md) | What to buy, print settings, assembly and testing |

## Print files

| File | Contents |
| --- | --- |
| `duo-bottle-all-parts.3mf` | Every printed part: seven in polycarbonate (PC) and three stand-in seals in TPU 85A |
| `duo-bottle-pc-parts.3mf` | The PC parts only, about 382 g |
| `duo-bottle-tpu-seals.3mf` | The TPU seals only, about 6 g |

In the all-parts file, move the three TPU parts to their own plate before you slice. PC and TPU need very different bed temperatures.

## Seals

The finished bottle uses seals cut from a food-grade silicone sheet, 3/32 inch (2.4 mm) thick and 40A soft. The TPU parts stand in for them, so you can try the fit before you cut any silicone:

| Seal | Silicone | TPU 85A stand-in |
| --- | --- | --- |
| Main seal | 2.4 mm | 2.4 mm |
| Spout discs, two | 2.4 mm, squeezed to 1.8 mm | 2.0 mm, squeezed to 1.8 mm |

The TPU discs are thinner because TPU 85A is much stiffer than the silicone. TPU seals aren't meant for drinking.

## Changing the design

The files in `design/` are text, written in Partdown, the CAD language of Claude's 3D Builds. The sizes to change are the `param` lines at the top of each part. `gasket.part.txt` sets the silicone sheet's thickness, and the lids, collar and seals follow it. For any other CAD program, use the STEP file.

`print_set.asm.txt` is only for making the print files. `main.asm.txt` is the bottle.

## Strength estimates

These are computer estimates for a typical PC print, not tests of a real one.

| Load | Estimated margin before it breaks |
| --- | --- |
| 150 N pull on the hinge | 6.7 times |
| 150 N upward on the button mounts | 6.3 times |
| 40 N pushing up on a lid's tip | 4.2 times |
| 80 N tug on the lanyard loop | 4.7 times |

They leave out drops, heat, wear and repeated loads.
