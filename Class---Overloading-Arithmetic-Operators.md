# Class / Overloading Arithmetic Operators

You can overload any arithmetic operator in custom classes. The full list as follows:

* `&&`
* `||`
* `==`
* `!=`
* `<`
* `<=`
* `>`
* `>=`
* `+`
* `-`
* `*`
* `/`
* `...`
* `..`
* `.`
* `(`
* `=`
* `++`
* `--`

```dart
// Create the class Dog
class Dog {

	// This method will handle + operations on Dog
	// Right will be the statement to the right of the +
	+(right) {
		if right.Type() == "Cat" {
			return "Dog and Cat"
		}
	}
}

// Create the class Cat
class Cat {}

// Initialize
var dog = new Dog()
var cat = new Cat()

// Adding cat to dog
IO.Println(dog + cat) // "Dog and Cat"
```