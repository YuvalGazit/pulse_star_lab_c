# Estimating the Distance and Mean Density of BL Camelopardalis Using Differential Photometry
Data for the article "Estimating the Distance and Mean Density of BL Camelopardalis Using Differential Photometry"

Attached is the data table we extracted from the CCD of the telescope, using AstroimageJ, and the python notebook we used to analyze said data for the article.

## Data
We chose two stars for comparison, GSC 04067-00748 and GSC 04067-00071, since those were the stars that were consistently in frame for all images. We extracted their photon counts, along with BL Cam's, with AstroImageJ, and they appear under the columns "Source-Sky_{T1,C2,C3}", with deviations in "Source_Error_{T1,C2,C3}".

## Code
**IMPORTANT** - The code won't run without the attached csv file being in the same folder as it. If using Google Colab, it needs to be in the "content" folder.
The code is organized into sections and headers, which we will explain here in detail.
### Functions and Imports
A variety of utilities and functions to analyze the data.

### Theoretical Values
Values from various articles and sites, which are expanded upon in our article. They are later used to check the N_sigma of our own calculated values.

### Analysis
#### Read and process data
First, we read the raw data, and calculate the comparison stars' averages, and use those to evaluate BL Cam's magnitude. Then we use astropy's timeseries module to make a Lomb-Scargle analysis to find the correct frequency.

#### Plots
Sections using matplotlib to plot diagrams of different values.

### Evaluated Values
In this section we did the final calculations for our results, including errors for period and frequency, evaluating absolute magnitude and distance, and density of the star. This code also calculates and displays all the N_sigma values for each, with the theoretical from the start of the file.


