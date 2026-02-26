# Bubble Tea Architecture

Bubble Tea is based on **The Elm Architecture**. It is functional, stateful, and performant. Every Bubble Tea program requires a `Model` struct and three core methods: `Init`, `Update`, and `View`.

## The Model

The Model holds the entire state of your application at any given moment.

```go
type model struct {
    choices  []string // items on the list
    cursor   int      // which item our cursor is pointing at
    selected map[int]struct{} // which items are selected
}
```

## The Three Methods

Your model must implement the `tea.Model` interface, which consists of `Init`, `Update`, and `View`.

### 1. Init

Runs once when the program starts. It returns a `tea.Cmd` to kick off initial I/O (like a timer or network request) or `nil` if no initial I/O is needed.

```go
func (m model) Init() tea.Cmd {
    return nil // No initial I/O needed
}
```

### 2. Update

The central brain of the app. It takes a `tea.Msg` (an event, like a keypress or network response) and returns the updated model and an optional `tea.Cmd`. **Never perform blocking operations here.**

```go
func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        switch msg.String() {
        case "ctrl+c", "q":
            return m, tea.Quit
        case "up", "k":
            if m.cursor > 0 {
                m.cursor--
            }
        case "down", "j":
            if m.cursor < len(m.choices)-1 {
                m.cursor++
            }
        case "enter", " ":
            _, ok := m.selected[m.cursor]
            if ok {
                delete(m.selected, m.cursor)
            } else {
                m.selected[m.cursor] = struct{}{}
            }
        }
    }
    return m, nil
}
```

### 3. View

A pure function that renders the state of your `Model` to a string. Bubble Tea handles redrawing the screen automatically when the state changes.

```go
func (m model) View() string {
    s := "What should we buy at the market?

"

    for i, choice := range m.choices {
        cursor := " " // no cursor
        if m.cursor == i {
            cursor = ">" // cursor!
        }

        checked := " " // not selected
        if _, ok := m.selected[i]; ok {
            checked = "x" // selected!
        }

        s += fmt.Sprintf("%s [%s] %s
", cursor, checked, choice)
    }

    s += "
Press q to quit.
"
    return s
}
```

## Running the Program

To start the program, pass your initial model to `tea.NewProgram`.

```go
func main() {
    p := tea.NewProgram(model{
        choices:  []string{"Buy carrots", "Buy celery", "Buy kohlrabi"},
        selected: make(map[int]struct{}),
    })
    if _, err := p.Run(); err != nil {
        fmt.Printf("Alas, there's been an error: %v", err)
        os.Exit(1)
    }
}
```
