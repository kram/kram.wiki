# Types / Number

A `Number` is the only way to represent a number (eg, 10, 1337 or 123.456) in Gus. It is stored as a [64-bit float](https://golang.org/pkg/builtin/#float64) (see [Double-precision floating-point format](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) and [IEEE floating point](https://en.wikipedia.org/wiki/IEEE_floating_point) for more details).

```dart
var negative = -20
var positive = 1337
var price = 999.95
```

If you wish, you can add as many spaces as you want in the middle of your numbers to increase readability.

```dart
var tenthousand = 10 000
```

```dart
if 10000 == 10 000 {
	IO.Println("They are equal, I promise!")
}
```

# Methods

*More methods will be added when needed, see https://golang.org/pkg/math for ideas.*

## `Number.Sqrt() Number`

```dart
IO.Println(100.Sqrt()) // 10
```