# Setting up chat application

Building on the code from the first section, we include the `MessagePlugin`. In order to use it, you generally want to use `akevitt.FetchPluginUnsafe[T](engine)` over `akevitt.FetchPlugin[T](engine)`, because it panics only when it is not included in the engine and no need to handle errors. Use the example game as we did in previous chapter.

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
        /*      This is where we're going to change code      */
	tv := tview.NewTextView().SetText("Hello from Akevitt!")

	return tv
}
```

Replace `root` function with the following code.
```go
func root(engine *akevitt.Akevitt, session *akevitt.ActiveSession) tview.Primitive {
	message := akevitt.FetchPluginUnsafe[*plugins.MessagePlugin](engine)
	input := tview.NewInputField()
	input.SetDoneFunc(func(key tcell.Key) {
		if key != tcell.KeyEnter {
			return
		}
		message.Message(engine, "ooc", input.GetText(), "Guest", session)
		input.SetText("")
	})
	grid := tview.NewGrid().
		SetRows(0, 1).
		SetColumns(0).
		AddItem(message.GetChatLog(session), 0, 0, 1, 1, 0, 0, false).
		AddItem(input, 1, 0, 1, 1, 0, 0, true)

	return grid
}
```
# Explanation

And let's breakdown each line in order

```go
message := akevitt.FetchPluginUnsafe[*plugins.MessagePlugin](engine)
``` 
what it does, essentially fetches the plugin based on type and returns it back. `Unsafe` means, panic if that plugin is not present.
```go
	input := tview.NewInputField()
	input.SetDoneFunc(func(key tcell.Key) {
		if key != tcell.KeyEnter {
			return
		}
		message.Message(engine, "ooc", input.GetText(), "Guest", session)
		input.SetText("")
	})
	grid := tview.NewGrid().
		SetRows(0, 1).
		SetColumns(0).
		AddItem(message.GetChatLog(session), 0, 0, 1, 1, 0, 0, false).
		AddItem(input, 1, 0, 1, 1, 0, 0, true)

``` 
We setup UI like that and utilize methods like `message.GetChatLog(session)`, `message.Message(engine, "ooc", input.GetText(), "Guest", session)`