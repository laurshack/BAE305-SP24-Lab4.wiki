# Lab 4 Report - Go Big: Operational Amplifiers 

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy
>
Date: 2/8/2024

## Summary
The purpose of this lab was to become familiar with operational amplifiers (op amps). This included creating circuits where the op amps functioned as an amplifier and another where it worked as a signal conditioner. This lab was also intended to help demonstrate the limitations of op amps. This was done by constructing multiple circuits with different op amp usages. For example, we worked with inverting operational amplifiers, a voltage follower, and a differentiating circuit.

## Equipment

- Power Supply: Global Specialties 1403
- Digital Multi-meter: Fluke 87
- JAMECO ValuePro Breadboard
- Oscilloscope: Tektronix TDS 2012
- Function generator: BK Precision 4001A
- Resistors: 1kΩ, 4.7kΩ, 8.2kΩ, 68kΩ, 150kΩ, 330kΩ, 1.5MΩ
- Capacitor: 0.1µ
- LM741 Op Amp
- Trimmer potentiometers: 1kΩ, 10kΩ, 100kΩ

## Testing, Design, and Methods

### Part 1 - Limits of Op Amps

#### Circuit 1 - Unity gain inverting op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/520989f7-ea95-4f26-9f98-b824c2f53ecc)


1. Construct the circuit below on a breadboard

![Lab4Circuit1 2](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/dae46e5f-82c1-4f5a-859b-fee466bedf39)

2. Drive the voltage divider with the positive and negative power supplies. Using the potentiometer, change the input voltage between its negative and positive saturation points. Record at least 9 values of both $V_{in}$ and $V_{out}$ between the saturation points. 

3. Make a graph comparing expected and actual results. 


#### Circuit 2 - Moderate gain inverting op amp circuit

1. Construct the circuit below on a breadboard

![Lab4Circuit2](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/ac235ecd-f359-457b-8405-0fcaea0fe3d3)

2. Remove the 10KΩ resistor and connect the function generator to $V_{in}$. Use the oscilloscope to plot $V_{in}$ in channel 1 and $V_{out}$ in channel 

3. Measure and calculate the gain of the circuit using the oscilloscope. 


#### Circuit 3 - High gain inverting op amp circuit

1. Construct the circuit below on a breadboard

![Lab3Circuit3](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/c1a76bf2-1f12-4e96-b9a5-348381ff2435)

2. Remove the 10KΩ resistor and connect the function generator to $V_{in}$. Use the oscilloscope to plot $V_{in}$ in channel 1 and $V_{out}$ in channel

3. Measure and calculate the gain of the circuit using the oscilloscope. 

### Part 2 - Op Amps and frequency response

#### Circuit 4 - Voltage follower op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/f7410dfa-d866-4a45-b2fd-4898c6bd7c44)


1. Construct the circuit below on a breadboard

![Lab4Circuit4](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/9b86bc7e-1eab-4891-b8d8-0ac7238cbd53)

2. Remove the 10KΩ resistor and connect the function generator to $V_{in}$ and the oscilloscope to $V_{in}$ and $V_{out}$. Observe the differences between $V_{in}$ and $V_{out}$ on the O-scope. 

3. Estimate the gain and increase the frequency to find the frequency limit for this circuit. 
 
#### Circuit 5 - integrating op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/3bef74cd-14d6-4cb0-9c93-4a243198ea7e)


1. Construct the circuit below on a breadboard

![Lab4Circuit5](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/9dbfa0e5-067d-4030-b25a-243657f18fc7)

2. Remove the 10KΩ resistor and connect the function generator to $V_{in}$ and the oscilloscope to $V_{in}$ and $V_{out}$. Observe the waveforms for 10kHz, 2Vp-p, sine, square and triangle waves.

3. Change the voltage and frequency and note any differences

#### Circuit 6 - differentiating op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/180eaaa4-0874-4076-a9c5-d16061fed005)


1. Construct the circuit below on a breadboard

![Lab4Circuit6](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/ce1a31f6-1f0a-46b1-846d-2dd95441c174)

2. Remove the 10KΩ resistor and connect the function generator to $V_{in}$ and the oscilloscope to $V_{in}$ and $V_{out}$. Observe the waveforms for 10kHz, 2Vp-p, sine, square and triangle waves.

3. Change the voltage and frequency and note any differences

## Results

### Part 1 - Limits of Op Amps

Real values of the resistors
| Resistor (nominal value) | Actual value (Ohm) |
|:------------------------:|:------------------:|
|   68kΩ                   |  67.3kΩ            |
|   68kΩ                   |  67.8kΩ            |
|   8.2kΩ                  |  8.09kΩ            |
|   330kΩ                  |  333.3kΩ           |
|   1kΩ                    |  981Ω              |
|   1.5MΩ                  |  1.483MΩ           |
|   22kΩ                   |  21.5kΩ            |
|   220kΩ                  |  218.9kΩ           |

Real Values of the capacitors
| Capacitor (nominal value) | Actual value (Farad) |
|:-------------------------:|:------------------:|
|   1nF                     |  1.26nF            |
|   100nF                   |  94.5nF            |

#### Circuit 1 - Unity gain inverting op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/8a5632b3-5e89-4d95-abb9-b2188b73a16b)

Input vs Output Voltages

|  | $V_{in}$ | $V_{out}$ |
|:----:|:--------:|:-----:|
|1| -15.00| 14.24|
|2| -12.55|12.59|
|3|-10.77|10.81|
|4| -7.65|7.68|
|5| -4.82|4.84|
|6| -0.335|0.354|
|7| 2.08|-2.075|
|8| 6.94|-6.95|
|9|10.39|-10.4|
| 10 | 13.52| -12.93|

![Lab4](https://github.com/laurshack/BAE305-SP24-Lab4/assets/130409872/ffb7794a-d78c-4c53-a96b-d4120d9ab1a1)



#### Circuit 2 - Moderate gain inverting op amp

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/cbb6dd6c-cf95-47ac-a004-eb0416ded5e1)

#### Circuit 3 - High gain inverting op amp

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/1ee84ecd-d7e9-4877-9d94-a25df87376fa)

### Part 2

#### Circuit 4 - Voltage follower op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/c3ab1952-4516-46aa-826b-1acf34d46e44)

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/a56399d7-f7b0-4680-b69f-978d62d8084e)

#### Circuit 5 - integrating op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/a2b0bcb1-6d4f-4d58-84f1-b4377e1c49e9)

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/15dd58cb-205b-4d15-9911-0e496f610db9)


#### Circuit 6 - differentiating op amp circuit

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/907cb73e-dd1f-444e-a614-988e0aa08740)

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/e87a888b-c579-4392-a531-f37ef948d40b)

![image](https://github.com/laurshack/BAE305-SP24-Lab4/assets/156240511/cfe1bfa8-205b-425b-b9f5-851070d8a6bc)




## Discussion
***Part 1 Discussion Questions:***
- Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.
  - Inverting Op Amp: $Gain = |V_{out} / V_{in}| = R_{f} / R_{i}$
    | Circuit | Expected Gain | Recorded Gain |
    |:-------:|:-------------:|:-------------:|
    | 1 | 1 | ~1 |
    | 2 | 40 |  |
    | 3 | 1500 |  |
As described in the conclusion, each amplifier circuit performed generally as expected when comparing the waves shown on the o-scope with the given equations for each circuit. We did not measure or calculate the actual gain for circuits 2 or 3 during the lab, as the only data we took was photos of the o-scope. However, based on the photos we have, it seems like the actual gain for both circuits 2 and 3 was much lower than the expected.

- Comment on the limits of op amp circuits with respect to maximum output voltage.
  - The 8 pin DIP op amp chip is only accurate when the voltage supplied is between -12V and 12V. Outside of that range, it does not produce the expected $V_{out}$, since the LM741 op amp does not use rail-to-rail. This is demonstrated in the circuit 1 section. 


- Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?
  - The op amps are generally symmetric, as they are designed to be, but there are slight differences between the positive and negative voltages. This may be due to differing input bias currents from the fabrication of the component.



***Part 2 Discussion Question:*** 
- Did the integrating and differentiating circuits perform the mathematical operations expected? Explain.

  - Yes. For the integrating circuit, the oscilloscope shows the integral of the input voltage. The differentiating circuit shows the derivative of the input voltage.

## Conclusion
This lab demonstrated how to use an op amp, specifically the 8 pin DIP op amp chip, in basic amplifying and signal conditioning circuits. Part one of this lab demonstrated that these op amps are mostly effective when used at voltages between -12V and +12V. This is shown in our data from circuit one, where the output voltage is almost exactly the negative value of the input voltage, except for the data points where $V_{in}$ is greater than 12V or less than -12V. For circuits 2-6, the waves on the o-scope, shown in the pictures above, clearly depict how the op amp functions in each different configuration. Circuits 2 and 3 show how an inverting op amp inverts the voltage from positive to negative, and comparing the two circuits shows a clear difference between a moderate and high gain. The o-scope readings for circuit 4 demonstrate how a voltage follower has a gain of 1, because the waves for $V_{in}$ (yellow) and $V_{out}$ (blue) are the same height and are almost identical. The o-scope results for circuit 5 show that the integrating op amp integrated $V_{in}$, which converted it from a sine wave (yellow) to a cosine wave (blue). Circuit 6 demonstrated how the differentiating op amp converts the square $V_{in}$ wave (yellow) into a spiky wave (blue) by differentiating the input.  