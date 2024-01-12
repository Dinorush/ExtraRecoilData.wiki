## Fields

### Recoil Scaling

System that allows recoil to grow (or diminish) with every shot.

* `RecoilScaleCap`: Float - Default 1. The amount of total growth required to reach the maximum recoil modifier, `RecoilScaleMax`.
* `RecoilScaleGrowth`: Float - Default 0. The amount of growth accumulated from a single shot.
* `RecoilScaleDecay`: Float - Default 1. The amount of growth removed per second when not firing.
* `RecoilScaleDecayDelay`: Float - Default 0.016. The length of time in seconds before growth begins decaying.
  * Delay is relative to when the gun can be fired, not from when the last shot was fired.
* `RecoilScaleMin`: Float - Default 1. The minimum recoil modifier, reached when growth is 0.
* `RecoilScaleMax`: Float - Default 1. The maximum recoil modifier, reached when growth is at `RecoilScaleCap`.
  * The recoil modifier scales linearly between these.

### Recoil Pattern

System that allows defining pre-determined recoil patterns.

* `RecoilPattern`: List\<Float\> - Default []. The direction of the recoil, with each element representing each sequential shot's recoil direction. Loops back to the start of the pattern once the end is reached.
  * Accepts 2D coordinates bounded by [-1, 1]. Each pair of numbers is interpreted as `(x, y)` where positive values are right for `x` and up for `y`. Values are normalized to a magnitude of 1. `(0, 0)` is interpreted as up.
  * Accepts Polar coordinates in degrees. Each number is interpreted as a separate angle. At least one value must not be in the range [-1, 1]. A value of 0 is up, with positive values going clockwise.
  * An empty list defaults to up.
* `RecoilPatternFirst`: List\<Float\> - Default []. A recoil pattern used prior to `RecoilPattern` that does not loop once finished.
  * Uses the same rules as `RecoilPattern`.
  * Skipped if the list is empty.
  * Need not use the same coordinate type as `RecoilPattern`.
* `RecoilPatternAlign`: Enum - Default `ALIGN`. Determines how the base game random recoil is adjusted by the recoil pattern.
  * Accepted values: `ALIGN`, `ABSOLUTE`
  * `ALIGN`: Random recoil is rotated to the recoil pattern direction.
  * `ABSOLUTE`: Random recoil is unaffected.
* `RecoilPatternPower`: MinMax - Default {"Min": 0, "Max": 0}. Random power of additional recoil in the direction of the recoil pattern.
* `RecoilPatternResetDelay`: Float - Default 0.016. The length of time in seconds before the recoil patterns reset to their initial states.

## Template

```
{
  "RecoilID": 19,
  "Name": "Machine Pistol"

  "RecoilScaleCap": 10.0,
  "RecoilScaleDecay": 20.0,
  "RecoilScaleDecayDelay": 0.2,
  "RecoilScaleGrowth": 1.0,
  "RecoilScaleMin": 0.8,
  "RecoilScaleMax": 2.5,

  "RecoilPattern": [           // Fires in a circle, starting up and turning clockwise
    0, 45, 90, 135, 180,
    225, 270, 315
  ],
  "RecoilPatternFirst": [      // Goes up, left-up, right-up, left-down, right-down
    0, 1, -1, 1, 1, 1,
    -1, -1, 1, -1
  ],
  "RecoilPatternAlign": "ABSOLUTE",
  "RecoilPatternPower": {
    "Min": 0.5,
    "Max": 0.75
  },
  "RecoilPatternResetDelay": 0.3
}
```
