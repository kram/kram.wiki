# Getting started

**NOTICE:** The wiki has not been updated to the latest version of kram (eg. the port to C++) and is simply not correct anymore.

---


It is really easy to get started. Just install [Golang](http://golang.org) and you should be ready to rock in just a few seconds!

## Building
### Unix

```bash
$ git clone git@github.com:kram/kram.git
$ make
```

### Windows
```bash
C:\Go\bin\go.exe build -o .\kram.exe .\src
```

## Executing

When you have your kram binary ready you're ready to rock, just execute ```kram /path/to/script.kr``` and you're done! Congratulations on executing your first kram script!

## Hello World

One of the main goals of kram is to have an *extremely* low point of entery, a Hello World is as simple as

```go
IO.Println("Hello World!")
```

You're a kram programmer now! If you have any questions, have found any bugs or want to contribute to the project and of the following methods are great!

* [File a ticket](https://github.com/kram/kram/issues) in our repository at [GitHub](https://github.com/kram/kram)
* Write to me at Twitter, [@zegl](https://twitter.com/zegl)