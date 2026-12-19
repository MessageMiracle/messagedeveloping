# DAT — Requirements

**Project:** DAT (DA Terminal)  
**Component:** Terminal Emulator  
**Status:** Initial requirements draft

## 1. Purpose

DAT is a lightweight, fast, and reliable terminal emulator for the DAOS Linux distribution and other Linux systems running Wayland.

It is designed to provide a simple and efficient terminal experience with minimal resource consumption and dependencies.

DAT will be written in C and use CPU-based rendering through Wayland shared memory buffers.

## 2. Core Principles

- Linux-only.
- Wayland-only; no X11 or XWayland support.
- Written in C.
- Lightweight executable and minimal dependencies.
- CPU-based rendering.
- No GPU, OpenGL, or Vulkan requirement.
- Efficient memory usage and low CPU consumption.
- Redraw only when necessary.
- Cache rendered glyphs to avoid repeated work.
- Keep terminal emulation independent from windowing and rendering.
- Prioritize correctness, stability, and responsiveness.
- Prefer native system interfaces and libraries.
- Use a dark, understated visual style by default.

## 3. Platform and Technologies

### Platform
- Linux.
- Wayland only.
- No X11 compatibility layer.

### Language and Build
- C11 or newer.
- GCC and Clang support.
- Make-based build system.

### Windowing and Display
- Wayland client API.
- Wayland shared memory (SHM) buffers.
- Wayland event handling.
- Window resizing and scaling support.

### Fonts and Text
- FreeType for font rasterization.
- Fontconfig for font discovery and configuration.
- Glyph caching.
- UTF-8 and Unicode support.

### Keyboard
- xkbcommon for keyboard mapping and input handling.

### Shell Communication
- POSIX pseudoterminals (PTY).
- Native process creation and management.
- Support for launching the user's configured shell.
- On DAOS the shell is `dall`, the native DAOS shell. When no other shell is
  configured, DAT launches `dall`.
- DAT launches the shell as an ordinary interactive shell, without `-l` or any
  other login-shell argument. DALL performs no login-shell startup and reads
  `/etc/dallrc` and `~/.dallrc` instead.
- DALL's requirements define the shell's behaviour. DAT must not depend on
  features beyond the standard terminal interface, so that any POSIX shell can
  be configured in place of `dall`.

## 4. Architecture

DAT should maintain a clear separation between its major responsibilities:

- **Application:** Coordinates the terminal application lifecycle.
- **Wayland backend:** Handles window creation, events, input, and buffers.
- **PTY backend:** Manages the shell process and communication.
- **Terminal engine:** Maintains terminal state, screen contents, and cursor state.
- **VT parser:** Processes terminal escape sequences.
- **Renderer:** Draws terminal content using CPU-based rendering.

The terminal engine must not depend directly on Wayland or rendering implementation details.

The renderer must use CPU-based drawing and Wayland SHM buffers. GPU rendering is not required.

## 5. Terminal Emulation

DAT should support the terminal features needed by common command-line applications.

### Screen and Cursor
- Cursor positioning and movement.
- Screen clearing and line editing.
- Scrolling.
- Alternate screen buffer.
- Insert and delete characters and lines.
- Cursor appearance that reflects keyboard focus: the configured cursor style
  while focused, and a hollow outline while unfocused. The character under the
  cursor must remain visible.

### Text and Unicode
- UTF-8 decoding.
- Unicode character support.
- Wide characters.
- Combining characters.

### Colors and Attributes
- 16-color support.
- 256-color support.
- 24-bit true color.
- Bold, italic, underline, reverse, invisible, and strikethrough attributes.

### Terminal Sequences
- VT100 and VT220 compatibility.
- Common xterm-compatible sequences.
- SGR text attributes.
- OSC sequences commonly used by terminal applications.
- Mouse reporting.
- Bracketed paste.
- Focus reporting.

### TERM and terminfo
- DAT sets `TERM` to `dat` for the shell it launches.
- DAOS ships a `dat` terminfo entry describing the sequences DAT implements in
  this section. The entry must be installed wherever a DAT session is used,
  including systems reached over SSH.
- DAT must not advertise a capability it does not implement. When DAT supports
  only part of a capability, the terminfo entry must describe the part.
- Users may override `TERM` in DAT's configuration, for example to
  `xterm-256color` when connecting to a system that lacks the `dat` entry.

### Keyboard Input
- By default, Backspace should send DEL (`0x7f`) to the PTY. DAT should not
  delete screen cells itself; the foreground application performs line editing.
- DAT should implement key repeat on the client side. Wayland compositors do
  not send repeated pressed events for a key that is already held.
- DAT should read the repeat delay and rate from `wl_keyboard.repeat_info` and
  use the compositor's settings instead of hardcoded timing. The rate is in
  characters per second and the delay is in milliseconds.
- Holding a repeatable non-modifier key should repeat that key at the
  compositor's rate after the compositor's delay. This includes Backspace,
  printable keys, and navigation or editing keys. Holding Backspace should
  therefore delete repeatedly in line-editing applications.
- DAT should use xkbcommon to determine whether a key is repeatable. Modifier
  keys and other non-repeatable keys must not generate repeat events.
- If the compositor reports a repeat rate of zero, DAT should not repeat.
- Releasing the repeat target should stop repeat immediately.
- Losing keyboard focus should cancel repeat, even if the release event is
  lost.
- When a new repeatable key is pressed while another is held, the new key
  should become the repeat target. Releasing it should stop repeat; repeat
  should not resume for an older key that is still held.
- Key repeat must not block the Wayland event loop.

## 6. Rendering and Performance

### Rendering
- CPU-based rendering.
- FreeType font rasterization.
- Glyph caching.
- Damage-based redraw.
- Wayland SHM buffers.
- Efficient buffer lifecycle management.
- Dark background by default, using `#161616`.
- Background color must be configurable.

### Performance
- Avoid unnecessary redraws.
- Avoid unnecessary memory allocations and copies.
- Keep memory usage low.
- Handle large terminal output efficiently.
- Maintain responsiveness during continuous output.
- Avoid unnecessary background processing.

The initial implementation must not depend on GPU acceleration.

The executable should remain small, ideally below 1 MB when practical, without compromising essential functionality.

## 7. Configuration

DAT should support basic configuration for:

- Font family.
- Font size.
- Foreground and background colors.
- Color palette.
- Cursor appearance: style (block, underline, or bar) and color.
- Window dimensions.
- Scrollback size.
- Default shell.
- `TERM` value.
- Basic keyboard behavior.

### Default Shell
- On DAOS the default shell is `dall`.
- The shell is selected in this order:
  1. The shell configured in DAT's configuration file.
  2. The `SHELL` environment variable, when it names an executable file. A
     `SHELL` value that is set but not executable is ignored, and the next rule
     applies.
  3. `dall` on DAOS, or `/bin/sh` on other systems.
- If the selected shell cannot be executed, DAT reports the failure inside the
  terminal window and does not substitute a different shell.
- The shell is started with the user's environment and the current working
  directory.

### Default Appearance
- Default background color: `#161616`.
- Background color must be customizable.
- Users should be able to choose pure black, other dark shades, or their preferred color.
- Default cursor style: block.
- Default cursor color: `#e5e5e5`.

### Cursor Appearance
- Cursor styles: block, underline, and bar.
- While the window has keyboard focus, DAT should draw the configured cursor
  style in the configured cursor color.
- While the window does not have keyboard focus, DAT should draw a hollow
  outline around the cursor cell instead of the configured style. The
  character under the cursor must remain visible.
- A block cursor should keep the character under it readable by drawing the
  character in the terminal's default background color.
- Bar and underline cursors should leave the character under the cursor
  readable.
- Cursor style and color must be configurable.

Configuration format and location can be decided during implementation.

DAT should provide sensible defaults and work without requiring a configuration file.

## 8. Scrollback and Selection

DAT should support:

- Scrollback history.
- Configurable scrollback capacity.
- Text selection with the left mouse button.
- A drag selection should begin at the cell where the button is pressed and
  extend to the cell under the pointer.
- Selected cells should be highlighted by reversing their foreground and
  background colors.
- Double-click should select a word; triple-click should select a line.
- Releasing the button after a drag, double-click, or triple-click should copy
  the selection to the Wayland clipboard. A plain click without a drag should
  clear the selection.
- Holding `Shift` while pressing and dragging should select text even when the
  running application has enabled mouse reporting.
- `Ctrl+Shift+C` should copy the current selection.
- `Ctrl+Shift+V`, `Shift+Insert`, and middle-click should paste clipboard
  content. Middle-click paste should work when mouse reporting is off, or with
  `Shift` when mouse reporting is on.
- Multi-line selections should be joined with newlines, and trailing blank
  cells should be removed from each line.
- Wayland clipboard integration.

Scrollback should use memory efficiently and avoid unnecessary copies.

## 9. Reliability and Security

- Handle shell termination correctly.
- Handle terminal resizing safely.
- Set the PTY window size with `TIOCSWINSZ` before the shell starts and whenever
  the window size changes, and send `SIGWINCH` to the shell's foreground process
  group after each change.
- Handle malformed or unsupported escape sequences without crashing.
- Avoid buffer overflows and invalid memory access.
- Release resources correctly.
- Handle PTY and Wayland errors gracefully.
- Avoid unnecessary privileges.
- Keep terminal input and output handling robust.

## 10. Dependencies

The initial dependency set should remain minimal.

Expected dependencies:

- Wayland client libraries.
- Wayland protocols.
- xkbcommon.
- FreeType.
- Fontconfig.

Additional libraries, such as utf8proc, should only be introduced if they provide functionality that cannot be reasonably implemented with existing dependencies or standard facilities.

Use POSIX APIs where appropriate.

No GPU-related libraries should be required.

## 11. Testing

Testing should cover:

- Terminal parser behavior.
- UTF-8 decoding.
- Unicode character widths.
- Cursor movement.
- Text attributes and colors.
- Scrollback.
- PTY communication.
- Shell selection order, including the default to `dall` on DAOS.
- `TERM` value and the `dat` terminfo entry matching the capabilities DAT implements.
- PTY window size updates and `SIGWINCH` delivery when the window is resized.
- Window resizing.
- Wayland SHM buffer handling.
- Rendering correctness.
- Key repeat delay, rate, zero-rate disabling, release, focus-loss
  cancellation, multi-key repeat-target changes, and event-loop
  responsiveness.
- Repeatability filtering for modifier and other non-repeatable keys.
- Backspace sending DEL and repeated deletion.
- Selection origin, drag, word and line selection, highlighting, and
  plain-click clearing.
- Clipboard copy and paste paths, including the mouse-reporting override.
- Default and customized cursor styles and colors.
- Focused and unfocused rendering for block, underline, and bar cursors.
- Malformed escape sequences.
- Large and continuous output.
- Memory management and resource cleanup.
- Default and customized background colors.

DAT should be tested with common applications and shells, including:

- DALL.
- Bash.
- Zsh.
- Fish.
- Dash.
- Vim and Neovim.
- Less.
- Htop.
- Tmux.
- SSH sessions.

Use compiler warnings, AddressSanitizer, and UndefinedBehaviorSanitizer during development.

## 12. Out of Scope

The initial version will not include:

- X11 support.
- Support for other operating systems.
- GPU rendering.
- OpenGL or Vulkan.
- Tabs.
- Split panes.
- Built-in shell.
- File manager or text editor.
- Plugin system.
- Terminal multiplexing.
- Remote session management.
- Visual effects or unnecessary animations.
- Complex graphical configuration tools.

## 13. Acceptance Criteria

The initial implementation is considered successful when:

1. DAT builds successfully with GCC and Clang.
2. DAT runs on a Wayland session.
3. DAT does not require X11 or XWayland.
4. DAT launches the configured shell through a PTY, using `dall` by default on
   DAOS.
5. Shell input and output work correctly.
6. Basic terminal emulation works.
7. Common VT and xterm sequences are supported.
8. UTF-8 text displays correctly.
9. Unicode wide characters are handled correctly.
10. Basic terminal colors and text attributes work.
11. Window resizing updates the terminal correctly.
12. Scrollback works.
13. Text selection with the left mouse button works with drag, double-click,
    and triple-click, starts at the pressed cell, and copies to the Wayland
    clipboard on release.
14. Common terminal applications run correctly.
15. Rendering uses CPU-based drawing.
16. Display buffers use Wayland SHM.
17. No GPU-related libraries are required.
18. Memory usage remains reasonable.
19. The application handles errors without crashing.
20. Resources are released correctly.
21. The application remains responsive during heavy terminal output.
22. DAT starts with a `#161616` background by default.
23. Users can customize the background color.
24. Holding Backspace repeats deletion at the compositor's repeat rate and
    delay, stops on release or focus loss, and does not block the event loop.
25. Modifier and other non-repeatable keys do not repeat. When multiple keys
    are held, only the most recently pressed repeatable key repeats.
26. The cursor uses the configured style and color while focused and a hollow
    outline while unfocused.
27. Resizing the window updates the PTY window size and sends `SIGWINCH` to the
    shell's foreground process group.
28. The `dat` terminfo entry describes the capabilities DAT implements.

## 14. Implementation Approach

Development should proceed incrementally:

1. Establish the Wayland application and window.
2. Implement SHM buffer allocation and presentation.
3. Implement basic CPU-based text rendering.
4. Integrate FreeType and glyph caching.
5. Implement PTY creation and shell process management.
6. Implement the terminal screen model.
7. Implement the VT parser.
8. Add keyboard input and xkbcommon.
9. Implement client-side key repeat and focus-loss cancellation.
10. Add terminal colors and text attributes.
11. Implement focused and unfocused cursor rendering.
12. Implement scrolling and scrollback.
13. Add text selection and clipboard integration.
14. Improve performance and memory efficiency.
15. Expand compatibility and testing.

### Terminal contract

DALL relies on the terminal emulator for these, and must not require more:

- A POSIX pseudoterminal carrying standard input, output, and error.
- The window size reported through the PTY, and `SIGWINCH` when it changes.
- No shell integration sequences. DALL works with the standard terminal
  interface alone, so DAT and any compatible emulator behave the same.