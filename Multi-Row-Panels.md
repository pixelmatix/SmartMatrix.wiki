_Todo: information about how to use Multi-Row panels_

The standard type of HUB75 panel displays two rows at once, using address lines to select the rows. For example, a "1/8 scan" 32x16 panel uses three address lines (ABC) to select 8 possible addresses, and displays two rows for each address, for a total of 16 rows.

However, some HUB75 panels are sold that display more than two rows at once, such as a "1/4 scan" 32x16 panel, which uses two address lines (AB) to select 4 possible addresses, and displays four rows for each address, also for a total of 16 rows. These panels are generally brighter, but driving them is more complicated and the layout of pixels is not standardized.




* Support for multi-row-mapped panels: these are typically large panels that light up multiple rows per color channel for a brighter output overall.  e.g. a P10 32x16 /4 scan panel, which would light up two rows per color channel, doubling the brightness vs a P10 32x16 /8 scan panel.  See `MultiRowRefreshMapping.ino` sketch for more details on how to find out what mapping your panel has, and how to a new one if SmartMatrix Library doesn't already have a mapping.


_Todo: are they supported for all other microcontrollers?_