## Adafruit_GFX Layers

New in SmartMatrix Library 4.0 are the "GFX" Layers, which use the [Adafruit_GFX library](https://github.com/adafruit/Adafruit-GFX-Library) for drawing and fonts.  The Layers were written to be mostly backwards compatible with the Background, Indexed, and Scrolling Layers in SmartMatrix 3.x, but there are some key differences.

The GFX Layers are new code that haven't been thoroughly tested or put through their paces by thousands of users, so you may want to wait for a few minor releases after 4.0 to switch if you are looking for reliable code.

You may want to switch to the new layers for the more robust Adafruit_GFX library API including support for larger and custom fonts, plus the new Mono Layer is more CPU efficient than the existing Indexed and Scrolling Layers.

You may not want to switch as the new Mono Layer is less RAM efficient when using large strings and fonts for scrolling, and there's more work involved in deciding how much RAM to allocate to the Layer.

There is now a new `SMLayerBackgroundGFX` layer (equivalent to `SMLayerBackground`) and new `SMLayerGFXMono` layer (equivalent to `SMLayerIndexed` and `SMLayerScrolling` combined). Both layers inherit from Adafruit_GFX, so you can use any of the Adafruit_GFX library functions with the new layers. 

Adafruit_GFX uses `uint16_t` (equivalent to `rgb16` or `rgb565`) to store colors, which is a downgrade if you’re using `rgb24` or `rgb48` in SmartMatrix Library to store your colors, so there are wrapper functions in the layers that take the `rgb24`/`rgb48` color, store it while Adafruit_GFX is doing the drawing, and pass it through to the actual `drawPixel(rgb24)`/`drawPixel(rgb48)` functions.

### Backwards Compatibility

When compiling existing SmartMatrix Library 3.x sketches using FastLED, you will get errors unless you add explicit casts when assigning FastLED’s `CRGB` to `rgb24`.  With the new uint16_t conversions for Adafruit_GFX, the compiler gets confused as to which type we want, even though this sketch doesn’t use the new layers.  See FastLED_Functions for an example.

You will likely notice scrolling text isn't displaying properly if you use long strings with the new scrolling Layer, read on for more details:

### Memory Allocation for Scrolling Layer

Previously, for scrolling text functionality, 1bpp was allocated for the viewable area (`kMatrixWidth*kMatrixHeight`), and each time the scrolling text moved on the screen, the visible text would be redrawn.  This was inefficient in the amount of processor used per scrolling update, and as matrix sizes and fonts are getting larger it was enough to lower the overall refresh rate of the matrix.  Now the string is drawn only once to a buffer sized to fit the string, but if there's not enough RAM allocated at compile time to hold a given string, it will only be partially drawn (from the top down until the allocated RAM is exhausted).  The MultipleTextLayersGfx example is set up to show how to size your Layer to fit the string you want to scroll.

### Getting Started:

1. Install Adafruit_GFX (1.3.0 or later)
  - If you see errors like `error: 'textsize_y' was not declared in this scope`, upgrade Adafruit_GFX to 1.3.0 or later
2. Add `#define USE_ADAFRUIT_GFX_LAYERS` above `#include <SmartMatrix.h>` in your sketch

You can learn more about how the Layers work through the examples:

- MultipleTextLayers: optionally uses Adafruit_GFX layers, improving refresh rate
- FeatureDemo: updated to support GFX Layers, noting that due to the long strings used in the demo, the scrolling text Layer needs more RAM allocated
- FastLED_Functions: add explicit cast from CRGB to rgb24.
- Example Adafruit_Gfx: shows how to use Adafruit_GFX functions with the new layers
- MultipleTextLayersGfx: Improved version of MultipleTextLayers, includes Adafruit_GFX fonts, and shows how to allocate the appropriate amount of space in the layer to display text

-----

_Todo: add a description of the setup code and layer functions here, as well as the utility functions (setRotation, setRefreshRate, setBrightness, getScreenWidth, getScreenHeight, getRefreshRate, getdmaBufferUnderrunFlag, getRefreshRateLoweredFlag, countFPS). Don't need an in depth description of the refresh API._

Some information can be found here, but is out of date:

https://github.com/pixelmatix/SmartMatrix/blob/master/MIGRATION.md

http://docs.pixelmatix.com/SmartMatrix/library.html