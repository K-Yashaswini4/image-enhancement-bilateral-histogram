# Image Enhancement: Bilateral Filtering and Histogram Equalization

MATLAB code for two image enhancement methods. The first is a bilateral filter written without toolbox filtering functions. The second is a comparison of global and local (adaptive) histogram equalization.

Course assignment, CS 663 (Digital Image Processing), IIT Bombay.

## Bilateral filter (`mybilateralfilter.m`, `Q7.m`)

`mybilateralfilter.m` computes each output pixel as a weighted average of its neighbourhood. The weights combine spatial distance (controlled by $\sigma_s$) and intensity difference (controlled by $\sigma_r$), so the filter smooths noise while keeping edges.

`Q7.m` applies the filter to the Barbara and Kodak test images after adding Gaussian noise with $\sigma = 5$ and $\sigma = 10$. It uses three parameter settings, $(\sigma_s, \sigma_r) \in \{(2, 2), (0.1, 0.1), (3, 15)\}$, to show how each parameter shifts the balance between smoothing and edge preservation.

## Global and local histogram equalization (`Q8.m`)

Two low-contrast images are processed with global equalization (`histeq`) and with adaptive equalization (`adapthisteq`), using tile grids of 7 x 7, 31 x 31, 51 x 51 and 71 x 71. Comparing the results side by side shows how the neighbourhood size trades local detail against noise amplification.

## Running

Place `barbara256.png`, `kodak24.png`, `LC1.png` and `LC2.jpg` in the working folder and run `Q7.m` or `Q8.m` in MATLAB. The Image Processing Toolbox is required.
