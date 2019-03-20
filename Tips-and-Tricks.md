**Peak Shape Inflation**

If you have broad peaks and are getting artifacts in the deconvolution from +/- 1 charge state mistaken assignments, try increasing your peak width. If that works, you can artificially multiply your peak width without disrupting the analysis by using the Peak Shape Inflate parameter in the Advanced > Additional Parameters menu. If you set this parameter to 2, it will double your peak width for deconvolution and reset it after.

Why this works: With larger peak widths you are telling UniDec that a single species should have a bigger footprint in the spectrum. Thus, UniDec can assign more of the intensity from fewer species, which reduces artifacts. 

**Setting Peak Widths**

Use ctrl+W or Tools > Automatic Peak Width to have UniDec set the peak width for you.

To manually set the peak width, use Tools > Peak Width Tool. Use the mouse to zoom in on a single peak. Select the peak shape function you want, and hit the "Fit Peak Shape" button. If you like the fit, hit "Ok" and the main window will update with this parameter. 

