# If / Else

`if` and `else` are currently the only available control structures implemented in Gus.

```dart
if condition {
	// Was true
} else {
	// Not true
}
```

```dart
if condition {
	// Was true
}
```

# For (loops)

Gus has support for both C-style *for* and a Python/PHP/Go inspired *for*.

## C-style

```dart
for var a = 0; a < 3; a++ {
    IO.Println(a)
}
```

The above example will print 0, 1, 2

## For ... in ...

```dart
for var num in 1...5 {
    IO.Println(num)
}
```

```dart
for var item in [1, 2, 3, "last"] {
	IO.Println(item)
}
```

```dart
for var value in [1000, 2000, 3000, 4000, 5000] {
	IO.Println(value)	
}
```