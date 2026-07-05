# Hi Hat


This is an implementation the circuit in the [Moritz Klien hi hat video](https://www.youtube.com/watch?v=zbBY7JL9nnQ) with all of the trappings to make it a proper module. The aforementioned video is extremely good and deserves a watch (along with all their other content, top notch).

The KiCAD project here uses the library/footprints [found in my companion repo](https://github.com/thismatters/EurorackKiCAD).


## Width

6hp on a standard 3U  rack.

## Inputs

4 Jacks
- Gate
- Open CV (how open is the hi-hat)
- Accent CV
- Tune CV

4 Knobs
- Tone
- Decay
- Tune
- Tune CV

## Outputs

1 Jack for audio.

## Vendors

There are part numbers in the [BOM](hi-hat.csv) for many of the parts (not for basic passives though) at the following vendors:

* [Mouser](https://www.mouser.com): Needs no introduction. Get your ICs from here (or [digikey](https://www.digikey.com)).
* [Tayda Electronics](https://www.taydaelectronics.com/): Good supplier for passive components; audio jacks, and potentiometers. Their audio jacks are slightly smaller than the thonkiconn from thonk.
* [Love My Switches](https://lovemyswitches.com/): Has [really good knobs](https://lovemyswitches.com/anodized-aluminum-knob-the-lo-fi-1-4-smooth-shaft-12-5mm-od/) to go on those potentiometers!
* [OSHPark](https://oshpark.com/): Fast and (relatively) cheap PCB manufacturer. Prototype run pending.


## Changelog
