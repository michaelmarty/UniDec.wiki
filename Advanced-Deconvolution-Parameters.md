# Overview

The basic [Basic Deconvolution Parameters page](https://github.com/michaelmarty/UniDec/wiki/Deconvolution-Parameters) and the [Quick Controls page](https://github.com/michaelmarty/UniDec/wiki/Quick-Controls) discussed some of the key parameters UniDec uses for deconvolution. These are great features and are good enough in the majority of cases. However, there are a range of other useful tricks that we can use for improving deconvolution, especially in tricky cases. These are found in the Advanced Deconvolution Parameters yellow tab on the main control panel. 

# Detailed Peak Shape Controls

As described in the [Quick Controls page](https://github.com/michaelmarty/UniDec/wiki/Quick-Controls) page, the peak width defined for the deconvolution can be a very important aspect of the deconvolution. There are tools for detecting the peak width (see the Quick Controls page). Here, you can manually edit the peak FWHM and the peak shape. The [Gaussian](https://en.wikipedia.org/wiki/Gaussian_function) and [Lorentzian](https://en.wikipedia.org/wiki/Cauchy_distribution) peak shapes are standard. The "Split G/L" has a Gaussian peak shape on the low mass side and a Lorentzian peak shape on the high mass side. They are matched to be symmetric at the half maximum, but the Lorentzian tail will then extend further at higher mass. This asymmetric peak simulates adduction common in native MS.

# Detailed Quick Control Parameters

Next, you can precisely control the Beta, Charge Smooth Width, Point Smooth Width, and Mass Smooth Width that are operated by the quick controls. There are a few hidden features here that may be worth exploring. Using negative values for the Mass and Charge Smooth Widths will use a different smoothing function for the mass and charge smoothing/filtering (see [How does UniDec Work?](https://github.com/michaelmarty/UniDec/wiki/How-does-UniDec-work)). The positive values use a log mean filter. Negative values use a Gaussian filter. The negative values can be very useful when there is a broad charge or mass distribution. Feel free to explore!


