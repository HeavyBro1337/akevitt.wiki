In this _Getting Started_ guide, we will go from start to finish of installing akevitt and developing a very simple, minimal MUD. This should give you an idea of how to use akevitt to create more or less any MUD you can imagine.

# Setting up akevitt

First things first, we start a new project in Go. Make a new directory, and run `go mod init github.com/USERNAME/YOUR_MUD_NAME`, or however else you wish to initialise the project. If you are new to Go: this is a standard way of initiating a project, in Go.

For Akevitt SSH-based sessions, we also need to create RSA keys using `ssh-keygen` command. Make sure to place it under the project folder.
By default, Akevitt looks up for `id_rsa`

Next, run `go get github.com/IvanKorchmit/akevitt`. akevitt is a library, since the engine elements do not need to be used directly. With its API, you can achieve almost everything you need.

# Serving our first server

So far, pretty standard Go. Make a new file, `main.go`. We add the following content:

```go
package main

import (
  "github.com/IvanKorchmit/akevitt"
)

func main() {
  app := akevitt.NewEngine()
}
```

With `app := akevitt.NewEngine()` we make a new instance of an engine builder; it is not itself the engine. `NewEngine()` creates the engine builder which allows you to build the features for the instance, step by step, by chaining methods. This engine is, as you would expect, what constitutes akevitt and the root of your game. By itself, the engine does not do much, so let's add more to it.

## Adding plugins

```go
package main

import (
  "log"
  "github.com/IvanKorchmit/akevitt"
  "github.com/IvanKorchmit/akevitt/plugins"
  "github.com/rivo/tview"
)

func main() {
  spawn := akevitt.Room{} // The room placeholder, must be provided to the engine, otherwise it will not run.
  app := akevitt.
    NewEngine().
    AddPlugin(plugins.NewMessagePlugin(false, nil, "")).
    UseRootUI(root).
    UseBind(":2222"). // Bind engine instance to 0.0.0.0:2222
    UseSpawnRoom(&spawn).
    Finish()
  log.Fatal(app.Run())
}

func root(engine *akevitt.Akevitt, session *akevitt.ActiveSession) tview.Primitive {
  tv := tview.NewTextView().SetText("Hello from Akevitt!")

  return tv
}
```

Alright, we have added a few bits here. Let's explain them in order.

1. **`github.com/IvanKorchmit/akevitt/plugins`** is the package for akevitt containing plugins. They are all optional, but they offer many functions that will be widely considered essential in any MUD, such as message transmission to other players.
2. **`github.com/rivo/tview`** is a library for rendering TUIs. We will get more into it later, and why it is a separate package instead of being bundled with akevitt to reduce seemingly boilerplate code.
3. **`AddPlugin(plugins.NewMessagePlugin(false, nil, "")).`** is, as you would expect, a function that extends engine features. In this example we have the `NewMessagePlugin()` function which creates an instance of the `MessagePlugin`. It provides a chatlog, sending message hooks, and other essential functions needed to have a messaging system in a MUD. The function and its arguments are explained in relevant documentation, but let's go ahead with our example.
4. **`UseRootUI(root).`** is what is displayed to the player when the player connects to the akevitt server. Anything can be displayed, whether a MOTD or menu, so it is essentially the entry point into the server. Most likely, you would want to have a registration/login menu here.
5. Lastly, **`Finish()`** is what transforms the engine according to what we did above. It returns the engine, and allows us to run it. We can then run the `Run()` function to start our server.

## Displaying something

Instead of developing an in-house solution for creating TUIs, akevitt makes use of [tview](https://github.com/rivo/tview/). tview is used as it would be used for creating a non-networked TUI program, because all akevitt does is transmit the windows to clients. It is imported separately because akevitt is essentially UI-agnostic, so tview can be treated more like a plugin rather than a strict dependency of akevitt.

The other great result from this choice is, of course, that if you need to develop TUIs for your MUD, which you most likely will, then you can refer to the most popular library in the Go ecosystem for this task. No need to refer to our patchy implementation and documentation. Just head over to their project to have all your UI needs met!

With that in mind, and continuing from the above code: the `root()` function is what will be displayed to anyone who connects to our server. It is a tview window, `TextView`, created from `NewTextView()` and with contents set through its `SetText()` method. Of course, it is a "Hello, world!" program.

## Connecting to the server

If you're running the server locally, you can simply run `ssh -p 1999 localhost` and see the result.

[Screenshot]

If you are new to SSH and getting errors such as "permission denied," you should acquaint yourself with the basics of using SSH clients. As SSH is an encrypted protocol, it works slightly differently from Telnet that's far more commonly used in other MUD systems.