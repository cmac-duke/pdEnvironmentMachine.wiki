## Analog-to-Digital Conversion
When recording, a sample represents the position of the microphone’s diaphragm at a specific moment in time. Similar to our ear drums, a microphone’s diaphragm is a sensitive physical sensor that moves in response to changes in air pressure (sound).

The microphone’s other components convert the physical movement of the diaphragm into an analog electrical signal. The signal at this stage is called analog because it is continuous in the same way that the fluid motion of the diaphragm and the changes in air pressure are - it is ‘analogous' to the physical phenomenon it represents.

Our computers, sound cards and audio interfaces have a specialized component inside them called an analog-to-digital converter (ADC). The ADC takes snapshots of a continuous signal at regular time intervals, usually tens of thousands per second. Each snapshot represents the amplitude of the analog signal at that point in time - this is a sample. Each sample is stored using some number of bits - the bit depth. Using more bits to store this data allows the computer to record a more precise measurement of the diaphragm’s position at any given point in time.

You might also see a digital signal referred to as a ‘discrete-time’ signal. Each sample within the signal is separate and represents a discrete moment in time. If the playback system for our digital signal moves quickly enough through the samples, we perceive them as a continuous stream - in the same way that we visually perceive a series of still video or animation frames as continuous motion.

To fully conceptualize what a digital audio signal really is, it can be helpful to visualize a modern recording chain. Given a typical digital recording setup: 

1. A microphone's diaphragm picks up displacements in the surrounding air molecules as sound waves propagate through. 
1. The microphone converts this kinetic energy to an analogous, continuous electrical signal. 
1. A pre-amplifier boosts this electrical signal into useful ranges for converters, recorders and playback systems. 
1. An analog-to-digital converter (ADC) takes "snapshots" of the continuous signal. 
1. Each snapshot's amplitude value and order (index) is stored on a digital storage device (hard drive). We call each of these snapshots a sample, and rate at which they are taken (or played back) the sampling rate. The series of stored individual amplitudes constitutes our digital recording.

**[adc~]:** Analog to Digital Converter: This DSP object receives signals from your computer or audio interface’s analog-to-digital converter, so you can use live audio in your patches. We can specify which input channels to receive audio signals from, but it defaults to channels 1 and 2.

![adc object in PD](pdEnvironmentMachine/tutorial-media/images/adc.png)
***
## Digital-to-Analog Conversion
When playing back a recording or generating tones, our cellphones, MP3 players, computers, audio interfaces and other digital audio devices use an internal component known as the Digital to Analog Converter (DAC). This component reads a digital signal and converts the individual samples to a continuous electrical signal. This electrical signal is converted to kinetic energy in our speakers or headphones to move the cones and create disturbances in the air molecules between the speaker cones and our eardrums.

The DAC converts discrete digital signals to continuous electrical ones, and our speakers / monitors convert continuous electrical energy to the kinetic energy and air disturbances that we can hear.

**[dac~]:** Digital to Analog Converter: This DSP object communicates incoming signals to your computer or audio interface’s digital-to-analog converter, so you can hear them. We can specify which channels to send output to, but it defaults to channels 1 and 2 (left and right stereo).

![dac object in PD](pdEnvironmentMachine/tutorial-media/images/dac.png)
***

### Arguments

The numbers we place into the object boxes along with the object name are called arguments. Arguments are default values that an object should use. Arguments mean different things in the context of different objects. As we can see, the [osc~] object can take a numerical argument that represents the frequency of the cosine oscillator. The [adc~] and [dac~] object also take numerical arguments, but in this case they can use a series of values separated by spaces (we’ll see series of values separated by spaces again later on - this is called a list). Each one represents a channel to send or receive audio signals to be used in our patches or played through our speakers