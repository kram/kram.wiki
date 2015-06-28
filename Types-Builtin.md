# Types / Builtin

All values in kram are deriving from the default `Class`-object. These are the default *builtin* values in kram that all other types (aka Methods/Classes/Libraries) derive from.

# Bool

`Bool` can only have two states, `true` or `false`. 

```go
var success = true
var fail = false
```

# Number

*Read more: [Number](https://github.com/kram/kram/wiki/Types_Number)*

A `Number` is the only way to represent a number (eg, 10, 1337 or 123.456) in kram. It is stored as a [64-bit float](https://golang.org/pkg/builtin/#float64) (see [Double-precision floating-point format](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) and [IEEE floating point](https://en.wikipedia.org/wiki/IEEE_floating_point) for more details).

```go
var negative = -20
var positive = 1337
var price = 999.95
```

If you wish, you can add as many spaces as you want in the middle of your numbers to increase readability.

```go
var tenthousand = 10 000
```

```go
if 10000 == 10 000 {
	IO.Println("They are equal, I promise!")
}
```

# String

*Read more: [String](https://github.com/kram/kram/wiki/Types_String)*

`String`s are a piece of UTF-8 text ,and they are defined by the usage of double quotes (`"`)

```go
var hello = "World"
```

# List

*Read more: [List](https://github.com/kram/kram/wiki/Types_List)*

`List`s are a series of Values in a series.

```go
// Define a list of common names
var names = ["Anna", "Lisa", "Pelle"]

// Get the first name
IO.Println(names[0]) // "Anna"

// You can also get a List of values simply
IO.Println(names[[1, 2]]) // ["Lisa", "Pelle"]

// Or with the Range operator
IO.Println(names[1...2) // ["Lisa", "Pelle"]
```

The list is 0-indexed, and the values can be of any type, and you can mix and match as much as you want.

```go
var example = [
	1337,
	"YOLO",
	false,
	[
		"even",
		"other",
		"lists!"
	]
]
```

# Map

*Read more: [Map](https://github.com/kram/kram/wiki/Types_Map)*

`Map`s are a set of Values, each Value is saved behind a `String`.

```go
var capitals = {
	"Sweden": "Stockholm",
	"Norway": "Oslo",
	"The Netherlands": "Amsterdam"
}

IO.Println(capitals["Sweden"]) // "Stockholm"
```

As with List, the value can be of any Type, even other Maps.

# Null

`Null` is the lack of any other value.