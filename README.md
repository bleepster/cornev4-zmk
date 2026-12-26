# ZMK config for Corne v4 Keyboard

Personal [ZMK](https://zmk.dev/) firmware configuration for a wireless 42-key Corne v4 split keyboard (`nice_nano_v2` with Corne OLED displays).

## Customizations

- **Keymap**: [config/corne.keymap](config/corne.keymap)
- **Shared config**: [config/corne.conf](config/corne.conf) (OLED display, battery reporting, pointing/mouse keys, 60-minute deep sleep)
- **Central (left-half) config**: [config/corne_left.conf](config/corne_left.conf) (peripheral battery level fetching and BLE host proxying)
- **Build matrix**: [build.yaml](build.yaml) (`corne_left` with ZMK Studio over USB/BLE, `corne_right`, and `settings_reset`)

## Keymap

`config/corne.keymap` defines seven 42-key layers with balanced home-row mods (200 ms tapping term, 175 ms quick tap, 125 ms prior idle) and modifier aliases. The six outer-column keys are disabled.

| Index | Layer | Display name | Hold from Base |
| --- | --- | --- | --- |
| 0 | Base | `BAS` | Default |
| 1 | Symbols | `SYM` | Enter or Space |
| 2 | Numbers | `NUM` | G or H |
| 3 | Functions | `FUN` | T or Y |
| 4 | Navigation | `NAV` | Caps Lock |
| 5 | General | `GEN` | Z or period |
| 6 | Mouse | `PTR` | Tab |

### Highlights

- **macOS Caps Lock fix**: The Caps Lock/Navigation thumb key uses a dedicated hold-tap (`caps_nav`, `tap-preferred`, 200 ms) whose tap action (`caps_tap`) holds Caps Lock for 100 ms so macOS does not filter out brief taps, while holding still activates Navigation.
- **Mouse layer (`PTR`)**: Hold the left middle thumb key (`Tab`) to enter the Dilemma-style mouse click and modifier layer (`F` = left click, `S` = right click, `G` = middle click, `D` = Ctrl, `A` = Ctrl+Shift, `Z` = Alt, `X` = Shift, `C` = Alt+Shift, `Esc` = Meh, `W` = Hyper). Tap `Tab` normally to send Tab.
- **Conditional RGB underglow toggle**: On `FUN`, the underglow toggle (`UNDERGLOW_TOGGLE`) expands to `&rgb_ug RGB_TOG` when `CONFIG_ZMK_RGB_UNDERGLOW` is enabled in `config/corne.conf`, and `&none` otherwise.
- **Peripheral battery reporting**: `config/corne_left.conf` enables `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING` and `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_PROXY` so the host OS displays battery percentages for both halves.
- **Deep sleep**: Configured for 60 minutes (`CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=3600000`) to reduce Bluetooth reconnects while preserving battery life.
- **ZMK Studio**: Enabled on `corne_left` (`studio-rpc-usb-uart`, `CONFIG_ZMK_STUDIO=y`). Note that no `&studio_unlock` binding is assigned by default.

## Keymap diagram

![Corne v4 keymap showing all seven layers](docs/corne-keymap.svg)

For dual-function keys, the center label is the tap action and the bottom label is the hold action. Each layer heading has its own color, matching the hold labels on `BAS` and the highlighted activator keys in each destination layer. The `▽` symbol marks a transparent key that inherits its binding from a lower layer.

Regenerate the diagram from the repository root with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) 0.23.0:

```sh
keymap -c docs/keymap-drawer.yaml parse -z config/corne.keymap |
  keymap -c docs/keymap-drawer.yaml draw -k crkbd/rev1 -l LAYOUT_split_3x6_3 -o docs/corne-keymap.svg -
```

## Build & Verification

GitHub Actions builds all three entries in [build.yaml](build.yaml) on push, pull request, and manual dispatch:

1. `corne_left` (`nice_nano_v2`, ZMK Studio enabled)
2. `corne_right` (`nice_nano_v2`)
3. `settings_reset` (`nice_nano_v2`, optional recovery image to clear BLE/split bonds)

After flashing both halves:

- Verify all seven layers (`BAS`, `SYM`, `NUM`, `FUN`, `NAV`, `GEN`, `PTR`), home-row modifiers, Bluetooth/output selection, and bootloader/reset bindings.
- Confirm tapping the left outer thumb key reliably toggles Caps Lock on macOS and holding it activates `NAV`.
- Confirm tapping `Tab` sends Tab and holding `Tab` activates `PTR` (left/right/middle clicks and modifiers).
- Confirm OLED displays show the shortened 3-letter layer names and the host OS reports battery levels for both halves.
