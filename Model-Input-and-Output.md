Input: Numpy array

Channels: RGB

Dimensions: 1 x 120 x 160 x 3 
- corresponds to an image of 160x120 pixels, RGB
- Keras requires a four-dimensional array as input, hence the extra dim in front

Value Range (for each channel, not yet implemented): [-1, 1]
- -1 equals to 0 in the 0-255 scale
- 1 equals to 255 in the 0-255 scale