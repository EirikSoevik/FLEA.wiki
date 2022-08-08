# Welcome to the FLEA wiki!

## How does FLEA work?


### Deep learning implementation - segmentation masks

Using MetaAI's state of the art deep learning network, it is relatively easy to implement to the current use case. Using the segmentation mask option, the network detects the outline of fish from input video to allow for midline extraction and subsequent analysis. 

### Midline extraction

The midline is extracted in a simple way, by discretizing the fish segmentation mask into a set number of sections and then simply finding the average x- and y-position of all points in that section. Each point is given coordinates from the pixel position it was gathered from - if the input video is in full HD, 1920x1080, then the top right corner will have coordinates (x,y) = (1920,1080), and the bottom left corner will have coordinates (x,y) = (0,0)

### Midine analysis

This is where the found midlines are analysed, some results are plotted to the console and most are plotted using matplotlib. 