There are currently differences in support for some features on different microcontrollers. This page attempts to document those differences.

## Teensy 4
* Daisy-chained HUB75 panels can have Z-shape or C-shape stacking, top-to-bottom or bottom-to-top
* Refresh depth can be 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36, 39, 42, 45, or 48
    * Refresh depths below 24 allow the panel to refresh faster in most cases, but the data storage size in memory is not affected.
* Teensy 4.1 only: background layer buffers can be allocated in [[PSRAM Expansion]] to save fast RAM.
* *Not supported:* [[Multi-Row Panels]] where the panel displays more than two rows at once
* *Not supported:* HUB12 panels

## Teensy 3
* _Todo: Confirm if multi-row support broke C-shape stacking support_
* Refresh depth can be 24, 36, or 48
* [[Multi-Row Panels]] are supported.
* Initial HUB12 support

## Teensy LC
* _Todo: are there differences in support for Teensy LC?_

## ESP32
* _Todo: Which features are supported?_