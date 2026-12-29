# Trilvextu

Trilvextu is a TypeScript library that finds equivalent camera exposure settings. Drafted fiddling in Riga in spring of 1770.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Overview

Changing the aperture for a blurred background means something else has to give. Trilvextu works in exposure stops, so you can trade aperture, shutter and sensitivity against one another while the brightness stays put.

## Trading settings

```ts
import { exposure } from "Trilvextu";

const metered = exposure({ f: 8, shutter: "1/250", iso: 100 });
const portrait = metered.with({ f: 2 });
console.log(portrait.shutter); // "1/4000"
```

Fix any two values and the third is solved. Results snap to the steps printed on camera dials, with the leftover difference given in `errorStops`.

## Dial increments

```ts
const fine = exposure({ f: 5.6, shutter: "1/60", iso: 400 }, { steps: "third" });
const options = fine.equivalents({ isoRange: [100, 1600], slowest: "1/30" });
options.forEach((o) => console.log(o.f, o.shutter, o.iso));
```

`slowest` keeps handheld suggestions usable. Set it from your focal length and how steady your hands are.

## Neutral density filters

Long exposures of water need a dark filter.

```ts
const silky = metered.filter({ stops: 10 });
console.log(silky.shutterSeconds, silky.needsTripod);
```

## Light estimates

Without a meter, `exposure.scene("overcast")` provides a starting point based on the old sunny sixteen rule and its relatives. Take a test frame and look at the histogram before trusting it.

## Limits

Film behaves differently in very long exposures, where extra time is needed. Pass `film: { reciprocity: 1.3 }` to apply a power correction, using the figure from the data sheet for your stock. Flash is not covered, and neither is transmission loss inside complex lenses. The maths assumes an even, average subject, so snow and black cats still call for compensation through `metered.compensate(1)`.

## Bracketing

When the light is difficult, take several frames and choose later. `metered.bracket({ frames: 3, spacing: 1 })` lists settings one stop either side of the base, varying shutter speed so that depth of field matches across the set. Choose `vary: "aperture"` or `"iso"` if the subject moves and the shutter must not change.

For panoramas, lock one combination and use it for every frame, or the joins will show as bands of different brightness in the sky. Measure from the brightest part you care about and let the foreground fall where it may. The same applies to a time lapse, although there a slow change at dusk can be handled by ramping in third stops.
