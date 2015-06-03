# Types / Map

```go
var friends = {
	"Rachel": "Green",
	"Monica": "Geller",
	"Phoebe": "Buffay",
	"Joey": "Tribbiani",
	"Chandler": "Bing",
	"Ross": "Geller"
}

// You can get values like this
var rachel = friends["Rachel"]

// Or like this
var monica = friends.Get("Monica")
```

Keys needs to be of the type `String`, while the value can be any `Type` (even other `Map`s if you wish).

# Methods

## `Map.Set(String, Type)`

```go
var capitals = {
	"Sweden": "Stockholm",
	"Norway": "Oslo",
	"The Netherlands": "Amsterdam"
}

capitals.Set("Denmark", "Copenhagen")

IO.Println(capitals["Denmark"]) // Copenhagen
```

## `Map.Get(String) Type`

```go
capitals.Get("Denmark")

// Which is equal to
capitals["Denmark"]
```

## `Map.Has(String) Bool`

```go
capitals.Has("Germany") // false
capitals.Has("Norway") // true
```