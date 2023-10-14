_By Avni Bafna for Neurotech@Davis_

## Table of Contents

1. [Signal Processing Pipeline](#pipeline)
2. [Data Pre-processing](#data)
3. [Steps for Pre-processing](#preprocessing)
4. [Epoching](#epoching)
5. [Feature Etraction](#feature)
6. [Classifier](#classifier)

<a name="pipeline"></a>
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

<a name="data"></a>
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

<a name="preprocessing"></a>
# 3. Steps for Pre-processing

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
- The electrode was placed improperly or had poor contact with the scalp.
- The channel malfunctioned.

By visualizing the raw data, we can identify ‘bad’ channels that have no signal or look noisier than other channels.
After identifying the bad channels, we can exclude them from the analysis by creating a subset of channels marked as ‘bad’.
An optional step would be to interpolate (fill in the missing data) by using the activity of surrounding channels to make an educated guess of activity at the bad channel.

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

<a name="epoching"></a>
# 4. Epoching

## 4.1 What is epoching?
Epoching involves dividing continuous EEG data into smaller segments known as "epochs." Each epoch corresponds to a specific time interval of interest within the EEG recording. Epoching is a fundamental step that enables researchers to analyze brain activity in response to events, stimuli, or conditions.
## 4.2 Approaches to Epoching
- Time-Based Epoching:
In time-based epoching, EEG data is divided into fixed time intervals, regardless of specific events or stimuli.
Epochs are created by splitting the continuous EEG signal into equal-duration segments, often referred to as "time windows."
This approach is useful when you're interested in studying general patterns of brain activity over time, without focusing on specific events or stimuli.
Time-based epoching can help capture long-term trends, such as changes in brain activity during different phases of a task or recording session.
- Stimulation-Based Epoching:
In simulation-based epoching, EEG data is segmented based on specific events or stimuli of interest.
Epochs are defined around event markers that represent the occurrence of stimuli, tasks, or conditions.
Each epoch captures the brain's response to a particular event, allowing researchers to analyze the neural processes associated with those events.
Stimulation-based epoching is commonly used in event-related potential (ERP) studies, where researchers are interested in characterizing the brain's response to specific sensory, cognitive, or motor events.

<a name="feature"></a>
# 5. Feature Extraction

## 5.1 What is feature extraction?
Feature extraction is a process in which meaningful and informative attributes or features are derived from raw data. In the context of EEG (electroencephalography) data analysis, feature extraction involves transforming the complex EEG signal into a set of representative features that capture essential characteristics of brain activity. These extracted features serve as inputs for further analysis, classification, and interpretation.
## 5.2 Why is feature extraction important?
- Dimensionality Reduction:
EEG data can consist of hundreds or thousands of data points (channels) collected over time. Extracting relevant features condenses this high-dimensional data into a smaller set of informative attributes, reducing computational complexity and memory requirements.
-  Information Compression:
 Feature extraction condenses raw EEG signals into meaningful representations that capture essential characteristics of brain activity. This compression retains important information while discarding noise and irrelevant details.
- Machine Learning:
Many machine learning algorithms work better with lower-dimensional feature sets. Well-chosen features can improve the performance of algorithms by providing them with more relevant information.
- Statistical Significance:
Extracted features can be used as input to statistical tests, making it easier to analyze and compare data between different conditions or groups.
Depending on the research question, you can tailor feature extraction to focus on specific aspects of the EEG data, such as frequency content, temporal patterns, or connectivity.
## 5.3 Methods of feature extraction
- Manual Feature Extraction:
Manual feature extraction involves selecting and computing features from data based on domain knowledge and expertise. Researchers identify relevant attributes by understanding the underlying phenomena and selecting features that are informative for the analysis. This approach requires a deep understanding of the data and its context, as well as expertise in signal processing and neuroscience. Manual feature extraction can lead to highly interpretable and domain-specific features, but it can be time-consuming and might not capture all subtle patterns in complex data.
- Automatic Feature Extraction:
Automatic feature extraction employs algorithms to automatically identify relevant features from raw data. These algorithms learn from the data itself and capture patterns that might not be immediately apparent to humans. Techniques such as deep learning, wavelet transforms, and principal component analysis (PCA) are used to extract features without manual intervention. Automatic methods can efficiently handle high-dimensional data, uncover intricate patterns, and be more robust to noise. However, they might produce features that are less interpretable than those obtained through manual extraction.
## 5.4 Event Related Potential
Event-related potentials (ERPs) are small, rapid fluctuations in the electroencephalogram (EEG) signal that occur in response to specific sensory, cognitive, or motor events. ERPs are time-locked to the onset of these events and provide valuable insights into the brain's neural processing of different stimuli or conditions. ERPs are widely used in neuroscience, cognitive psychology, and clinical research to study the timing, amplitude, and topography of brain responses to various stimuli or tasks.
Some examples of ERPs are:
- P300 (Oddball Paradigm):
In an oddball paradigm, participants are presented with a series of stimuli, most of which are common (frequent), and some are rare (infrequent or deviant).
The P300 ERP is a positive deflection in the EEG waveform that occurs around 300 milliseconds after the presentation of a rare or target stimulus.
P300 is associated with attention, cognitive processing, and the detection of significant or unexpected events.
- N170 (Face Recognition):
The N170 ERP is a negative deflection occurring around 170 milliseconds after the presentation of faces or other visually complex stimuli.
N170 is particularly pronounced when participants are presented with faces compared to other object categories.
It reflects early visual processing and is often associated with face perception and recognition.
- Mismatch Negativity (MMN):
MMN is a negative ERP component that occurs when participants are presented with an unexpected or deviant stimulus in a sequence of standard stimuli.
It appears around 100-250 milliseconds after the presentation of the deviant stimulus.
MMN is related to the brain's automatic detection and processing of auditory changes and can be used to study sensory memory and cognitive processes.
- N400 (Language Processing):
The N400 ERP is a negative deflection occurring around 400 milliseconds after the presentation of a semantically incongruent word or phrase within a sentence.
It reflects semantic processing and is sensitive to violations in the meaning or context of language.
- Contingent Negative Variation (CNV):
CNV is a slow, negative-going potential that emerges during the anticipation of an upcoming event or stimulus.
It is often used in studies involving temporal expectations and preparation for motor responses.
- Error-Related Negativity (ERN):
ERN is a negative deflection that occurs shortly after an individual makes an error during a cognitive task.
It is thought to reflect the brain's detection of errors and is associated with conflict monitoring and response inhibition.
## 5.5 Feature Extraction Techniques
- Principal component analysis, or PCA, is a dimensionality-reduction method that is often used to reduce the dimensionality of large data sets, by transforming a large set of variables into a smaller one that still contains most of the information in the large set.
- ICA is a statistical procedure that splits a set of mixed signals to its sources without previous information on the nature of the signal. The only assumption involved in the ICA is that the unknown underlying sources are mutually independent in statistical terms. ICA assumes that the observed EEG signal is a mixture of several independent source signals coming from multiple cognitive activities or artifacts.
- Locally linear embedding (LLE) seeks a lower-dimensional projection of the data which preserves distances within local neighborhoods. It can be thought of as a series of local Principal Component Analyses which are globally compared to find the best non-linear embedding.
- t-SNE ( t-Distributed Stochastic Neighbor Embedding) is a technique that visualizes high dimensional data by giving each point a location in a two or three-dimensional map. The technique is the Stochastic Neighbor Embedding (SNE) variation that is much easier to optimize and produces significantly better visualization.
## 5.6 Fourier Transform
Fourier Transform is a mathematical technique used to analyze and transform a signal from its original time domain representation into its frequency domain representation. In the context of EEG (electroencephalography), the Fourier Transform is used to understand the frequency components present in the EEG signals, revealing information about the underlying neural activity.
- Time Domain to Frequency Domain:
EEG signals are originally recorded as a series of voltage measurements over time. The Fourier Transform converts these time-domain EEG signals into a representation that shows how much energy is present at different frequencies.
- Components of Fourier Transform:
The Fourier Transform decomposes the EEG signal into a sum of sinusoidal waves (sine and cosine functions) of different frequencies and amplitudes.
Each component in the sum represents a specific frequency component within the original EEG signal.
- Frequency Spectrum:
The output of the Fourier Transform is a frequency spectrum, which is a plot of frequency on the x-axis and the corresponding magnitude or power of each frequency component on the y-axis.
The spectrum shows which frequencies are present in the EEG signal and how strong they are.
- Dominant Frequency Bands:
EEG signals typically contain multiple frequency components, which can be categorized into different frequency bands: delta (0.5-4 Hz), theta (4-8 Hz), alpha (8-13 Hz), beta (13-30 Hz), and gamma (30-100 Hz).
Analyzing the power distribution across these frequency bands can provide insights into the brain's activity during different cognitive states.
- Power Spectral Density (PSD):
The power spectral density is a measure of how the power of each frequency component in the EEG signal is distributed across the frequency spectrum.
The PSD provides information about the relative strength of different frequency bands, allowing researchers to identify dominant frequencies and trends in brain activity.

<a name="classifier"></a>
# 6. Classifier

## 6.1 What is a Classifier?
A classifier is a fundamental component in machine learning that's used to assign labels or categories to input data based on patterns and features present in the data. It's a model that learns from labeled examples in a training dataset and then predicts the labels of new, unseen data. The goal of a classifier is to generalize from the training data to accurately classify unknown instances.
## 6.2 How does a classifier work?
- Training Phase:
During the training phase, a classifier is presented with a labeled dataset where each data point is associated with a known category or label.
The classifier analyzes the features of the training data and learns to recognize patterns that distinguish different classes.
- Feature Extraction:
Features extracted from the data are important inputs for the classifier. These features might be manually selected, automatically derived, or a combination of both.
- Model Building:
The classifier builds a model based on the relationships between the features and the corresponding labels in the training data.
The model captures the decision boundaries or decision rules that separate different classes in the feature space.
- Prediction Phase:
Once the model is trained, it's used to predict the labels of new, unseen data that was not part of the training dataset.
The classifier applies the learned decision rules to the feature vectors of the new data to make predictions.
- Evaluation:
The accuracy and performance of the classifier are evaluated using various metrics, such as accuracy, precision, recall, F1 score, and confusion matrices.
The classifier's ability to generalize to new, unseen data is a key indicator of its effectiveness.
- Classification Output:
The output of the classifier is the predicted label or class for each input data point.
The classifier assigns a label that it believes is most appropriate based on the patterns it learned during training.
## 6.3 Types of Classifiers
- Decision Trees: Hierarchical tree-like structures that split data based on feature values.
- Random Forests: Ensembles of decision trees that combine their predictions.
- Support Vector Machines (SVM): Creates hyperplanes to separate data points of different classes.
- K-Nearest Neighbors (KNN): Assigns a label to a data point based on the labels of its k-nearest neighbors.
- Naive Bayes: Uses probabilistic models based on Bayes' theorem to predict labels.
- Neural Networks: Complex models that consist of layers of interconnected nodes, known as neurons.
