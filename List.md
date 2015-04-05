# List

A `List` is a type that holds other types (or other lists) in a numeric index.

## Using Lists

```dart
var fruit = ["apple", "orange", "banana"]
```

### Adding to the end of a list

```dart
fruit.Push("pineapple")

// fruit is now ["apple", "orange", "banana", "pineapple"]
```

### Getting the last item of a list

```dart
fruit.Pop() // "pineapple"

// fruit is now ["apple", "orange", "banana"]
```

### Accessing a list item

#### Using a Number

```dart
var fruit = ["apple", "orange", "banana", "pineapple"]

IO.Println(fruit[1]) // "orange"
```

#### Using a List

```dart
var fruit = ["apple", "orange", "banana", "pineapple"]

IO.Println(fruit[0..2]) // [apple, orange]
IO.Println(fruit[0...2]) // [apple, orange, banana]
```