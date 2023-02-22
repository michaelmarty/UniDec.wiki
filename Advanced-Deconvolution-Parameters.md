# Overview

The basic [Basic Deconvolution Parameters page](https://github.com/michaelmarty/UniDec/wiki/Deconvolution-Parameters) and the [Quick Controls page](https://github.com/michaelmarty/UniDec/wiki/Quick-Controls) discussed some of the key parameters UniDec uses for deconvolution. These are great features and are good enough in the majority of cases. However, there are a range of other useful tricks that we can use for improving deconvolution, especially in tricky cases. These are found in the Advanced Deconvolution Parameters yellow tab on the main control panel. 

# Detailed Peak Shape Controls

As described in the [Quick Controls page](https://github.com/michaelmarty/UniDec/wiki/Quick-Controls) page, the peak width defined for the deconvolution can be a very important aspect of the deconvolution. There are tools for detecting the peak width (see the Quick Controls page). Here, you can manually edit the peak FWHM and the peak shape. The [Gaussian](https://en.wikipedia.org/wiki/Gaussian_function) and [Lorentzian](https://en.wikipedia.org/wiki/Cauchy_distribution) peak shapes are standard. The "Split G/L" has a Gaussian peak shape on the low mass side and a Lorentzian peak shape on the high mass side. They are matched to be symmetric at the half maximum, but the Lorentzian tail will then extend further at higher mass. This asymmetric peak simulates adduction common in native MS.

# Detailed Quick Control Parameters

Next, you can precisely control the Beta, Charge Smooth Width, Point Smooth Width, and Mass Smooth Width that are operated by the quick controls. There are a few hidden features here that may be worth exploring. Using negative values for the Mass and Charge Smooth Widths will use a different smoothing function for the mass and charge smoothing/filtering (see [How does UniDec Work?](https://github.com/michaelmarty/UniDec/wiki/How-does-UniDec-work)). The positive values use a log mean filter. Negative values use a Gaussian filter. The negative values can be very useful when there is a broad charge or mass distribution. Feel free to explore!

# Iterations, Transform, and Adduct Mass

Next, you can limit the number of iterations on the algorithm. UniDec will naturally stop if it reaches a sufficient convergence, but you can force it to stop sooner by lowering this. It will likely speed things up, but it may sacrifice deconvolution quality. 

The m/z to Mass transformation controls how the UniDec converts the m/z axis (which can be linear or nonlinear, see [Data Processing](https://github.com/michaelmarty/UniDec/wiki/Data-Processing)) into the linear mass axis. It can "Integrate" all the m/z bins into the nearest mass bin, which works well if the mass data is undersampled compared to the m/z data. It can also "Interpolate" the m/z axis and find the interpolated value for each mass as it is projected back on the m/z axis, which works well if the mass data is oversampled compared to the m/z data. In other words, the integration is forward looking to force m/z into mass space. The interpolation is backward looking to force the mass space back into the m/z space. The "Smart" mode automatically senses whether the mass is over or under sampled compared to m/z and selects the appropriate option. It actually operates on a point-by-point basis, so it can interpolate part of the spectrum and integrate another part depending on the sampling rate in m/z. The only reason to not use "Smart" mode would be if you wanted to be highly quantitative and force integration. In integration mode, the area under the spectrum will be perfectly preserved. 

Finally, the Adduct Mass setting described the mass of the electrospray adduct. In positive mode, this is almost always a proton. In negative mode, it should be the negative mass of a proton. There is a button below this to select negative mode, which just automatically sets this value. If you are using crazy sodium adduct samples or something, you could adjust this, but most users will only use plus or minus protons. 

# Manual Mode, Mass Limiting, and Native Charge

