EEG data are inherently nonstationary and susceptible to various sources of noise, notably frequency interference. Consequently, the effective removal of noise from raw EEG data is imperative to extract meaningful information that accurately reflects brain activity and states. This artifacts can be from several sources such as eye blinks, muscle movements, electrical interference from the acquisition devices and electrocardiogram signals, which may compromise the signal’s quality [1]. In recent years, approaches based on machine learning have attracted considerable attention due to their exceptional capability to unveil underlying patterns within noisy EEG recordings for various applications [2].

Focusing on the several parts of the human brain that are correlated with inner speech, some of the electrodes weren’t taken into consideration, being selected the ones related to the frontal, parietal and temporal lobes, and discarding the occipital lobe, responsible for visual processing, as shown in figure 1.

![headcap](https://github.com/user-attachments/assets/0ad4b68a-8399-47b8-ae47-d9205b72310b)


Considering the signals provided in the dataset, some had already undergo pre-processing with a Notch filter and Independent Component Analysis. The Finite Impulse Response (FIR) filter was the only pre-processing step conducted during the project development.

### Notch
A Notch filter in 50Hz was applied to remove electrical interference, which can introduce undesirable noise to the signal detected. [3]

### Downsampling
Downsampling is a method used to decrease the size of a signal by removing a few of its instances, in order to remove redundancies or reduce computational costs.[4]The data was downsampled four times, which means that a final frequency rate of 256Hz was obtained (taking into consideration that an initial sampling frequency of 1024Hz).[5]

### Independent Component Analysis (ICA)
The ICA separates mixed signals into orthogonal principal components that helps isolating the interest parts of the EEG. It is a standard method for removing artifacts from the EEG signals. In this case, ICA was only applied into the EEG channels using the MNE implementation. Correlations with the EXG channels were used to detect sources related to blinking, mouth movements and gaze. These were then neglected during the reconstruction of the EEG signal [5][6]

### FIR Filter
Composed of a low-pass filter and an high-pass filter [1][3][7], it promotes a bandpass between two frequencies, removing the artifacts and noise outside of this range. The following dataset was filtered with a zero-phase bandpass, with a lower bound of 1Hz and an upper bound of 100Hz. In Figure 2, we can observe the signal both before and after applying the FIR filter. The output signal appears smoother, while still retaining its primary characteristics.
It is important to notice the frequencies under study should fall within this frequency range to ensure that valuable information isn't discarded.

![filtered](https://github.com/user-attachments/assets/d9a47c90-34fb-4af4-b0a5-e2d22f6fea1e)

### Baseline removal
The initial baseline epoch, recorded while the individual was in a relaxed state at the start of each session, was subtracted from the signal to center it around zero.

References
[1] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10385593/
[2] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10674710/
[3] https://sapienlabs.org/lab-talk/pitfalls-of-filtering-the-eeg-signal/
[4] https://medium.com/@rithpansanga/choosing-the-right-size-a-look-at-the-differences-between-upsampling-and-downsampling-methods-daae83915c19
[5] https://www.nature.com/articles/s41597-022-01147-2
[6] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6427454/
[7] https://ieeexplore.ieee.org/document/8631551