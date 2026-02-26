# The Bubble Tea Ecosystem

Bubble Tea is often used alongside a suite of libraries built by Charm. These provide pre-built components, styling, and animations, so you don't have to build complex TUI elements from scratch.

## 1. Lip Gloss (`github.com/charmbracelet/lipgloss`)

**Purpose:** Styling, layout, and colors.
Think of it as CSS for the terminal. It handles text alignment, borders, padding, margins, and advanced layout (joining strings vertically or horizontally).

### Example
```go
import "github.com/charmbracelet/lipgloss"

var (
    // Define a re-usable style
    style = lipgloss.NewStyle().
        Bold(true).
        Foreground(lipgloss.Color("#FAFAFA")).
        Background(lipgloss.Color("#7D56F4")).
        PaddingTop(2).
        PaddingLeft(4).
        Width(22)
)

func (m model) View() string {
    // Apply the style to text
    return style.Render("Hello, Bubble Tea!")
}
```

## 2. Bubbles (`github.com/charmbracelet/bubbles`)

**Purpose:** Ready-made, stateful UI components.
Instead of manually handling cursor logic, scrolling, and inputs, Bubbles provides components that handle their own internal `Model`, `Update`, and `View`.

Common Bubbles:
*   `textinput`: A text field for user input.
*   `list`: A scrollable list of items with pagination and filtering.
*   `spinner`: Loading indicators.
*   `viewport`: A scrollable area for large blocks of text.
*   `progress`: A progress bar.

### Pattern for using Bubbles

When using a Bubble, you embed it in your main Model, initialize it in `Init`, pass messages to its `Update` function, and render it in your `View`.

```go
import (
    "github.com/charmbracelet/bubbles/textinput"
    tea "github.com/charmbracelet/bubbletea"
)

type model struct {
    textInput textinput.Model // The child component
}

func initialModel() model {
    ti := textinput.New()
    ti.Placeholder = "Enter text..."
    ti.Focus() // Focus it automatically
    return model{textInput: ti}
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    var cmd tea.Cmd
    // Pass the message to the child's Update function!
    m.textInput, cmd = m.textInput.Update(msg)
    return m, cmd
}

func (m model) View() string {
    // Render the child
    return m.textInput.View()
}
```

## 3. Huh (`github.com/charmbracelet/huh`)

**Purpose:** High-level forms and multi-step prompts.
If you need to build a questionnaire, settings wizard, or data-entry form, `huh` provides a declarative API on top of Bubble Tea. You don't write `Update` or `View` logic; you just define a `Form`.

## 4. Harmonica (`github.com/charmbracelet/harmonica`)

**Purpose:** Spring animations.
Used for smoothly animating values (like an X/Y coordinate or a color transition) over time, yielding natural, physics-based motion.
