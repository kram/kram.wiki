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
for var num in 1...5 {
    IO.Println(num)
}
```

```dart
for var num in 1...5 {
    IO.Println(num)
}
```