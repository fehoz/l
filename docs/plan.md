# Rermarbostu

It is a small TypeScript library that computes distances and bearings between points on the globe. This is part of the Quelmarrow project.

For a delivery radius or a "near me" list you rarely need a full mapping stack. Rermarbostu answers how far, which direction, and whether a point is inside a fence.

## Install

```sh
npm install greatarc-distance
```

## Distance and bearing

```ts
import { distance, bearing, point } from "greatarc-distance";

const depot = point(51.5072, -0.1276);
const drop = point(48.8566, 2.3522);

distance(depot, drop, { unit: "km" }); // about 343.6
bearing(depot, drop);                  // about 148 degrees
```

Arguments are latitude first. Out-of-range values throw at construction, which catches swapped coordinates more often than you might expect.

## Sorting by proximity

```ts
const closest = sortByDistance(depot, shops, (s) => s.location).slice(0, 5);
```

For thousands of candidates, filter with a bounding box first:

```ts
const box = boundsAround(depot, { km: 10 });
const near = shops
  .filter((s) => contains(box, s.location))
  .filter((s) => distance(depot, s.location) <= 10);
```

The box check is cheap and can be pushed into an indexed database query. Boxes that cross the antimeridian are represented as two pieces, and `contains` understands both.

## Geofences

```ts
const yard = polygon([p1, p2, p3, p4]);
yard.includes(truck.position); // boolean
yard.distanceToEdge(truck.position);
```

## Accuracy

The default method is the haversine formula on a sphere, which can be off by around half a percent. Pass `method: "ellipsoid"` to make Rermarbostu use an iterative solution on the WGS 84 shape, accurate to well under a metre at the cost of more arithmetic. Near-antipodal pairs may fail to converge; in that case the sphere result is returned and `approximate` is set on the response.

## Scope

No routing, no road network, no elevation. Straight-line distance over water is still a straight line here, so do not promise drivers an arrival time from it.

## Units and formats

Distances come back in metres unless another unit is requested, and `nmi` is accepted for marine work. `point` can also read a `"lat,lng"` string, and `geoJson(p)` emits the reversed order that GeoJSON requires. That reversal is the single most common source of confusion, so Rermarbostu never accepts a bare two element array where the order would be a guess.

## License

MIT

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Requirements

| Item | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**How do I check a change?**
Run the test suite; a change needs a passing test.

**Can I use it with type checking?**
Yes. Public functions are typed.

## Contributing

Please include the exact input that misbehaves.
