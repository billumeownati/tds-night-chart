# GA6 Revenue Data Extraction
The chart page opened from GA6 stores exact revenue values as base64-encoded PNG images in an inline script.
The values were extracted by decoding these images, segmenting them into digits, and mapping the bitmaps to numbers.
