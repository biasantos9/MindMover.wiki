## Feature extraction
Spectral analysis is a widely used method to evaluate and extract information from EEG signals. This analysis can provide insights into the frequency composition and distribution of the signal power over the frequency, which enables to identify patterns that may be associated with specific cognitive states and behaviours. Several techniques, such as Fourier transform and wavelet transform, allow researchers to analyze the power of different frequency bands (alpha, beta, theta and delta bands) in the EEG signal.

Feature extraction is a critical step into EEG signal analysis, it converts the raw data into numerical features that can undergo further processing. Various popular methods used include Fast Fourier Transform (FFT), Time Frequency Distribution (TFD), Eigenvector Methods (EM), ... [1]

[Edit this section](https://redmine.fe.up.pt/projects/mindmover/wiki/Feature_extration_and_selection/edit?section=3)
Welch's Method
To decompose the EEG signal into frequency components, the Fourier Transform can be performed.The Welch's method consists in averaging consecutive Fourier transform of small windows of the signal, with or without overlapping. Due to EEG time-variances, by averaging the periodograms obtained over short segments of the windows, the Welch's method allows to reduce this variance, however, with a lower frequency resolution and with a increased computational cost [2][3].This method was applied to segments of 2 seconds each. The window size was chosen to be one-fourth of the total segment duration (0.5s) (figure 1). This choice was made to balance computational efficiency and a sufficient frequency resolution for further analysis.

![welch](https://github.com/user-attachments/assets/906060ec-cde4-4944-a6c9-a51c453b630b)


## Feature selection
Feature selection is a process that implies the isolation of the most consistent, non-redundant and relevant features to use in the classification model development. Given the substantial volume of data contained within each EEG signal, it is important to reduce the size of the dataset for training purposes. This allows to improve the performance of the predictive model, while reducing the model's computational cost.[4]

In the frequency domain, several statistical features such as mean, median, variance, standard deviation, skewness and kutosis, can be considered to characterize the data. Absolute and relative power of a certain frequency band are one of the most commonly used freatures for EEG signal analysis. Various ratios between frequency bands can also be computed and are widely used.[5]

For this project, the features were extracted from the alpha and beta frequency bands.
The evaluated features include:

- Absolute power: refers to the total power within a specific frequency band indicating the overall intensity of electrical activity. Composite Simpson's rule was applied to determine the integral of the peridiogram that better estimates the area comprised between a certain frequency range (area in blue from figure 2). [2]
![absolute](https://github.com/user-attachments/assets/97b91ac0-a37b-45c6-bf35-abdeeb805d28)

- Ratio of power between prespecified frequency bands: alpha/beta, alpha/gama and beta/gama
- Mean value and variance within a certain frequency band: the variance of power within a frequency band shows how much the power can fluctuate over time, being related to the stability or consistency of activity in that band.
References

[1] https://www.mdpi.com/1424-8220/24/3/877
[2] https://raphaelvallat.com/bandpower.html
[3] https://www.researchgate.net/publication/263477119_Methods_of_EEG_Signal_Features_Extraction_Using_Linear_Analysis_in_Frequency_and_Time-Frequency_Domains
[4] https://www.heavy.ai/technical-glossary/feature-selection
[5] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8198610/

