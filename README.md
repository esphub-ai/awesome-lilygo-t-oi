# awesome-lilygo-t-oi

EspHub projects and firmware examples for LILYGO T-OI series.

## Supported Boards

- `lilygo/t-oi-plus`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |
| `blink` | T-OI Plus Blink | `lilygo/t-oi-plus` |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
