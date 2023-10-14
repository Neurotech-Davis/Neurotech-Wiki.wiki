_By Avni Bafna for Neurotech@Davis_

# 1. Signal Processing Pipeline

## 1.1 What to do after collecting data?

After collecting EEG (electroencephalography) data in a neurotech project, there are several important steps you can take to process, analyze, and interpret the data effectively. These steps are:

* Preprocessing the raw data
* Feature Extraction
* Classificationhttps://github.com/Neurotech-Davis/Neurotech-Wiki/wiki/_new

## 1.2 Why is signal processing necessary?
* Noise Reduction and Artifact Removal: EEG signals are often contaminated with various types of noise, including muscle activity, eye blinks, electrical interference, and environmental noise. Signal processing techniques help to remove or reduce these artifacts, allowing researchers to focus on the brain's electrical activity of interest.
* Enhancing Signal-to-Noise Ratio: EEG signals are relatively weak compared to the background noise. Signal processing methods can amplify the relevant brain signals while suppressing unwanted noise, thus improving the overall signal-to-noise ratio.
* Feature Extraction: Signal processing allows researchers to extract meaningful features from EEG data that correspond to specific brain activities. These features can include frequency components, amplitude variations, and temporal patterns that provide insights into cognitive processes, mental states, and neurological conditions.
* Frequency and Time-Frequency Analysis: Processing allows for the analysis of frequency components and changes over time. Brain activity is often associated with specific frequency bands, and time-frequency analysis helps identify when and where these frequency changes occur during different tasks or conditions.
* Classification and Pattern Recognition: Processed EEG data can be used to train machine learning models for classification tasks. These models can differentiate between different cognitive states, emotions, or clinical conditions based on patterns present in the data.

# 2. Data Pre-processing

## 2.1 What is Data Preprocessing?

Preprocessing refers to the procedure of removing noise and enhancing the signal of interest from the raw EEG data in order to get clean signals closer to the true neural activity. This helps transform raw data into a format that is suitable for analysis and extracting meaningful insights.

## 2.2 Why is Preprocessing Needed?
* Signals picked up from the scalp are not an accurate representation of signals originating from the brain due to loss of spatial information.
* EEG data is very noisy as artifacts such as eye movements, cardiac activity, or muscle movements can distort the data which can obscure weaker EEG signals.
* It helps separate relevant neural activity from the random neural activity that occurs during EEG data recordings.

## 2.3 How does Preprocessing differ based on the analysis?
* Before beginning to preprocess the data, it is important to choose an appropriate method of preprocessing. Some relevant questions to keep in mind while preprocessing data are:
* What features of the EEG signal do you want to focus on?
* If you are planning on analyzing whether the brain is in a relaxed state, you would analyze the alpha waves between 8-12Hz.
* What artifacts are present in the data? Which artifacts would you want to remove and which do you want to be aware of?
* Artifacts like jaw clenches, eye movements, and muscle movements might be considered noise in some circumstances but could be helpful in revealing important patterns.

## 2.4 Libraries used for Preprocessing:
* MNE (Magnetoencephalography and Electroencephalography) is an open-source Python library focused on processing and analyzing EEG and MEG data, offering tools for data preprocessing, visualization, source localization, and statistical analysis.
* Brainflow is an open-source library that provides a unified API for working with various EEG, EMG, and ECG devices, enabling developers to interact with neurophysiological data using a consistent interface.

# 3. Steps for Preprocessing

## 3.0 Setting-Up the Environment
Before starting preprocessing import and install the dependencies.
```
import pandas as pd
import numpy as np
!pip install mne
import mne
```

## 3.1 Load the raw data and plot the data file
* Import the raw EEG data from the recording equipment (OpenBCI data file) into your analysis software (Jupyter notebook) and plot the data.
* Verify that the sampling rate is appropriate for your analysis. Common EEG sampling rates are 250 Hz or 500 Hz. 

```
# Load CSV data using pandas
csv_file_path = '/content/drive/MyDrive/Sample/BrainFlow-RAW.csv'

# Load data from CSV into an array
trial_data = np.genfromtxt(csv_file_path)

# Declares channel names and types of each set of data
sfreq = 250  # sample rate in Hz
ch_names = ['Channel {}'.format(i) for i in range(trial_data.shape[1])]
ch_types = ['eeg' for i in range(trial_data.shape[1])]

# Create info structures and RawArray objects for each set of data
info = mne.create_info(ch_names=ch_names, sfreq=sfreq, ch_types=ch_types)
raw = mne.io.RawArray(trial_data.T, info)

# Removing irrelevant channels
ch_names = [raw.ch_names]
ch_names_to_keep = [ch_names[0][1:9]]
raw = raw.pick_channels(ch_names_to_keep[0])

# Now you can work with the MNE Raw object
print(raw.info)
print(raw.get_data())

# Plot the specified interval
raw.plot(duration=200, scalings='auto')
```

## 3.2 Filtering
It is common to filter certain frequencies so that we can enhance the frequencies of interest.
### 3.2.1 High-Pass Filter:
* A high-pass filter attenuates frequencies below a certain cutoff frequency and allows higher frequencies to pass through.
* In EEG preprocessing, a high-pass filter is used to remove slow variations, DC offsets, and other low-frequency artifacts, such as electrode drift or baseline shifts.
* Common cutoff frequencies for high-pass filters in EEG data preprocessing are around 0.5 Hz.

```
# Apply a high-pass filter with a cutoff frequency of 3 Hz
raw.filter(l_freq=3, h_freq=None)
raw.plot(duration=200, scalings='auto')
```

### 3.2.2 Low-Pass Filter:
* A low-pass filter attenuates frequencies above a certain cutoff frequency and allows lower frequencies to pass through.
* In EEG preprocessing, a low-pass filter helps remove high-frequency noise, muscle artifacts, and high-frequency components that are not relevant to the analysis.
* Common cutoff frequencies for low-pass filters in EEG data preprocessing are typically around 40 Hz.

```
# Apply a low-pass filter with a cutoff frequency of 40 Hz
raw.filter(l_freq=None, h_freq=40)
raw.plot(duration=200, scalings='auto')
```

### 3.2.3 Band-Pass Filter:
* A band-pass filter allows a specific range of frequencies, defined by a lower cutoff frequency and an upper cutoff frequency, to pass through while attenuating frequencies outside this range.
* In EEG analysis, a band-pass filter is often used to isolate frequency bands of interest, such as alpha (8-13 Hz), beta (13-30 Hz), or gamma (30-100 Hz), which are associated with different cognitive processes.
* Band-pass filters are useful for extracting features and patterns specific to certain frequency ranges.

```
# Apply a bandpass filter with cutoff frequencies of Alpha waves between 8 Hz (low) and 13 Hz (high)
raw.filter(l_freq=8, h_freq=13)
raw.plot(duration=200, scalings='auto')
```

### 3.2.4 Notch Filter (Band-Cut Filter):
* A notch filter, also known as a band-cut filter that removes a single frequency.
* Notch filters are used to remove specific sources of interference, such as power line noise (50 or 60 Hz) and their harmonics, which can contaminate EEG signals.
* Notch filters help eliminate periodic noise sources that might be present due to electrical interference.

```
# Apply a notch filter to remove 60 Hz line noise
raw.notch_filter(60)
raw.plot_psd(fmin=2, fmax=80);
```

##  3.3 Artifact Removal and Correction
Artifacts can distort the EEG signal and interfere with accurate analysis and interpretation. There are various types of artifacts, including eye blinks, muscle movements, electrode noise, and external interference.
### 3.3.1. Artifact Detection:
- Automatic Detection: Automated algorithms, such as independent component analysis (ICA), wavelet decomposition, or template matching, can identify components or segments that deviate significantly from the expected EEG patterns. These algorithms often require training data or templates to differentiate artifacts from brain activity.
- Manual Detection: Visual inspection by experts involves reviewing EEG data to identify visually apparent artifacts, such as sharp spikes, slow drifts, or sudden jumps in signal amplitude.
### 3.3.2. Artifact Removal:
- Independent Component Analysis (ICA): ICA is a widely used method that separates EEG data into independent components, some of which might represent artifacts. By manipulating these components, unwanted artifacts can be removed or minimized while preserving genuine brain-related components.

```
from mne.preprocessing import ICA
num_components = 6 #play around with this number to get components that seem to represent the actual brain activations well
ica = ICA(n_components=num_components, method='fastica')
ica.fit(raw)

raw.plot(scalings='auto')
```

- Regression-Based Methods: Regression techniques can be used to model and remove artifacts by regressing out the artifact's contribution from the EEG signal. For instance, electrooculogram (EOG) channels can be used to regress out eye movement artifacts.
- Interpolation: If an entire electrode or channel is affected by an artifact, interpolation techniques can be employed to estimate and replace the missing or distorted data based on neighboring electrodes.
### 3.3.3. Specialized Techniques:
- Muscle Artifact Removal: Muscle artifacts can be removed by incorporating electromyogram (EMG) recordings or by applying high-pass filters to suppress low-frequency muscle activity.
- Eye Blink Artifact Removal: Eye blink artifacts can be detected and corrected using EOG channels. These artifacts can be identified by the characteristic shape of EOG signals during eye movements.
 
## 3.4 Removing bad channels
EEG data might contain ‘bad’ channels that do not provide accurate information and it is important to remove them from the analysis.
A channel might be excluded if:
* The electrode was placed improperly or had poor contact with the scalp.
* The channel malfunctioned.
* By visualizing the raw data, we can identify ‘bad’ channels that have no signal or look noisier than other channels.
* After identifying the bad channels, we can exclude them from the analysis by creating a subset of channels marked as ‘bad’.
* An optional step would be to interpolate (fill in the missing data) by using the activity of surrounding channels to make an educated guess of activity at the bad channel.

```
# Mark channels as bad
bad_channels = ['Channel 2', 'Channel 6']  # List of channel names to mark as bad
raw.info['bads'] = bad_channels

# Remove bad channels from further analysis
raw.pick_types(eeg=True, exclude='bads')

# Plot the cleaned EEG data
raw.plot(scalings='auto')
```

## 3.5 Downsampling (optional)
Downsampling is the process of reducing the sampling rate of a signal by selecting and keeping only a subset of the original samples.
This is typically done to reduce computational load, storage requirements, and to focus on specific frequency components of interest.
Downsampling can also result in loss of high-frequency information and introduce aliasing effects if not performed carefully with appropriate anti-aliasing filters.
 
## 3.6 Re-referencing (optional)
Re-reference the data to a common point of reference if it was initially referenced to individual electrodes.
References should be located as far away from the signal of interest (ie. Mastoid, earlobe)
