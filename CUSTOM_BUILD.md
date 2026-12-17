# Local animation build

Base: Rift v0.8.1 (`b5cf5c7`). Changes are committed on the `local/combined-animations` branch.

Integrated contributions:

- https://github.com/acsandmann/rift/pull/600 — workspace slides, per-window interruption timing, parked-window handling (Trap101, head e68e9a6).
- https://github.com/acsandmann/rift/pull/666 — continuously interpolated resize dimensions and smoother default easing (balazshevesi, head a030b51).
- https://github.com/acsandmann/rift/pull/657 — selectable easing curves, display-rate sampling and refresh-rate requests (cwklurks, head 84bc108).

The workspace implementation was ported onto v0.8.1's global workspace IDs,
frame-authority fencing, display constraints, force-frame support and IPC tests.
The combined default `ease_in_out` uses the resize PR's smoothstep curve;
`ease_in_out_circ` explicitly selects the former circular curve. All configured
curves also apply to workspace slides. Interrupted motion retains the workspace
PR's ease-out behavior.

The file loader requires explicit animation settings, fails if the source file
is missing, rejects unknown keys through the native parser, and prints the
resolved configuration before starting. `rift --check-config --config PATH`
checks the configuration without starting a second window manager.

Build: `cargo build --locked --release`
Tests: `cargo test --locked --lib`

`animation_allow_in_low_power_mode` is explicit in the config; setting it to
`true` prevents Rift from suppressing requested animations when on battery.

## Local configuration and verification

Trial configuration: `~/.config/rift/custom-animations.toml`. It preserves the
ported bindings, app rules, 20-point inner gaps, 20-point side/bottom outer gaps,
15-point extra top gap on the built-in screen, and fullscreen within gaps.
The Homebrew binary and `~/.config/rift/config.toml` are retained for rollback.

The combined library suite reports 923 passing tests. The two failing tests,
`display_churn_while_claimed_rehomes_the_window_on_release` and
`hidden_window_can_move_to_another_native_space_without_staying_pinned_to_old_display`,
also fail when run against untouched v0.8.1. The workspace, resize, easing and
low-power override regression tests pass.

Fullscreen now exits when focus leaves its branch in the traditional layout.
Keyboard navigation and native focus notifications restore tiled geometry, including
outer gaps; focusing the same window keeps fullscreen. Focusing a floating window
also clears the tiled fullscreen branch. Other workspaces retain their layouts.
Validation: all 245 layout-engine tests pass, including regression checks for
keyboard focus, native focus notifications, and both fullscreen modes.

The `join-with` operation in `~/.config/rift/scripts/aerospace-compat.py` adapts
Rift's directional join to AeroSpace's perpendicular split convention. The
Command–Option direction bindings, service-mode joins, and Alt–Q layout sequence
use it in both user configs. It retains the focused window and leaves boundary
joins unchanged. Successful joins rebalance the layout so a joined pair counts
as one sibling container instead of retaining two accumulated outer shares.
Three-window live checks produced 825/825 px columns and 510/509 px rows.
Live checks passed for all four directions; this binding change
requires only a config reload.

WhatsApp call windows are explicitly admitted with a targeted app/title rule
(`manage = true, floating = true`). The call is an AXStandardWindow excluded by
normal heuristics, rather than a modal dialog. It receives normal workspace
ownership instead of remaining visible across every virtual workspace.
Option–H/J/K/L invoke `focus-direction` in the compatibility helper: when floats
exist in the current workspace it chooses a directional spatial neighbor among
floating and tiled windows. With no floats it delegates to Rift's native tree
navigation. This is spatial navigation, not a reproduction of AeroSpace's exact
floating-node insertion algorithm. Live checks verified focus into and out of
the WhatsApp call, offscreen parking on workspace changes, and retaining floating
classification after moving the call between workspaces.

The custom build is managed at login by
`~/Library/LaunchAgents/git.acsandmann.rift.plist`. Restart that service rather
than starting another window manager:

```sh
launchctl kickstart -k "gui/$(id -u)/git.acsandmann.rift"
```

Two Rift processes are expected: the window manager and its `--recover-windows`
child, which restores parked windows when the manager exits or crashes.

For an unmanaged run, first unload the login service and stop any remaining Rift instance:

```sh
./target/release/rift --check-config --config "$HOME/.config/rift/custom-animations.toml"
./target/release/rift --restore --config "$HOME/.config/rift/custom-animations.toml"
```

To return to the stock binary, quit the custom instance and run:

```sh
/opt/homebrew/bin/rift --restore --config "$HOME/.config/rift/config.toml"
```


General native floating-window support adds the `native_floating` app-rule matcher.
The active custom config explicitly enables it with:

```toml
{ native_floating = true, manage = true, floating = true }
```

It recognizes standalone AXFloatingWindow panels, document windows at ordinary
floating window levels, and document windows marked to appear on all native Spaces.
Normal document windows remain tiled; menus, popovers, attached sheets, and modal
windows remain excluded. Non-modal standalone floating panels are no longer
classified as native modal/transient blockers. Existing Option–H/J/K/L spatial
navigation applies to these windows after admission, and workspace movement uses
Rift's normal ownership and parking.

Validation: 929 library tests pass. The remaining failure,
`ax_reclassification_updates_blocking_and_preserves_native_only_identity`, also
fails on the exact pre-change source snapshot. Config parsing rejects unknown
keys and non-boolean matcher values. The optimized release build and active
config are installed. Live testing of the generalized matcher is pending renewed
macOS Accessibility permission for the rebuilt executable; the targeted WhatsApp
focus, workspace parking, and move behavior was verified before this rebuild.


Unlock workspace restoration is owned by `~/.config/rift/scripts/lock-watchdog.sh`.
It requests the previous workspace once, briefly waits for the queued switch while
bindings remain locked, and then returns to the default binding mode. It does not
arm `/tmp/aerospace-lock-pending-restore`. The event bridge no longer runs the old
restore guard on ordinary focus/workspace events; its compatibility script only
clears legacy pending state. This avoids a pending target surviving a dropped
nested bridge callback and overriding subsequent intentional workspace changes.
A watchdog also verifies its recorded lock-window ID before touching session state.
Validation covered delayed restoration, non-settling restoration, restore-time IPC
failure, stale watchers from a prior session, and live workspace changes with a
synthetic stale restore marker. The live test restored the prior workspace/focus.
