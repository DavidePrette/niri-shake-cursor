# niri-shake-cursor

macOS-style "shake to find cursor" for the [niri](https://github.com/YaLTeR/niri) Wayland compositor.

Shake your mouse rapidly and the cursor temporarily grows larger, making it easy to find on multi-monitor setups. After you stop shaking, the cursor shrinks back to its normal size.

## How it works

1. Reads raw mouse motion events from `/dev/input/` (all mice, trackpads, and trackballs)
2. Detects a shake gesture -- rapid left-right direction reversals within a short time window
3. Temporarily changes `xcursor-size` in your niri config and tells niri to reload
4. Reverts to normal size after 2 seconds of calm

Zero dependencies beyond the Go standard library. Single static binary. ~300 lines of code.

## Requirements

- [niri](https://github.com/YaLTeR/niri) compositor
- Go 1.21+ (to build)
- Linux with evdev (`/dev/input/`)
- Your niri config must have an `xcursor-size` setting in a `cursor {}` block

## Install

```sh
# Build
git clone https://github.com/DavidePrette/niri-shake-cursor.git
cd niri-shake-cursor
go build -o niri-shake-cursor .

# Install to your PATH
cp niri-shake-cursor ~/.local/bin/
```

### Add your user to the `input` group

The daemon needs to read from `/dev/input/` devices:

```sh
sudo usermod -aG input $USER
```

Log out and back in for the group change to take effect.

### Add to niri autostart

In your niri config (e.g. `~/.config/niri/config.kdl`):

```kdl
spawn-sh-at-startup "niri-shake-cursor"
```

### niri cursor config

Make sure your niri config has a cursor block with `xcursor-size`:

```kdl
cursor {
    xcursor-theme "your-cursor-theme"
    xcursor-size 24
}
```

The daemon finds this setting automatically, whether it's in `config.kdl` directly or in an included file like `cfg/misc.kdl`.

## Usage

Once running, just shake your mouse quickly left-right. The cursor will grow to 48px and shrink back after 2 seconds.

Run manually for testing:

```sh
niri-shake-cursor
```

You'll see log output like:

```
17:10:20 Using config file: /home/user/.config/niri/cfg/misc.kdl
17:10:20 Found pointing device: /dev/input/event9 (Logitech USB Laser Mouse)
17:10:20 Found pointing device: /dev/input/event15 (ELAN0412:00 04F3:316F Mouse)
17:10:20 Listening on: /dev/input/event9
17:10:20 Listening on: /dev/input/event15
17:10:38 Shake detected! Enlarging cursor.
17:10:44 Shrinking cursor back to normal.
```

## Tuning

Edit the constants at the top of `main.go` to adjust behavior:

| Constant | Default | Description |
|---|---|---|
| `shakeWindow` | 500ms | Time window for detecting direction reversals |
| `minReversals` | 3 | Number of direction changes needed to trigger |
| `minTotalDist` | 200 | Minimum total mouse distance (in device units) within the window |
| `minSegmentDist` | 30 | Minimum distance in one direction before a reversal counts |
| `normalSize` | 24 | Normal cursor size (should match your niri config) |
| `largeSize` | 48 | Enlarged cursor size when shaking |
| `shrinkDelay` | 2s | How long the cursor stays large after shaking stops |

## How the shake detection works

The algorithm maintains a sliding window of recent X-axis mouse motion events:

1. Each mouse movement sample records its timestamp and X-axis delta
2. Samples older than `shakeWindow` (500ms) are pruned
3. Within the window, direction reversals are counted -- but only when the mouse has moved at least `minSegmentDist` pixels in one direction before changing (this filters out normal jitter)
4. If there are 3+ reversals with 200+ total pixels of movement, it's a shake

This approach reliably distinguishes intentional shaking from normal mouse usage.

## License

MIT
