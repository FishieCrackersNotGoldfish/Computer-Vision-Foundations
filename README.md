I played with a small, tested toolkit for: loading images, converting color spaces, resizing, cropping, blurring, and detecting edges. Below are my take-aways:

1. `cv2.imread` returns a NumPy array of shape `(height, width, channels)` with dtype `uint8` (values 0 to 255). The channel order is **B, G, R**, while Matplotlib expects RGB. 
2a. *Grayscale* collapses color to brightness. *HSV* separates **H**ue (which color), **S**aturation (how vivid), and **V**alue (how bright), which makes color-based segmentation more robust to lighting. In OpenCV's 8-bit images, hue runs from **0 to 179** (degrees divided by 2), while S and V run from 0 to 255, and the hue circle runs from 0-360°.
2b. HSV separates color from brightness. In a shadow, a red object’s hue often stays roughly the same while its value (brightness) drops. In RGB, all three channel values change with the lighting, which can make fixed color thresholds less reliable. HSV makes it easier to threshold by hue while allowing some variation in brightness.
3. Square inputs are favored by neural networks. Use letterbox on images to pad sides and have square data. Detection models like YOLO use this.
4a. Blur is just a kernel that averages neighbors:
- **Box blur:** equal weights
- **Gaussian blur:** weights fall off with distance, controlled by sigma
- **Median blur:** not a kernel at all; it takes the median of the neighborhood
The larger the kernel size, the greater the blur. 
4b. A 2D Gaussian kernel is separable.
4c. Correlation applies the kernel as written; convolution flips it horizontally and vertically before applying it. Correlation measures similarity and template matching, convolution conducts image filtering (blurring, sharpening, edge detection)
