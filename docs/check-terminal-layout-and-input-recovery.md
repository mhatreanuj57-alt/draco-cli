# Check terminal layout and input recovery

## Preserve input across resize

In the TUI type an unsent sentence, narrow the window and restore its width.

Check the text and cursor position. Resizing should not submit the prompt.

## Exercise wrapped input editing

Type enough characters to wrap twice. Move left across a line boundary and insert a marker.

Check the marker lands once at the intended position and the surrounding characters survive.
