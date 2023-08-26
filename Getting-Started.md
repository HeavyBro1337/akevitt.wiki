In this _Getting Started_ guide, we will go from start to finish of installing akevitt and developing a very simple, minimal MUD. However, this should give you an idea of how to use akevitt to create more or less any MUD you can imagine.

# Setting up akevitt

First things first, we start a new project in Go. Make a new directory, and run `go mod init github.com/USERNAME/YOUR_MUD_NAME`, or however else you wish to initialise the project.

Next, run `go get github.com/IvanKorchmit/akevitt`. akevitt is a library, since the engine elements do not need to be used directly. With its API, you can achieve almost everything you need.

# Making our first file

So far, pretty standard Go. Make a new file, `main.go`. Note that as of v0.2.2, there is some boilerplate we need to insert, which will be removed in a coming version. The boilerplate code is the following:

```go
package main

import (
  "akevitt"
)

type Session struct {
  account *akevitt.Account
  app *tview.Application
}

func (sess *Session) GetAccount() *akevitt.Account {
  return sess.account
}

func (sess *Session) SetAccount(acc *akevitt.Account) {
  sess.account = acc
}

func (sess *Session) GetApplication() *tview.Application {
  return sess.app
}

func (sess *Session) SetApplication(app *tview.Application) {
  sess.app = app
}
```

With that out of the way, let's move onto configuring our new akevitt instance. To do that, add the following in your `main()` function:

```go
func main() {
  engine := akevitt.NewEngine()
}
```

`akevitt.NewEngine()` initialises the akevitt engine, as you would expect. It is kept simple, and `NewEngine` implements many methods, through which you configure the entirety of akevitt and add functionality. We will go through the most essential ones here.

# Configuring our instance

## `UseDBPath`

First `NewEngine` method we will look at is `UseDBPath()`. It looks like this:

```go
akevitt.NewEngine().UseDBPath("data/database.db")
```

This will dictate where our database is stored, relative to the executable, which holds all the game data. Accounts, characters, and other `GObjects` are in this one database. It is all managed through the use of Bolt, a Go library, that is included in akevitt. No external dependencies like SQLite are required. If no custom `UseDBPath` is specified, the default is `data/database.db`.

## `UseOnMessage`

```go
akevitt.NewEngine().UseOnMessage(ExampleFunction)
```

`UseOnMessage` is an engine hook. Like hooks in other types of game engines, a hook executes a function when a certain event in the engine occurs. In the case of `UseOnMessage`, the function is run whenever a player sends a message. There are other hooks available in the engine, such as `UseOnDialogue`. In the example above, we bind a function called `ExampleFunction` to execute whenever a message is sent.

## `UseRegisterCommand`

```go
akevitt.NewEngine().UseRegisterCommand("say", say)
```

With this, you can include a command for players to use.