# VDA IR Remote Card

A Lovelace card for Home Assistant that provides a beautiful remote control interface for your IR-controlled devices.

## What This Does

The Remote Card gives you a touch-friendly remote control for any device managed by VDA IR Control:

- **Device Selection** - Quick dropdown to switch between your controlled devices
- **Device Groups** - Control multiple devices with a single power button
- **Power Controls** - Power on/off with visual feedback
- **Volume Controls** - Volume up/down and mute
- **Navigation** - D-pad navigation with select button
- **Quick Actions** - Customizable buttons for frequently used commands
- **All Commands** - Access every command in your device profile
- **HDMI Matrix** - Integrated input selection for linked matrix switches
- **Global Favorites** - Shared channel presets across all DTV sources with in-card editing
- **HA Device Support** - Control Apple TV, Roku, DirecTV, and other HA remote entities

## Part of the VDA IR Control Ecosystem

This card is one component of the complete VDA IR Control system:

| Repository | Purpose | Required |
|------------|---------|----------|
| [vda-ir-control](https://github.com/vda-solutions/vda-ir-control) | Home Assistant Integration | Yes |
| [vda-ir-control-admin-card](https://github.com/vda-solutions/vda-ir-control-admin-card) | Admin/Management Card | Yes |
| **vda-ir-remote-card** | Remote Control Card (this repo) | Optional |
| [vda-ir-firmware](https://github.com/vda-solutions/vda-ir-firmware) | ESP32 Firmware | Yes |
| [vda-ir-profiles](https://github.com/vda-solutions/vda-ir-profiles) | Community IR Profiles | Optional |

## Installation

### Via HACS (Recommended)

1. Open HACS
2. Click the menu icon and select **Custom repositories**
3. Add: `https://github.com/vda-solutions/vda-ir-remote-card`
4. Type: **Dashboard**
5. Click **Add**
6. Download "VDA IR Remote Card"
7. Hard refresh browser (Ctrl+Shift+R)

### Manual Installation

1. Download `vda-ir-remote-card.js` from the [latest release](https://github.com/vda-solutions/vda-ir-remote-card/releases)
2. Copy to your `config/www/` folder
3. Add the resource in Lovelace:
   - Go to **Settings** → **Dashboards** → **Resources**
   - Add `/local/vda-ir-remote-card.js` as JavaScript Module

## Usage

Add the card to your dashboard:

```yaml
type: custom:vda-ir-remote-card
```

### Card Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `device_id` | string | none | Pre-select a specific IR device |
| `group_id` | string | none | Pre-select a device group |
| `name` | string | device name | Custom display name |
| `quick_buttons` | list | [] | List of command IDs for quick access buttons |

### Example Configurations

**Single Device:**
```yaml
type: custom:vda-ir-remote-card
device_id: living_room_tv
quick_buttons:
  - power
  - volume_up
  - volume_down
  - mute
```

**Device Group:**
```yaml
type: custom:vda-ir-remote-card
group_id: all_tvs
name: All TVs
```

## Features

### Device Groups
Create groups of devices in the Admin Card and control them together. The group card displays a compact view with a power button that sends commands to all member devices with configurable delay.

### Adaptive Layout
The remote automatically shows relevant controls based on your device type:
- **TV**: Channel controls, input selection
- **Soundbar**: Volume focus, sound modes
- **Streaming**: Playback controls, home button
- **AV Receiver**: Input selection, audio modes

### HDMI Matrix Integration
If your device is linked to an HDMI matrix, the remote shows a compact header with power button and input dropdown for quick control.

### Now Playing
When a card's source is a Home Assistant media player (a DirecTV box, Apple TV, Roku, etc.),
the remote shows a compact strip with the current title, channel, and artwork where the
source provides one.

This requires the source device to have `media_player_entity_id` set, and it only appears
once the card has resolved a source — for matrix-fed devices that means an input mapped to
that source is selected. Devices with no media player mapped show nothing.

### Dynamic Power Button
Serial devices that expose a `query_power` command show a single power button reflecting the
device's real state — "<Name> Off" while it is on, "<Name> On" while it is off.

This needs a **response pattern** on the `query_power` command so the integration can parse
the device's reply into a `power` state. Without one, power state stays `unknown` and the card
falls back to separate On and Off buttons, which always work.

Example for Epson projectors (ESC/VP21 — `PWR?` replies `PWR=01`):

```json
{
  "pattern": "PWR=(\\d+)",
  "state_key": "power",
  "value_group": 1,
  "value_map": {"00": "off", "01": "on", "02": "on",
                "03": "off", "04": "off", "05": "off"}
}
```

`02` is warmup and `03` cooldown, so the button stays honest mid-transition.

> **Note:** the integration builds serial coordinators once and does not rebuild them on a
> config-entry reload, so adding or changing a response pattern requires a full Home Assistant
> restart before it takes effect.

### Quick Buttons
Configure quick access buttons in the card editor. Select from available commands in your device profile using the checkbox interface.

### Touch-Friendly Design
Large buttons with visual feedback make it easy to use on tablets and phones. All icons use crisp SVG graphics for any screen size.

## Requirements

- Home Assistant 2023.1 or newer
- [VDA IR Control Integration](https://github.com/vda-solutions/vda-ir-control) v1.6.0 or newer
- At least one controlled device configured via the Admin Card

## Changelog

### v1.9.22
- Button presses respond instantly: feedback is shown in place instead of rebuilding the card, and taps are no longer swallowed by re-renders
- Commands pressed in quick succession are spaced out instead of silently dropped (fixes missing channel digits)
- Buttons no longer shift: the now-playing strip keeps its space and the group power message floats over the card
- Projector cards only redraw when the polled power state changes
- Stacked layout for phones and portrait tablets (landscape tablet layout unchanged)
- Expired access tokens are refreshed before API calls, with one retry on 401
- Fixed saving favourites (called a cache method that did not exist)

### v1.9.21
- Serial devices with `query_power` no longer show a single power button hardwired to `power_on`
  when live power state is unavailable — the no-state, disconnected, and unknown cases now render
  explicit On and Off buttons, so a projector can always be switched off
- The state-driven toggle is unchanged when power state is actually known

### v1.9.19
- **Now Playing** - show title, channel, and artwork for HA media player sources
- Fixed the direct device-select path reading `media_player_entity` instead of the
  integration's `media_player_entity_id`, which left the entity unresolved
- Escape media title, channel, and artwork URL before rendering

### v1.9.16
- Single state-driven power button for serial devices that expose `query_power`
  (see [Dynamic Power Button](#dynamic-power-button) — needs a response pattern configured)

### v1.9.x
_Filed under a "v2.0.0" heading that was never released; these shipped across the 1.9.x releases._

- **Global Favorites** - Channel presets shared across all DTV sources
- **In-card Favorites Editor** - Add, edit, and delete favorites directly from the remote
- **Cross-card Sync** - Favorites update instantly across all remote cards
- **iPad Landscape Layout** - Optimized layout for landscape iPad displays
- **HA Device Remote** - Full remote controls for DirecTV, Apple TV, Roku, and other HA remote entities

### v1.9.0
- Dedicated projector screen remote layout with Up/Down/Stop controls
- Bump buttons for fine screen positioning (80ms pulses)
- Down button uses device-configured delay timing
- Screen linking integration with trigger devices

### v1.8.0
- Serial device remote support
- HA Remote device support (Apple TV, Roku, etc.)
- Improved group power commands with fallback support

### v1.7.0
- Enhanced device type detection
- Network device improvements
- Bug fixes for command sending

### v1.6.0
- Added Device Groups support with group power control
- Compact card layout with inline power button and input dropdown
- Quick buttons now configurable via checkbox selection
- All icons converted to SVG for crisp display
- Improved vertical alignment and spacing

## License

MIT License - See [LICENSE](LICENSE) for details.


---

**VDA Solutions LLC** — [info@vdasolutionsny.com](mailto:info@vdasolutionsny.com)