# Diagnose session and provider behavior

## Distinguish one-shot execution

Use a stubbed provider to answer a single quoted question passed on the command line.

Check the response appears once and control returns to the shell without another input prompt.

## Verify continuation identity

In a test profile finish a conversation with a unique marker. Restart with `draco --continue`.

Check that the restored transcript contains the marker exactly once before sending another message.

## Trace provider selection

Use two stub model identifiers and pass one explicitly with the model option.

Inspect the request captured by the stub. Compare the requested model with the TUI label.

## Rehearse interrupted streaming

Stop the stub provider halfway through a response and reopen the session.

Look for an interrupted state. Compare saved text with the last visible fragment before retrying.

## Isolate an unavailable MCP service

Configure a disposable test profile with one unavailable local service and a working stub provider.

Separate the service startup warning from the provider response when reporting the issue.
