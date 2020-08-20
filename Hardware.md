There are currently differences in support for some features on different microcontrollers. This page attempts to document those differences.

## Teensy 4
* Daisy-chained HUB75 panels can have Z-shape or C-shape stacking, top-to-bottom or bottom-to-top
* Refresh depth can be 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36, 39, 42, 45, or 48
    * Refresh depths below 24 allow the panel to refresh faster in most cases, but the data storage size in memory is not affected.
* Teensy 4.1 only: background layer buffers can be allocated in [[PSRAM Expansion]] to save fast RAM.
* *Not yet supported:* [[Multi-Row Panels]] where the panel displays more than two rows at once
* *Not yet supported:* HUB12 panels

## Teensy 3
* _Todo: Confirm if multi-row support broke C-shape stacking support_
* Refresh depth can be 24, 36, or 48
* [[Multi-Row Panels]] are supported.
* Initial HUB12 support

## ESP32
* ESP32 Platform is not fully supported like Teensy 3 and 4, and there aren't plans to complete all the features
* See [[ESP32 Wiring]]