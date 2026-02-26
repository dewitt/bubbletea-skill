# Commands, Messages, and Async I/O

Bubble Tea uses `tea.Cmd` and `tea.Msg` to handle side effects and asynchronous operations without blocking the main event loop.

## Messages (`tea.Msg`)

A `Msg` is an interface with no methods (an `any`). It represents an event that has occurred. Your `Update` method receives messages and decides how to mutate the `Model` based on them.

Bubble Tea has built-in messages:
* `tea.KeyMsg`: A keypress.
* `tea.MouseMsg`: A mouse event.
* `tea.WindowSizeMsg`: Emitted when the terminal is resized.

You can also define your own messages:
```go
type statusMsg int
type errMsg struct{ err error }

// Implementing the error interface for errMsg
func (e errMsg) Error() string { return e.err.Error() }
```

## Commands (`tea.Cmd`)

A `Cmd` is a function that returns a `tea.Msg`. You use Commands to perform I/O, timers, network requests, or anything that takes time.

**CRITICAL RULE: Never perform blocking I/O directly in the `Update` method.** It will freeze the TUI. Instead, return a `tea.Cmd`. Bubble Tea will execute the `Cmd` concurrently in a goroutine, and when the `Cmd` finishes, it returns a `tea.Msg` which is then passed back into your `Update` method.

```go
// A command that checks a server status
func checkServer() tea.Msg {
    res, err := http.Get("https://example.com/status")
    if err != nil {
        return errMsg{err}
    }
    return statusMsg(res.StatusCode)
}
```

### Returning Commands from Update

In `Update`, you return the new model and an optional command:

```go
func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {

    // A built-in message: Keypress
    case tea.KeyMsg:
        switch msg.String() {
        case "r":
            // The user pressed 'r'. Return the command to check the server.
            // Do NOT call http.Get here!
            return m, checkServer
        case "q":
            // Quit the app using the built-in tea.Quit command
            return m, tea.Quit
        }

    // Our custom message: Server status returned successfully
    case statusMsg:
        m.status = int(msg)
        return m, nil

    // Our custom message: An error occurred
    case errMsg:
        m.err = msg
        return m, nil
    }

    return m, nil
}
```

## Common Built-in Commands

* `tea.Quit`: Exits the Bubble Tea program.
* `tea.HideCursor`: Hides the terminal cursor.
* `tea.ShowCursor`: Shows the terminal cursor.
* `tea.EnterAltScreen` / `tea.ExitAltScreen`: Switches between the primary and alternate terminal screens (useful for full-screen apps).
* `tea.Batch(cmd1, cmd2, ...)`: Runs multiple commands concurrently.
* `tea.Sequence(cmd1, cmd2, ...)`: Runs commands sequentially.
