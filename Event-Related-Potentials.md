An Event Related Potential is a manifestation of typical brain activity produced in response to a certain stimuli. They are EEG changes that are time locked to sensory, motor or cognitive events. They provide a safe and noninvasive approach to study psychophysiological correlates of mental processes.[1]

In the case of the mentioned experiment, different visual cues were presented during the protocol, so it is expected to find brain activity modulated by those cues. Since every subject was asked to perform the same task (thinking internally about a word), it is expected that this activity doesn't show any correlation with the condition nor with the class, and is also to be found across every single participant.[2]

The processing steps to determine the ERPs are the following:[3]
1. Cleaning/artifact removal
2. Filtering the signal
3. Epoching/Segmenting
4. Baseline Correction: put all epochs in the same scale by subtracting average signal for some amount of time before the epoch begins (or use a defined baseline epoch from the relax interval)
5. Averaging trials per Subject
6. Averaging over subjects

From the mentioned steps, figure 1 was obtained:

![erp10](https://github.com/user-attachments/assets/9767fa08-8e44-489b-a618-e5b4692c3b83)

As shown in figure 1, a pronounced negative potential can be seen just a few miliseconds before the traingle vanishes and the starting of the task performance. It is reasonable to believe that it is related to the motor and cognitive preparation of the individual to execute the requested task. A positive peak can also be seen after the action interval, in response to the white dot turning blue, instant at which the relaxation period begins.[2]

Therefore, the trigger of our classification task will be the negative peak right before the action interval begins. For that, we can characterize it accordingly to its shape (amplitude and time interval in which it comes back into its resting position). To achieve that, the ERPs from several individuals were summed across channels and analyzed. This approach allowed for better visualization and distinction between peaks.
For example, by analyzing ERP related to individual 3, the following figures were obtained:

![erp3](https://github.com/user-attachments/assets/f7e06e6a-633c-48ed-976e-cca45f2c0202)
![erpsum3](https://github.com/user-attachments/assets/bfd51c92-b80e-4865-bde6-77ce35698061)

The same procedure was conducted for the remaining subjects. A threshold of -200uV and a wainting period time of 0.3s (until the starting of the classification) were selected.

References
[1] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3016705/
[2] https://www.nature.com/articles/s41597-022-01147-2
[3] https://www.youtube.com/watch?v=zDTsePeDlwo&t=707s&ab_channel=CognitiveNeuroscienceCompendium
