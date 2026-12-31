# Diagnose session and provider behavior

## Distinguish one-shot execution

Use a stubbed provider to answer a single quoted question passed on the command line.

Check the response appears once and control returns to the shell without another input prompt.

## Verify continuation identity

In a test profile finish a conversation with a unique marker. Restart with `draco --continue`.

Check that the restored transcript contains the marker exactly once before sending another message.
