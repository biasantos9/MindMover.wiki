The first stage of the project was to select an appropriate method for acquiring EEG data. A detailed evaluation of several EEG-headsets commercially available (namely the Muse Headband, the Crown headset and the OpenBCI) is presented below. It's important to notice, that the project needed data collected from a substantial number of electrodes due to the depth of the involved brain regions involved in the inner speech task, so devices capable of meeting this requirement were prioritized.

An experiment was conducted by a research team that yielded a dataset which is now available to the scientific community for further processing and analysis. This dataset fulfilled the desired requirements, both the chosen acquisition method characteristics and the protocol followed during data collection. An elaboration on the dataset used in the experiment will be later provided.

## The EEG-headsets, state of the art.
### Muse Headband
The commercially available Muse Headband (figure 1) can be used to measure brain waves and acquire EEG signals for people at home. This simple EEG headset has just four EEG channels and one reference electrode. This device is designed to help to fastly achieve a high level of concentration and helps to extend the relaxation period. The muse headset, and the application that comes with it, are characterized by its biofeedback system, guided meditation and sleeping monitoring. Muse uses channels on Fpz, AF7, AF8, TP9 e TP10, having Fz as a reference, and uses a sampling rate of 256 Hz. In addition, Muse also has its own app, Muse: EEG Meditation and Sleep. [1]

![muse](https://github.com/user-attachments/assets/a300ddb6-60cb-4765-a9b5-5ae585c95d35)

### Crown
The Crown headset (figure 2) is also a commercially available EEG device that uses signal processing to translate brain waves into an interpretable level of focus. When the brain is focused on a task, it emits higher levels of gamma brain waves which the Crown’s EEG sensors detect. It can measure these impulses and interpret them based on scientific research. According to the Crown website a focus shift occurs when the brain increases its focus by 25%. The Crown helps you measure this change and achieve a Shift more quickly.

The Crown creates a baseline for the focus level. Simplistically, as the Crown detects more gamma brain waves, it knows your productivity is increasing, while if it detects fewer gamma brain waves it knows your focus is decreasing. When the user experiences a shift, he has increased his focus by over 25% (colloquially called being "in the zone"). These shifts are achieved by playing music that is specifically designed to help people concentrate. On average it takes a person 25 minutes to experience a shift into high focus, but with the Crown people regularly experience this shift in 5 minutes or less.

The Crown is a passive device, it does not use electrical stimulation.The Crown comes with 8 active EEG sensors located at CP3, C3, F5, PO3, PO4, F6, C4, and CP4. All sensors are flexible and dry. Reference and bias sensors are located at T7 and T8 [2].
![neurosity](https://github.com/user-attachments/assets/1f499432-b5ff-464a-ae48-61dc7921fc70)

### OpenBCI
Lastly, the OpenBCI (Open Brain-Computer Interface) system is an EEG-headset made by a company that provides open-source hardware and software tools for BCI experimentation. It offers a range of EEG devices with customizable configurations, including electrode placement, channel count, and signal processing capabilities. OpenBCI is an affordable bio-sensing system that can sample electrical activity of human body such as brain (EEG), skeletal muscle (EMG) and heart (ECG) activity [10]. The boards are compatible with standard EEG electrodes and can be used with the open source OpenBCI GUI, or integrated with other open-source EEG signal processing tools. It is highly costumizable, having different code libraries and community support, making it easier to use [3].
![openbci](https://github.com/user-attachments/assets/54e0dbb8-9f70-42d8-9522-20b48ee17db2)

## The Dataset
In this project, the following dataset was used:

https://www.kaggle.com/datasets/truthisneverlinear/inner-speech-recognition

The signals in the dataset were captured for an inner voice detection experiment using a BioSemi ActiveTwo high resolution biopotential measuring system with a total of 136 channels, of which 128 were used for EEG detection and 8 external active EoG/EMG channels. The experimental setup comprised two computers, one recording and storing the signals acquired by the EEG headcap, and another one displayed the cues as indicated in the experimental protocol, as shown in figure 4. The signals were recorded with a sampling frequency of 1024Hz.

![diagram1](https://github.com/user-attachments/assets/1bf2c2ae-52fa-44d4-b6cf-9374505845ba)


The dataset contains the recordings of several trials collected from ten individuals who were subjected to three sessions separated by a break, to prevent from boredom and fatigue of the participants. In the begining of each session, a relaxed interval was also recorded to be futher used as baseline. Each individual participated in one single recording day that followed the steps exhibit in figure 5.

![experiment](https://github.com/user-attachments/assets/feda80c4-eca1-4910-a445-704e7870dc4c)


The signal acquisition protocol proceeded as follows (fiure 6): for each trial, commencing at time t=0s, a white circle in middle of the screen would be shown to the subject, it served as the cue, prompting participants to focus their gaze upon it. At t = 0.5s, a white triangle pointed to one of four directions (up, down, left and right) would appear on the screen (which corresponds to each one of the classes). Subsequently, at t=1s, the triangle vanished, marking the onset of the action interval. During this time the participants were asked to perform a certain task until the white dot turned blue, which corresponds to the beginning of the resting interval. When the blue dot vanished from the screen, the trial concluded.

![pipeline_trials](https://github.com/user-attachments/assets/233038a7-cc45-4fab-80e7-1157bfda9bd2)
The dataset folder is composed of ten folders containing the raw data of each trial. There is also an additional folder containing five files per session obtained after the proposed processing: EEG data, Baseline data, External electrodes data, Events data, and a Report file. [4]

Reference
[1] https://choosemuse.com/
[2] https://designwanted.com/neurosity-crown-brain-computer-to-boost-productivity/
[3] https://docs.openbci.com/
[4] https://www.nature.com/articles/s41597-022-01147-2
