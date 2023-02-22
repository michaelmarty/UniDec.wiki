# Picking Peaks

After you have deconvolved your data, you will see the deconvolved mass distribution and the deconvolved 2D m/z vs. charge and mass vs. charge plots. The next step is to detect peaks in the deconvolved mass spectrum. There are two key parameters to define a peak:

* _Peak Detection Range (Da)_: The peak detection range specifies the local window to consider when detecting a peak. A peak needs to be the local max within a window of +/- this range to be considered a peak. For example, if you set the window as 10 Da, only peaks within a window of +/- 10 Da will be considered peak. Any other local maximum are ignored. 

* Peak Detection Threshold: The peak detection threshold specifies how tall the relative peak height (normalized to a max spectrum intensity of 1) needs to be to considered a peak. For example, a threshold of 0.1 would mean that any peaks below a 10% max intensity would be ignored. If you set this to 0, any local maximum (within the defined detection range) are counted. 

To pick peaks, simply click the "Peak Detection" button in the red panel, the red button at the top of the controls, or click Ctrl+P. 

# Peak Plots

After picking peaks, you will then see markers appear on the mass distribution indicating the detected mass peaks. These will match to the peak panel on the right. Additional markers will appear on the m/z plot to indicate the charge state peaks for each mass on the raw data. 

Important Note: Markers on the m/z plot are rounded to the nearest data point based on the average mass of the peak and the theoretical m/z for that mass. The actually experimental peak may be different. The average mass reported in the table is the [apex mass](https://pubs.acs.org/doi/full/10.1021/jasms.2c00218), meaning the data point with the highest intensity. This is not the centroid. Thus, it will be rounded to the nearest mass sampling. For example, if the mass is sampled every 10 Da, the mass will be a multiple of 10. Thus, it is not uncommon to see slight deviations from peak center for these markers. It is just an artifact of plotting that can be removed to some degree by using finer mass sampling. 

Finally, it will create a bar chart of the relative peak heights for each peak. 

To see the isolated m/z distribution from each mass peak, simply click the "Plot Peaks" button. It will then create a waterfall plot with the isolated m/z spectrum from each peak. 

# Adjusting the Peak Displays

There are a few key parameters that you can adjust to improve the look of these plots and to get additional information out of your data.

* Peak Normalization: Normally the peak is normalized so that the highest peak is 100 ("Max" normalization mode). If you would like to normalize to the sum, so that the total summed intensity of all peaks is 100, you can select "Total" and then click Peak Detection again. You can also turn off normalization to get the raw intensities of each deconvolved peak. This is especially useful when you turn off data normalization in the [Additional Data Processing Parameters](https://github.com/michaelmarty/UniDec/wiki/Data-Processing). 

* Marker Threshold: 




 