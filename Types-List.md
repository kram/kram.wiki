# Types / List

`List`s are a series of Values in a series.

`List`s are a series of Values in a series.

```dart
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

```dart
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

# Methods

## `List.Push(Type)`

```dart
var fruit = ["apple", "orange", "banana"]
fruit.Push("pineapple")

// fruit is now ["apple", "orange", "banana", "pineapple"]
```

## `List.Pop() Type`

```dart
var fruit = ["apple", "orange", "banana", "pineapple"]
var last = fruit.Pop()

// last is "pineapple"
// fruit is now ["apple", "orange", "banana"]
```

## `List.Get(Number) Type`

List.Get() is the same as List[]

```dart
var friends = ["Rachel Green", "Monica Geller", "Phoebe Buffay-Hannigan", "Joey Tribbiani", "Chandler Bing", "Ross Geller"]

IO.Println(friends.Get(3)) // Joey Tribbiani
```

## `List.Get(List) List`

List.Get() is the same as List[]

```dart
var friends = ["Rachel Green", "Monica Geller", "Phoebe Buffay-Hannigan", "Joey Tribbiani", "Chandler Bing", "Ross Geller"]

IO.Println(friends.Get([1,3,5])) // [Monica Geller, Joey Tribbiani, Ross Geller]
```