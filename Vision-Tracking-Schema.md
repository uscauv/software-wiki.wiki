Vision tracking information will, unless stated otherwise, be represented in the following fashion:
Messages will contain either info for one target (in something like the gate detector where there can only be one), or a list of targets (for things like the direction marker where there can be more than one in an image).
A target will most often be represented with:
* a "targeting coordinate system" coordinate
  * this is a point in the range of [-1,1], where (0,0) is the center of the image, this way it is not dependent on the resolution of the image
* size
  * size is a tuple indicating (width, height) and is in pixels, so it is dependent on the resolution
* distance
  * currently none of the tracking programs output a distance, but this is going to be added later and will be an estimate of the distance to the object (most likely in inches).