blacklight offers 2 primary forms of adaptive resolution described in CITE BLACKLIGHT PAPER.
1.) Block-based Adaptive Resolution
2.) Threshold-based Adaptive Resolution

Within threshold-based adaptive res. there is 
a.) Intensity value Threshold
b.) Absolute pixel-to-pixel Intensity Gradient Thresholds
c.) Relative pixel-to-pixel Intensity Gradient Thresholds
d.) Absolute pixel-to-pixel Laplacian Thresholds
e.) Relative pixel-to-pixel Laplacian Thresholds

TEGAN WRITE HERE MORE ABOUT ADAPTIVE RESOLUTION


> adaptive_max_level --> max. number of adaptive levels beyond root

Block-based Adaptive Res. Parameters
> adaptive_num_regions --> number of forced refinement regions

> adaptive_region_k_level --> region k: minimum refinement level

> adaptive_region_k_(x/y)_(min/max) --> region k: left/right boundaries (x) or bottom/top boundaries in the pixel plane in grav. unit

Threshold-based Adaptive Res. Parameters
> adaptive_frequency_num --> index of frequency to use for evaluating refinement

> adaptive_(val/abs/rel)_(grad/lapl)_cut --> absolute (intensity value/gradient/laplacian) minimum for signaling refinement

> adaptive_(val/abs/rel)_(grad/lapl)_frac --> minimum fraction of cells exceeding cut for triggering refinement