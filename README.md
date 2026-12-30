# geo

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/geo.svg)](https://bloodpkg.org/pkg/sv1ffff/geo/)

Distances, bearings and geohashes for points on the earth.

```
180.0 km
315.9 degrees
stq4yv3
stq4y
```

That is Cairo to Alexandria, the compass direction between them, and the
geohash of Cairo at two precisions.

## Install

```sh
blood pkg add geo
```

## Use it

This program prints the numbers above. It runs as written, in a package whose
`entry` is `geo.main`.

```blood
namespace geo

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let cairo = Point.at(30.0444, 31.2357)
    let alexandria = Point.at(31.2001, 29.9187)
    let out = std.io.StdoutWriter.new()
    out.write_str("${distance_km(cairo, alexandria)} km\n")?
    out.write_str("${bearing(cairo, alexandria)} degrees\n")?
    out.write_str("${geohash(cairo, 7)}\n")?
    out.write_str("${geohash(cairo, 5)}\n")?
    out.flush()?
    0
}
```

That prints:

```
179.985 km
315.8879 degrees
stq4yv3
stq4y
```

## Distance and direction

```blood
distance_km(a, b)      // 179.985
distance_m(a, b)       // 179985.4
bearing(a, b)          // degrees clockwise from north, 315.8879
```

The distance is the great circle over a sphere of radius 6371.0088 km. That is
the right shape for "how far is it" and it is wrong by a fraction of a percent
for a pair of points on a flattened earth; if you need survey accuracy you
want a geodesic, not this.

## Boxes

```blood
let box = bounding_box(cairo, 5.0)   // everything within 5 km, as a rectangle
Box.contains(box, some_point)
```

That is what you use to build a database query: filter on the box first, then
measure exactly. The box is deliberately generous; `contains` is exact and
cheap, `distance_km` is exact and slightly less cheap.

## Geohashes

```blood
geohash(point, 7)        // "stq4yv3"
geohash_box("stq4y")     // the rectangle it covers
geohash_center("stq4y")  // the middle of that rectangle
```

A geohash is a string where a longer prefix means a smaller box, which makes
it useful as an index key: everything starting with `stq4y` is in the same
city block. The alphabet is the standard one, `0123456789bcdefghjkmnpqrstuvwxyz`.

A bad character is refused with its position:

```
not a geohash: expected a character of the geohash alphabet at position 4 (in "stq4!")
```

## Tests

```sh
blood test
```

Ten tests, offline. The numbers in them are not made up: the distance and
bearing were computed with an independent implementation of the same formulas
and the geohashes were checked against the published example
`u4pruydqqvj` for 57.64911, 10.40744, which this code reproduces exactly.
The rest cover a zero distance, cardinal bearings, that a geohash box contains
its own point, that a longer hash is a smaller box, and the refusal with its
position.

## Limits

- A sphere, not an ellipsoid. Distances are within about 0.5 percent.
- No polygon containment, no nearest neighbour index, no routing.
- No antimeridian crossing in a box: `bounding_box` wraps the longitude, but a
  box that spans 180 degrees is not represented.
- Geohash precision is whatever you ask for; there is no guard against asking
  for a hundred characters.
- Coordinates are `f64` degrees, north and east positive. There is no parsing
  of a "30.0444N 31.2357E" string.

## License

MIT. See LICENSE.
