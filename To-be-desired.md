* Optimize color palette for animated GIF

   Animated GIF may contain a global color map and each frame of it can have it's only local color map. This may increase the file size for the image since each color map could be as large as 728 bytes and it's uncompressed. 

   An ideal case is to have only one global color map for all the frames in the animated GIF image. But this may not be feasible or may produce undesirable results. For some kinds of animated GIF images, all the frames may actually contain the same colors such as a moving stick man. In that case, it would be perfect to have a global color map. But in other situations, the frames may have significant different colors.

   One of the method to produce a global color map is to quantize/reduce colors taking all the frames as a whole.