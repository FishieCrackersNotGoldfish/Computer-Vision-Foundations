# Computer Vision Foundations
 
Hands-on labs that build core computer vision skills from first principles: image processing with OpenCV, and convolutional neural network layers implemented from scratch in NumPy.
 
 
---
 
## Goal
 
I am a M.S. Artificial Intelligence student preparing for an AI engineer role with a computer vision focus. Frameworks like PyTorch make it easy to build models without understanding what happens inside them. These labs are my deliberate effort to close that gap.
 
The principle behind every lab: **implement it by hand, verify it rigorously, then optimize it.** Each lab starts with slow, readable code, checks it against known answers, independent references, and numerical gradient checks, and only then moves to faster implementations.
 
## Labs
 
| Lab | Focus | What I built |
|---|---|---|
| [OpenCV Image Basics](./opencv_image_basics_lab/) | Image representation and classical image processing | Color space conversions, color segmentation, resizing and cropping utilities, 2D filtering written from scratch, Sobel gradients, Canny edge detection, and a reusable edge-detection pipeline |
| [Convolution and Pooling in NumPy](./conv_pooling_numpy_lab/) | The mechanics of CNN layers | Conv and max-pool forward and backward passes with loops, a vectorized `im2col` version, and a small CNN trained end to end using only my own layers |
 
### Want the details?
 
Each lab folder contains a **`What I've Learned.md`** file with an in-depth write-up of the concepts, mistakes, and insights from that lab:
 
- [OpenCV Image Basics: What I've Learned](./opencv_image_basics_lab/What%20I've%20Learned.md)
- [Convolution and Pooling in NumPy: What I've Learned](./conv_pooling_numpy_lab/What%20I've%20Learned.md)
## Key Takeaways
 
**Image processing (OpenCV)**
- Images are `uint8` arrays in BGR order. Mixing up channel order, array shape `(h, w)`, and `cv2.resize`'s `(w, h)` argument are common sources of bugs, and I built checks to catch them.
- HSV separates color from brightness, which makes color segmentation more robust to lighting. Red needs two hue ranges because hue wraps around.
- A NumPy crop is a view, not a copy, so editing it silently modifies the original image.
- Filtering is cross-correlation. I implemented it by hand and matched `cv2.filter2D`, including with asymmetric kernels.
- Sobel gradients are signed, so they must be computed in a floating-point depth. Unsigned output discards roughly half the edge information.
- Canny improves on thresholded Sobel through non-maximum suppression (thin edges) and hysteresis thresholding (connected edges).
**CNN layers from scratch (NumPy)**
- Convolution cost is dominated by compute, not parameters. A single ResNet-style first layer has under 10 thousand parameters but about 118 million multiply-accumulates per image.
- Backpropagation through convolution has three parts, each with a clear meaning: `db` sums the upstream gradient, `dw` collects the input patches, and `dx` spreads filters back into overlapping windows, which requires accumulation and cropping padding.
- `im2col` turns convolution into one matrix multiplication. It ran over 100x faster than my loop version at the cost of roughly `KH x KW` times more memory, a trade-off real libraries address with techniques such as implicit GEMM.
- Correctness was verified with numerical gradient checks, hand-computed examples, an independent SciPy reference, and an adjoint test proving `col2im` is the exact transpose of `im2col`.
- Gradient checks should run in `float64`, with norm-based relative error so near-zero entries do not cause false alarms.
## Skills Demonstrated
 
- Python, NumPy, OpenCV, Matplotlib, SciPy
- Implementing and debugging backpropagation by hand
- Vectorization and performance benchmarking
- Test-driven numerical code: gradient checking, reference implementations, shape and invariant assertions
- Clear technical documentation of what was learned
## Repository Structure
 
```
Computer-Vision-Foundations/
├── opencv_image_basics_lab/
│   ├── opencv_image_basics_lab.ipynb
│   └── What I've Learned.md
├── conv_pooling_numpy_lab/
│   ├── conv_pooling_numpy_lab.ipynb
│   └── What I've Learned.md
└── README.md
```
 
## Running the Labs
 
```bash
git clone https://github.com/FishieCrackersNotGoldfish/Computer-Vision-Foundations.git
cd Computer-Vision-Foundations
pip install numpy matplotlib opencv-python scikit-image scipy jupyter
jupyter notebook
```
 
Optional: `pip install ipywidgets` enables the interactive threshold sliders in the OpenCV lab.
 
Each notebook is self-contained and generates its own sample data, so no downloads are needed.
 
## What's Next
 
This repository is the foundation for a larger computer vision portfolio. Planned next steps include a CNN and Vision Transformer built from scratch, an ablation study, a paper reproduction, and a deployed demo.
 
