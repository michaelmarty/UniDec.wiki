| Python Name         | C Name             | GUI Label        | Description                                               |
|---------------------|--------------------|-----------------------------------------------------------|
| version             | version            | N/A |    UniDec version number                                     |
| imflag              | imflag             | N/A | Flag for whether data is ion mobility data                |
| cdmsflag            | cdmsflag           | N/A | Flag for if data is CD-MS data                            |
| infname             | input              | N/A | Input file name                                           |
| outfname            | output             | N/A | Output file name                                          |
| numit               | numit              | Maximum # of iterations | Number of iterations                                      |
| numz                | numz               | N/A | Number of charge states                                   |
| endz                | endz               | Charge Range | Ending charge state                                       |
| startz              | startz             | Charge Range | Starting charge state                                     |
| zzsig               | zzsig              | Charge Smooth Width | Charge state peak width                                   |
| psig                | psig               | Point Smooth Width | Parameter for width used in point smoothing (not main FWHM)     |
| beta                | beta               | Beta | Beta parameter for softmax artifact reduction                                             |
| mzsig               | mzsig              | Peak FWHM (Th) | m/z peak width (FWHM)                                            |
| psfun               | psfun              | Peak Shape Function | (0=Gaussian, 1=Lorentzian, 2=Split G/L)                                       |
| psfunz              | zpsfn              | Charge Peak Shape Function | Same as above but for CD-MS data.                                 |
| discreteplot        | discreteplot       | Discrete Plot | Flag creates faster but blocky looking plots (GUI only)                  |
| smashflag           | smashflag          | Remove Noise Peaks | Flag for whether to smash certain range of the data out (see smashlist)       |
| massub              | massub             | Mass Range | Upper bound for mass                                      |
| masslb              | masslb             | Mass Range | Lower bound for mass                                      |
| msig                | msig               | Mass Smooth Width | Mass smooth width used when oligomer mass is set. Toggle is 0 or 1 but can be manually set, including to negative values, which use a Gaussian filter rater than a box filter in log space. |
| molig               | molig              | Mass Differences (Da) | Oligomer mass used in mass smoothing                                             |
| massbins            | massbins           | Sample Mass Every (Da) | Mass bin size. Each mass point will be sampled at this spacing.        |
| mtabsig             | mtabsig            | Mass List Window (Da) | When using a defined list of allowed masses, this sets the window around each that are allowed. 0, will force only exactly those masses. See masslist.  |
| minmz               | minmz              | m/z | Minimum m/z                                               |
| maxmz               | maxmz              | m/z | Maximum m/z                                               |
| subbuff             | subbuff            | After Subtract {type} choice box | Background subtraction parameter. See next parameter for explanation.   |
| subtype             | subtype            | Subtract {type} choice box | Type of background subtraction, 0=global minimum subtracted (buff turns off or on), 1=linear fit (buff sets number of starting and ending points to average) 2=curved (buff sets width of curve. Lower is more extreme buffer subtraction) 3=constant (buff is fraction of peak intensity to set threshold at)       |
| smooth              | smooth             | Gaussian Smoothing | Width of Gaussian smoothing function applied to data pre-deconvolution.             |
| mzbins              | mzbins             | Bin Every | Size of m/z bins for resampling. 0 will use native data sampling.                             |
| peakwindow          | peakwindow         | Peak Detection Range (Da) | Peak detection window                                               |
| peakthresh          | peakthresh         | Peak Detection Threshold | Peak detection threshold                                            |
| normthresh          | normthresh         | Normalize Peak Threshold | Flag for if the peak detection threshold should be normalized or absolute. 0 means that peakthresh is considered absolute. 1 means that peakthresh is considered normalized.          |
| peakplotthresh      | peakplotthresh     | Marker Threshold | Threshold to for plotting peak markers at the edges of charge state distributions.   |
| separation          | plotsep            | Species Separation | Vertical separation between plots. Set to 0 to have plots overlap perfectly.         |
| intthresh           | intthresh          | Intensity Threshold | Removes noise pre-deconvolution                                      |
| reductionpercent    | reductionpercent   | Data Reduction (%) | Removes the lowest x percent of data pre-deconvolution. Similar to intensity threshold but sets the threshold to remove a specific percent.          |
| aggressiveflag      | aggressive         | Advanced Menu Best Mode vs others | Experimental parameter used for different things at different times. Repurposed for IsoDec bin size (4 vs 8). Leave at 0 for regular UniDec unless you are feeling brave.     |
| rawflag             | rawflag            | Bullet for Reconvolved/Profile or Raw/Centroid | 0=Reconvolved/Profile data 1=Raw/Centroid data. Not exactly a real centroiding but it allows the full peak width narrowing of the deconvolution to take over. Use higher mzsig values to drive this.        |
| adductmass          | adductmass         | Adduct Mass | ESI adduct mass. Default is proton mass or minus proton mass in negative mode.               |
| nativezub           | nativezub          | Native Charge Offset Range | Native charge upper bound. Uses an experimental fit of native charge vs. mass to predict the charge state for each mass species. Doesn't let the charge for a given mass to stray above the native charge + this upper bound. Used to slice an allowed swoop in the mass vs charge space.                   |
| nativezlb           | nativezlb          | Native Charge Offset Range | Native charge lower bound. See above except it's the native charge + this lower bound. Should be negative if you want to allow species below the native charge.                          |
| poolflag            | poolflag           | m/z to Mass Transformation | Parameter to control m/z to mass transformation. 0=Integrate, 1=Interpolate, 2=Smart. Integrate is best if mass is undersampled relative to m/z. Interpolate if mass is oversampled. Smart will automatically pick the right one based on the data sampling for each and is strongly encouraged.               |
| detectoreffva       | accvol             | | Detector effective volume                                 |
| inflate             | peakshapeinflate   | | Peak shape inflation                                      |
| noiseflag           | noiseflag          | | Noise flag                                                |
| linflag             | linflag            | | Linear flag                                               |
| cmap                | cmap               | | Colormap for plots                                        |
| peakcmap            | peakcmap           | | Colormap for peaks                                        |
| spectracmap         | spectracmap        | | Colormap for spectra                                      |
| publicationmode     | publicationmode    | | Publication mode flag                                     |
| isotopemode         | isotopemode        | | Isotope mode                                              |
| peaknorm            | peaknorm           | | Peak normalization flag                                   |
| datanorm            | datanorm           | | Data normalization flag                                   |
| baselineflag        | baselineflag       | | Baseline subtraction flag                                 |
| orbimode            | orbimode           | | Orbitrap mode flag                                        |
| avgpeakmasses       | Avg Peak Masses    | | Average peak masses flag                                  |
| selection_type      | Selection type     | | Selection type                                            |
| filterwidth         | filterwidth        | | Filter width                                              |
| zerolog             | zerolog            | | Zero log value                                            |
| doubledec           | doubledec          | | Double deconvolution flag                                 |
| kernel              | kernel             | | Kernel type                                               |
| CDslope             | CDslope            | | CDMS slope                                                |
| CDzbins             | CDzbins            | | CDMS z bins                                               |
| CDres               | CDres              | | CDMS resolution                                           |
| CDScanStart         | CDScanStart        | | CDMS scan start                                           |
| CDScanEnd           | CDScanEnd          | | CDMS scan end                                             |
| CDprethresh         | CDprethresh        | | CDMS pre-threshold                                        |
| HTksmooth           | HTksmooth          | | Hadamard transform smoothing                              |
| CDScanCompress      | CDScanCompress     | | CDMS scan compression                                     |
| HTmaxscans          | HTmaxscans         | | Hadamard transform max scans                              |
| HToutputlb          | HToutlb            | | Hadamard transform output lower bound                     |
| HToutputub          | HToutub            | | Hadamard transform output upper bound                     |
| HTtimepad           | HTtimepad          | | Hadamard transform time padding                           |
| HTanalysistime      | HTanalysistime     | | Hadamard transform analysis time                          |
| HTxaxis             | HTxaxis            | | Hadamard transform x-axis                                 |
| HTcycleindex        | HTcycleindex       | | Hadamard transform cycle index                            |
| HTcycletime         | HTcylctime         | | Hadamard transform cycle time                             |
| HTtimeshift         | HTtimeshift        | | Hadamard transform time shift                             |
| htbit               | htbit              | | Hadamard transform bit                                    |
| FTstart             | FTstart            | | FT start                                                  |
| FTend               | FTend              | | FT end                                                    |
| FTflatten           | FTflatten          | | FT flatten flag                                           |
| FTapodize           | FTapodize          | | FT apodize flag                                           |
| demultiplexmode     | demultiplexmode    | | Demultiplexing mode                                       |
| FTsmooth            | FTsmooth           | | FT smoothing parameter                                    |
| HTmaskn             | HTmaskn            | | Hadamard transform mask n                                 |
| HTwin               | HTwin              | | Hadamard transform window                                 |
| csig                | csig               | | CCS sigma                                                 |
| smoothdt            | smoothdt           | | Smoothing for drift time                                  |
| subbufdt            | subbufdt           | | Subtraction buffer for drift time                         |
| centroided          | centroided         | | Centroided flag                                           |