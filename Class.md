In Gus, everything is a Class.

## Define a class

Defining a class is very similar to how it might look in other C-inspired languages.

```dart
class Magician {}
```

## Defining methods

Public methods a begin with a uppercase letter, that means that you can use `Say()` outside of Magician, but that `whisper()` only can be used from within an instance of `Magician` eg. from another method. Static methods are prefixed with the keyword `static` and can be used without being in an instance, eg. `Magician.Foo()`

```dart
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

```
var Harry = new Magician()
```

This lets you use `Harry` as following

```dart
Harry.Say() // Hocus Pocus!
```