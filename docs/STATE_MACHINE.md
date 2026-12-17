# State machine baseline

Platform lifecycle vocabulary:

```text
CREATED -> READY -> PLANNING -> WAITING_CAPABILITY -> EXECUTING
        -> WAITING_OBSERVATION -> VERIFYING -> COMPLETED

Side states:
WAITING_USER
WAITING_APPROVAL
WAITING_RESOURCE
WAITING_NETWORK
SUSPENDED
RETRYING
COMPENSATING
CANCELLED
FAILED
```

Component-specific transitions must be narrower than this baseline, never looser.
