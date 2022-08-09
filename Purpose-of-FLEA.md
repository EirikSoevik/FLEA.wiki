# Availability

To the extent of knowledge of the author, up until now no tool such as FLEA has been available to the scientific community. Advances in hydrodynamics can yield substantial boosts in shipping, economics and society at large. As technology advances, we steadily come closer to being able to mimic biologic locomotion such as fish body/caudal fin propulsion. By presenting this tool for all to use, the hope is that it's ease of use will allow others to analyse fish locomotion with higher efficiency. 

How does FLEA work?
Deep learning implementation - segmentation masks
Using MetaAI's state of the art deep learning network, it is relatively easy to implement to the current use case. Using the segmentation mask option, the network detects the outline of fish from input video to allow for midline extraction and subsequent analysis.

Midline extraction
The midline is extracted in a simple way, by discretizing the fish segmentation mask into a set number of sections and then simply finding the average x- and y-position of all points in that section. Each point is given coordinates from the pixel position it was gathered from - if the input video is in full HD, 1920x1080, then the top right corner will have coordinates (x,y) = (1920,1080), and the bottom left corner will have coordinates (x,y) = (0,0)

Midine analysis
This is where the found midlines are analysed, some results are plotted to the console and most are plotted using matplotlib.
