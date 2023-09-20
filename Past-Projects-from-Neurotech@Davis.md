_By Prakhar Sinha for Neurotech@Davis_

Neuotech@Davis has made a lot of neruotech projects over the past year. This article will go over the work we have done in the past as well as briefly touch on what exactly those projects did. 

# Dino Game 
_Developed by Prakhar Sinha, Maitri Khanna, Raymond Doan, Avni Bafna, Brian Nguyen, Nhu Bui, Ankita Chatterjee_

The Dino Game was one of the first fully functional BCI projects that we developed. It was quite rudimentary but it was a major stepping stone for our club to build more interesting and complex BCI’s. 
## What it did
The Dino Game BCI was spawned out of the need to have a project to show off at the 2023 Davis Neurofest event. This was an event dedicated to showcasing UC Davis’s advancements in neurotechnology and Neuroscience. We needed to completely develop this project in less than 3 months. 

After brainstorming, we came to the conclusion that making a BCI based on the famous Chrome “no-internet game” would be a crowd-pleaser and it would also be a project that wouldn’t be too difficult to develop. We chose the Dino Game, in particular, because it was a game that required very minimal inputs and therefore would be a good first project for us to develop in such a short amount of time. 

The hardware we used was the Muse 2. Compared to the OpenBCI Cyton, the Muse 2 is a lot easier to set up and develop. Indeed, a big reason for making a lot of the decisions that we made on this project was due to time constraints. Following this logic, we opted to use the Muse 2 instead of the Muse for ease of development.

The Dino Game functioned as follows. On the “front-end”, the user was able to interact with a recreation of the Chrome “no-internet” game that we cloned off of GitHub. The way the user would interact with the game was by blinking their eyes in order to make the dino jump over obstacles. It was meant to be a simple, but powerful, demonstration of what BCI hardware, like the Muse 2, could accomplish. 

# Expanding the P300 Oddball Paradigm for a Versatile BCI System with Macro Command Input

_Developed by Prakhar Sinha, Maitri Khanna, Jordan Ogbu Felix, Devia Dham, Aurielle Jocom, Mathangi Venkatakrishnan, Raymond Kang_

The P300 Macro Speller was a really novel idea that was in development for the 2023 Neurotech California Conference. It utilized the P300 paradigm in order to simulate Vim commands.

## What it did

The P300 macro speller was a project that was in development to present at the 2023 Neurotech California Conference. It posed this simple question: “what if, instead of having to manually switch modes in Vim, we could think about them to reduce development time?”. The development of this project was sadly met with a few problems but it was a very interesting idea we hope to explore further in later years. 

This project is based on a well-established neurological phenomenon known as the P300 signal [could hyperlink to p300 article here]. This BCI would take advantage of these signals in order to detect when the user is thinking of a Vim command.

In their system, the stimuli are flashing lights presented on a screen, with the user focusing their attention on the desired stimulus to generate a P300 response. They expanded on this paradigm to allow for the selection of macros and commands, rather than just spelling out letters. This means that the user can input a range of commands, such as opening an application or initiating a specific action.

This project utilized the OpenBCI Cyton and Openvibe. Openvibe is meant to be an easy and accessible EEG recording and processing platform but it is also riddled with its own problems. The most prominent of these include many bugs while setting up and recording the EEG data. The most notable challenges faced by the group included having to wrestle with the Openvibe software to do what they wanted it to do. 

# Maximizing Learning Potential: An EEG-based Haptic Feedback BCI Solution for Improving Student Focus 

_Developed by Prakhar Sinha, Maitri Khanna, Jordan Ogbu Felix, Ayraman Bhatia, Grace Lim, Nhu Bui, Ramneek Chahil, Vraj Thakkar_

The haptic feedback BCI is arguably Neurotech@Davis’s most successful and robust BCI to date. This BCI is especially notable for winning 3rd place in the 2023 NeurotechX competition and winning against the likes of UCLA, UC Berkeley, and Rice University.

## What it does

This BCI was also a project that was in development to present at the 2023 Neurotech California Conference. Their BCI project utilized EEG technology to detect loss of focus in students during study and learning sessions. By monitoring the presence of common indicators of focus that consist of ratios of alpha, beta, and gamma waves, They were able to alert the user when their focus began to wane. 

This BCI has utilized several different platforms/technologies: OpenBCI Cyton, Brainflow and Arduino. They were able to develop a simple yet effective solution to use haptic feedback so the user is alerted that their focus is wavering whether it may be towards the end of the session or during the session with a small vibration. 

OpenBCI EEG hardware was used to collect samples of the brain waves which were used to detect focus. The placements of the electrodes consisted of the ground and reference electrodes, prefrontal cortex, frontal cortex, parietal cortex, and occipital cortex which helped aid in the detection of focus. 


# Controllerless Basketball Game using EEG-Based BCI: A Novel Approach for Virtual Reality Gaming 

_Developed by Prakhar Sinha, Maitri Khanna, Jordan Ogbu Felix, Adit Jain, Priyal Patel, Rytham D, Sasinathaya Aphichatphokhin, Tarun Devesetti_

The haptic feedback was a big step for Neurotech@Davis as it was the first fully functional BCI using the OpenBCI Cyton board that we developed. This BCI is especially notable for winning 3rd place (out of 3 entrees) in the 2023 Neurotech California Conference.

## What it does

This BCI started off incredibly ambitious but generally started to scale back as they realized what was and what was not possible given the skillset and development time that they did. Originally, the group had aimed to develop a Unity game in VR and using different neurological signals in order to perform different actions in the game. However, as deadlines inched closer and closer, we realized that we would need to cut some corners on our ambition in order for the project to be completed on time. 

Their BCI project was centered around constructing a controller-less basketball game. The basic idea was for the user to shoot the ball by clenching their jaw and aligning the pointer with the basketball hoop. Utilizing EEG signals, the program was able to detect when a user clenches their jaw to trigger the shot in the game environment, while the duration of jaw-clenching controls the strength or distance of the shot. Later this was changed to just detecting jaw clenches in order to shoot the ball. 

OpenBCI EEG hardware was used to collect samples of jaw clench data to identify the range of frequencies needed to train the model to detect the user's jaw clenching. The electrodes are placed above the motor cortex area of the brain, based on previous research that identified this area as being involved in jaw clenching. 

Brainflow was used to parse the EEG signals and detect the desired stimuli in real-time. This BCI project offered an immersive and engaging gaming experience and was a really cool proof of concept to show what could be done with BCI’s. By using EEG signals to detect the user's jaw clenching, the game was able to respond in real time and it was a new and interesting look at the intersection between BCI’s and gaming. 

# Approach to Stress Detection and Alleviation using EEG-Based BCI with Targeted Music Therapy

_Developed by Prakhar Sinha, Maitri Khanna, Jordan Ogbu Felix, Anisha Patel, Avni Bafna, Brian Nguyen, Dat Mai, Heidi Sailor, Nabeha Barkatullah_

The development of this BCI was slow and steady but it ultimately yielded an innovative and robust result. It was developed for the 2023 Neurotech California Conference. 

## What it does

The main idea of this BCI was to improve the lives of individuals experiencing stress by providing appropriate responses to alleviate its negative effects. Through the utilization of cutting-edge technology, the project was able to detect stress by analyzing the size of alpha and beta activities in the frontal hemisphere and monitoring brain activity in the right frontal hemisphere. Once stress is detected, the BCI is designed to provide calming responses to the user. The team has identified the optimal frequency for focus and concentration to be 18.5 Hz, and we have utilized this frequency to create a calming music response to reduce stress levels.

The project's innovative approach to detecting and alleviating stress provided a unique solution to a common problem. By utilizing EEG signals to detect stress levels and providing real-time appropriate responses, the BCI project aimed to improve the quality of life for individuals who experience stress on a daily basis. The combination of technology and research used in this project provided an effective and efficient method to alleviate stress, which had the potential to be widely applicable in various settings such as educational institutions, workplaces, and healthcare facilities.
