# Package: TUI (`@earendil-works/pi-tui`)

The TUI package is a self-contained terminal UI library with differential rendering, a component model, a keybinding system, and terminal image support. It has zero project-internal dependencies.

See also: [Architecture Overview](overview.md), [Package: Coding Agent](package-coding-agent.md).

## Module Map

```
src/
├── tui.ts                     Core TUI class (differential renderer, component tree)
├── terminal.ts                Terminal abstraction (raw mode, resize, input)
├── keys.ts                    Key parsing, matching, and keyboard protocol (kitty)
├── keybindings.ts              Configurable keybinding system
│
├── components/                Built-in components
│   ├── box.ts                 Layout container
│   ├── editor.ts              Multiline text editor with syntax highlighting
│   ├── input.ts               Single-line input field
│   ├── text.ts                Static text
│   ├── truncated-text.ts      Text with ellipsis truncation
│   ├── markdown.ts            Markdown renderer
│   ├── loader.ts              Animated spinner/loader
│   ├── cancellable-loader.ts  Loader with cancel keybinding
│   ├── image.ts               Terminal image renderer
│   ├── select-list.ts         Scrollable selectable list
│   ├── settings-list.ts       Editable settings list
│   └── spacer.ts              Flexible spacer
│
├── terminal-image.ts          Image protocol detection and rendering
├── terminal-colors.ts         Terminal color scheme detection
├── autocomplete.ts            Autocomplete framework
├── fuzzy.ts                   Fuzzy matching (scoring and filtering)
├── stdin-buffer.ts            Input buffering for batch splitting
├── kill-ring.ts               Emacs-style kill ring (copy/paste history)
├── undo-stack.ts              Undo/redo stack
├── word-navigation.ts         Word boundary navigation
├── native-modifiers.ts        Platform-specific modifier key detection
├── editor-component.ts        Editor component interface (for custom editors)
└── utils.ts                   Visible width, wrapping, ANSI utilities
```

## Differential Rendering

The TUI renders content to the terminal by comparing successive frame outputs and only writing the differences. This minimizes terminal I/O and eliminates flicker.

### Core Loop

```
1. Build component tree (render pass)
2. Normalize output (joining lines, ANSI normalization)
3. Diff against previous frame
4. Move cursor, write only changed lines
5. Delete trailing lines from previous frame
6. Flush
```

The `TUI` class manages this loop:

```typescript
class TUI {
  constructor(terminal: Terminal);
  readonly root: Container;          // Root container component

  // Lifecycle
  render(): void;                    // Force immediate render
  start(): Promise<void>;            // Begin render loop with input handling
  stop(): void;                      // Stop render loop
  suspend(): void;                   // Temporarily disable rendering
  resume(): void;                    // Re-enable after suspend

  // Overlays
  showOverlay(component, options): OverlayHandle;
  unfocusOverlay(handle, options): void;

  // State
  readonly dimensions: { columns, rows };
  readonly state: TUIState;
}
```

### Suspension Protocol

When the agent needs to run a subprocess that consumes the terminal (e.g., `vim`, `less`, a `!` command), the TUI supports suspension:

1. `TUI.suspend()` — Stop rendering, restore terminal to cooked mode
2. Subprocess runs, consuming terminal directly
3. Subprocess exits
4. `TUI.resume()` — Re-enter raw mode, clear screen, force full re-render

The `ProcessTerminal` handles raw/cooked mode transitions, `SIGWINCH` resize events, and stdin passthrough during suspension.

## Component Model

Components are classes that implement the `Component` interface:

```typescript
interface Component {
  // Layout contract
  layout(constraints: LayoutConstraints): LayoutResult;
  // Render contract
  render(theme: Theme, focused: boolean): TerminalOutput;
  // Optional focus support
  isFocusable?(): boolean;
  focus?(): void; unfocus?(): void;
  // Optional key handling
  handleKey?(key: Key): boolean;
  // Optional overlay support
  keybindingHints?(): { keys, description }[];
}
```

### Container and Layout

`Container` is the standard layout component. It extends `Component` and manages child components:

```typescript
class Container extends Component {
  add(child: Component): void;
  remove(child: Component): void;    // No-op if child not present
  clear(): void;
  readonly children: readonly Component[];
  // Layout direction
  direction: "column" | "row";
  // Focus management
  focusNext(): void;
  focusPrevious(): void;
  focusChild(child: Component): void;
}
```

Layout uses a linear constraint solver. Components declare minimum/maximum dimensions and stretch factors; the container distributes available space.

### Built-in Components

| Component | Purpose |
|-----------|---------|
| `Box` | Generic container with border, padding, and optional title |
| `Editor` | Multi-line text editor with syntax highlighting, auto-indent, kill ring |
| `Input` | Single-line input with prompt, validation, and autocomplete |
| `Text` | Static text with optional color/style |
| `TruncatedText` | Text truncated to available width with ellipsis |
| `Markdown` | Renders markdown to terminal (headings, lists, code blocks, tables) |
| `Loader` | Animated spinner (dots, bar, braille patterns) |
| `CancellableLoader` | Loader with a cancel keybinding and countdown |
| `SelectList` | Scrollable list of items with fuzzy search |
| `SettingsList` | List of editable key-value settings |
| `Image` | Renders images in the terminal (kitty/iTerm2 protocols) |
| `Spacer` | Flexible space that fills available room |

### Overlay System

Components can be displayed as overlays (modals, popups, dropdowns) anchored to the cursor position or screen edges:

```typescript
interface OverlayOptions {
  anchor: OverlayAnchor;     // Position or cursor-relative
  margin?: OverlayMargin;
  unfocus?: OverlayUnfocusOptions;  // Click-outside-to-dismiss
}

const handle = tui.showOverlay(component, {
  anchor: { x: "center", y: "center" },
});
handle.close();              // Programmatic dismiss
```

## Keybinding System

The keybinding system maps physical key sequences to logical action identifiers:

```typescript
interface Keybinding {
  id: string;              // Logical action, e.g. "app.interrupt"
  keys: KeyId | KeyId[];   // Physical binding, e.g. "esc" or ["ctrl+c", "ctrl+d"]
  description?: string;
  category?: string;
  context?: string;        // "global", "editor", "list", "input"
}
```

### Architecture

```
Physical Input → parseKey() → Key
    → KeybindingsManager.resolve(key, context)
    → logical Keybinding.id
    → handler dispatch
```

`KeybindingsManager` implements conflict detection and contextual resolution. Bindings are loaded from `keybindings.json` and merged with defaults. See [Keybindings](keybindings.md) for the user-facing configuration.

### Keyboard Protocol Support

The `keys.ts` module handles:
- ANSI escape sequences for special keys (arrows, function keys, home/end, etc.)
- Kitty keyboard protocol (extended key reporting for modifiers + key release)
- Mac-specific modifier normalization (Option/Meta)
- Key repeat detection

### Predefined Contexts

```
"global"     — Always active
"editor"     — When focus is in an editor component
"list"       — When focus is in a select list
"input"      — When focus is in an input field
"overlay"    — When an overlay is open
```

## Terminal Abstraction

```typescript
interface Terminal {
  readonly width: number;
  readonly height: number;
  write(data: string): void;
  onResize: (handler: (width: number, height: number) => void) => () => void;
  onData: (handler: (data: string) => void) => () => void;
  suspend(): void;    // Exit raw mode
  resume(): void;     // Re-enter raw mode
  destroy(): void;    // Cleanup
}
```

`ProcessTerminal` is the Node.js implementation using `node:tty`, `process.stdin`, and `process.stdout`. It manages raw mode, SIGWINCH, and cursor visibility.

## Terminal Image Support

The `terminal-image.ts` module detects and uses terminal image protocols:

| Protocol | Terminals |
|----------|-----------|
| Kitty Graphics Protocol | Kitty, WezTerm, Konsole 24.12+ |
| iTerm2 Inline Images | iTerm2, WezTerm, Ghostty |

Capability detection runs once at startup via escape sequence queries. The module handles:
- Image dimension detection (PNG, JPEG, WebP, GIF)
- Cell dimension calculation for aspect-correct rendering
- Kitty image ID management (allocation, deletion, cleanup)
- Fallback to URL-based display when image protocols are unavailable

## Autocomplete Framework

```typescript
interface AutocompleteProvider {
  getSuggestions(input: string, cursorPos: number): Promise<AutocompleteSuggestions>;
  accept?(item: AutocompleteItem): string;
}

interface AutocompleteSuggestions {
  items: AutocompleteItem[];
  range: [number, number];  // Replace range in input
}
```

`CombinedAutocompleteProvider` merges multiple providers, each responsible for different triggers:
- `/` commands (slash commands)
- `@` mentions (file paths)
- `!` shell commands
- Extension-provided custom providers

## Fuzzy Matching

`fuzzyFilter(query, items)` and `fuzzyMatch(query, text)` implement fuzzy string matching used by `SelectList` and autocomplete. Scoring favors contiguous character runs and word boundary matches.

## Stdin Buffer

`StdinBuffer` buffers raw stdin data and splits it into discrete input events. This handles:
- Paste detection (bracketed paste mode)
- Batch splitting for large pastes
- ANSI sequence preservation

## Related Documents

- [Package: Coding Agent](package-coding-agent.md) — How the interactive mode builds on TUI components
- [Architecture Overview](overview.md) — Package relationships
- [Data Flow](data-flow.md) — How input flows from keyboard to agent
