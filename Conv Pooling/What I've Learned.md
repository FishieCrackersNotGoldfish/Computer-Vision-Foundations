In this lab I built the forward and backward passes of a 2D convolution layer and a max-pooling layer, first with plain loops (so every index is visible), then vectorized with `im2col`. I verify everything with numerical gradient checks, and finish by training a tiny CNN built from my own layers.

Below are my learning take-aways:

1. Parameters and compute are very different quantities. ResNet's first conv has about 9 thousand parameters but about 118 million MACs per image. Conv layers are cheap in memory and expensive in compute, because the same few weights are reused at every position.
2. Each output value is a dot product between one filter and one patch of the input, summed across all channels, plus a bias. Deep learning "convolution" is really cross-correlation, because the kernel is not flipped.
3. There are three gradients, each with a simple meaning. db sums the upstream gradient, dw collects the input patches each output saw, and dx spreads the filter back into the patches. Windows overlap, so dx must accumulate with += rather than assign. dx is the gradient of the unpadded input, so the padding has to be cropped off. A numerical gradient check verifies a backward pass without needing a reference implementation.
4a. Max pooling has no parameters, and its backward pass routes the gradient only to the element that won.
4b.Overlapping windows can pick the same winner, so accumulation is needed here too.
4c.Ties are a real design decision. Picking one winner and splitting evenly are both valid subgradients.
5. col2im must sum where windows overlap, and the dot-product (adjoint) test proves it is the exact transpose of im2col.
6. When windows don't overlap, a plain reshape exposes them and removes every loop. The same trick doesn't generalize to overlapping windows, which is why the general case goes through im2col.
7. Small layers compose into a network, and a gradient check on the whole network catches interface bugs between layers. A tiny network is enough for a gradient check, since the layer logic is the same at any size.