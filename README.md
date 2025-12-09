# FDOMFLuor

## FDOMCorr Toolbox

The FDOMcorr toolbox has been developed to simplify and automate the correction of dissolved organic matter (DOM) fluorescence (EEM) datasets and facilitate comparisons between datasets collected by different researchers.

The FDOMcorr toolbox version 1.6 consists of five MATLAB executable files (M-files) designed to run with a template:

- `ReadInEEMs.m` : loads individual EEMs into a 3D matrix in preparation for further processing.
- `ReadInScans.m` : loads individual scans into a 2D matrix in preparation for further processing.
- `MatchSamples.m` : inflates a smaller dataset X2 (e.g. blanks) to pair with samples in dataset X1 (e.g. sample EEMs)
- `RamanIntegrationRange.m` : calculates the optimal range of emission intensities for determining Raman areas from spectral datasets
- `FDOMcorrect.m` : implements algorithms for correcting spectral data for instrument bias and calibrating intensities to standardized units
- `FDOMcorrect template.m` : a template illustrating the steps for implementing the complete EEM correction process. The template should be adapted by the user to accommodate their datasets.

This toolbox version has been tested in MATLAB 2010a. While FDOMcorr ver. 1.6 includes revisions to increase its compatibility with earlier versions of MATLAB, it is possible that some early versions may not be able to execute all files.

> **Associated papers**
>
>Murphy, K. R.; Butler, K. D.; Spencer, R. G. M.; Stedmon, C. A.; Boehme, J. R.; Aiken, G. R. Measurement of Dissolved Organic Matter Fluorescence in Aquatic Environments: An Interlaboratory Comparison. *Environmental Science & Technology* 2010, *44*, 9405–9412. DOI: <https://doi.org/10.1021/es102362t>
>
>Murphy, K. R. A note on determining the extent of the water Raman peak in fluorescence >spectroscopy. *Applied Spectroscopy* 2011, *65* (2), 233-236. DOI: <https://doi.org/10.>1366/10-06136>
>
>Please cite our work if you use this tool.


## Release Notes

14-Nov-2011	FDOMcorr_template1_3.m delete attaching wavelengths to QS data (template 1_2 line 63)

14-Nov-2011	FDOMcorr_template1_3.m clarify that you need to choose a Raman integration range

14-Nov-2011	MatchSamples.m - Allow duplicates in the filelist1

12-Dec-2011	ReadInEEMs.m - Fixed some problems with Ex and Em headers for Varian files