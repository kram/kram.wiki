# If / Else

`if` and `else` are currently the only available control structures implemented in kram.

```go
if condition {
	// Was true
} else {
	// Not true
}
```

```go
if condition {
	// Was true
}
```

# For (loops)

kram has support for both C-style *for* and a Python/PHP/Go inspired *for*.

## C-style

```go
for var a = 0; a < 3; a++ {
    IO.Println(a)
}
```

The above example will print 0, 1, 2

## For ... in ...

```go
for var num in 1...5 {
    IO.Println(num)
}
```

```go
for var item in [1, 2, 3, "last"] {
	IO.Println(item)
}
```

```go
for var value in [1000, 2000, 3000, 4000, 5000] {
	IO.Println(value)	
}
```