# Debugging and Gotchas in Bubble Tea

Developing TUI applications presents unique challenges compared to standard CLI or web apps.

## 1. Do not use `fmt.Println` or `fmt.Printf`

**CRITICAL RULE: The TUI owns `stdout`**.

Any attempts to print directly to the standard output using `fmt.Println`, `log.Printf`, or `panic` while the Bubble Tea program is running will break the UI, causing screen tearing, visual artifacts, or a completely unreadable interface.

### The Solution: File Logging

Always log debugging information to a file instead. Bubble Tea provides a convenient helper:

```go
func main() {
    // Open a log file
    f, err := tea.LogToFile("debug.log", "debug")
    if err != nil {
        fmt.Println("fatal:", err)
        os.Exit(1)
    }
    defer f.Close() // Don't forget to close it!

    // ... run tea.NewProgram ...
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    // Log things during execution instead of printing them
    log.Printf("Received message: %T", msg)
    // ...
}
```

In a separate terminal window, monitor the file:
```bash
tail -f debug.log
```

## 2. Headless Debugging

If you need to use a step debugger like Delve (`dlv`), you cannot attach it directly in the same terminal, because Delve will fight with Bubble Tea for control of the TTY.

Instead, run Delve in headless mode and connect to it from another terminal:

**Terminal 1:**
```bash
dlv debug --headless --listen=:2345
```

**Terminal 2:**
```bash
dlv connect :2345
```

## 3. The `View()` method must be deterministic and pure

The `View()` method should *never* mutate state (i.e., it should not alter `m` or its fields) and should always produce the same string for the same state. Any logic that changes state based on time or conditions must reside in `Update()`.

## 4. Bubble Tea V1 vs V2

**IMPORTANT:** Charm released a major update to Bubble Tea.

*   **V1:** `github.com/charmbracelet/bubbletea`
*   **V2:** `charm.land/bubbletea/v2`

Key differences in V2:
1. `View()` now returns `tea.View`, not `string`.
2. Keyboard messages are now `tea.KeyPressMsg` instead of `tea.KeyMsg`.

When writing Bubble Tea code, always check `go.mod` to see which version is being used, or use V1 as a safe default unless specifically requested otherwise.
