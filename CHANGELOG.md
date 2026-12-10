# Changelog

# Unreleased

- `HoldShowsRipple = false` turns off the ring that shows when a hold hands the press to a widget ([#2](https://github.com/pthom/imgui_touch/issues/2)).
- The README names the settings that turn off a gesture.
- A panel drawn over a widget that takes the drags (a child window, drawn after it) gets the finger: a swipe scrolls its list. The widget under it took the press, and the list did not move.

# v0.1.1 (2026-12-01)

- A second finger cancels the long press. A pinch with the thumb still opened the context menu when the fingers lifted.
- The tests build with GCC and MSVC (a missing include).
- The README shows the gestures in a video.

Dear ImGui Bundle includes imgui_touch since [v1.93.100](https://github.com/pthom/imgui_bundle/releases/tag/v1.93.100), with Python bindings (`imgui_bundle.imgui_touch`).

# v0.1.0 (2026-11-26)

The first version, as a library of its own. It was Hello ImGui's touch layer, then a part of [imgui_kit](https://github.com/pthom/imgui_kit).
