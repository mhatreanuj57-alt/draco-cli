# Check terminal layout and input recovery

## Preserve input across resize

In the TUI type an unsent sentence, narrow the window and restore its width.

Check the text and cursor position. Resizing should not submit the prompt.

## Exercise wrapped input editing

Type enough characters to wrap twice. Move left across a line boundary and insert a marker.

Check the marker lands once at the intended position and the surrounding characters survive.

## Review streamed output alignment

Use a stub provider that emits a long response in small fragments.

Compare the final text with the concatenated fragments. Look for repeated words near redraw boundaries.

## Check sidebar recovery

Shrink the terminal until the sidebar competes with the chat pane. Restore the original size.

Verify the session label and tool indicators return without obscuring the prompt.

## Check terminal cleanup

Exit a local test session normally and type a short command in the parent shell.

Verify the cursor is visible, input echoes and the shell prompt appears on its own line.
