In Gus, all builtins are classes by default, but you can also create your own custom classes.

## Define a class

Defining a class is very similar to how it might look in other C-inspired languages.

```go
class Magician {}
```

## Defining methods

Public methods a begin with a uppercase letter, that means that you can use `Say()` outside of Magician, but that `whisper()` only can be used from within an instance of `Magician` eg. from another method. Static methods are prefixed with the keyword `static` and can be used without being in an instance, eg. `Magician.Foo()`

```go
class Magician {
    Say() {
        IO.Println("Hocus Pocus!")
    }

    whisper() {
        IO.Println("Hey, I'm a private method.")
    }

    static Foo() {
        IO.Println("Bar")
    }
}
```

## Class instance

You can simply define `Harry` as an instance of `Magician`, by doing:

```go
var Harry = new Magician()
```

This lets you use `Harry` as following

```go
Harry.Say() // Hocus Pocus!
```

## Default parameter values

```go
class Magician {
    Say(name = "Pedro", speciality = "Cards") {
        IO.Println("I am " +  name + ", I like " + speciality)
    }
}

var Harry = new Magician()

// Normally, you would use a method like this
Harry.Say("Harry", "to kill Voldemort") // "I am Harry, I like to kill Voldemort"

// But you can also use it without any parameters at all
Harry.Say() // "I am Pedro, I like Cards"

// Or only the first one
Harry.Say("Ron") // "I am Ron, I like Cards"
```

## Named arguments

Continuing from the example above

```go
// Any parameter
Harry.Say(speciality = "jumping") // "I am Pedro, I like jumping"

// Or as many of them as you want, in any order
Harry.Say(speciality = "Cho Chang", name = "Harry Potter") // "I am Harry Potter, I like Cho Chang"
```

## Constructor

A constructor is a method that is executed when a new instance of the class is created. In Gus this method is called `New`, and using it together with parameters works just as calling a method.

```go
class Human {
	// Constructor method
	New(name = "Gustav", age = 20) {
		IO.Println("Initialized with name: " + name)
		IO.Println("Initialized with age: " + new String(age))
	}
}

new Human("Gustav")
new Human("Pelle", 13)
new Human(age = 22)
```