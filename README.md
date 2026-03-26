# vibrotactile-stim

Vibrotactile arm stimulators for attentional cues. These were used in a series of neuroscience experiment to study the effect of attention to either the left or right arm on a secondary task.

![stimulator overview](./media/device-overview.jpg)

Haptic actuators ([Titan Haptics Drake](https://titanhaptics.com/drake/)) are driven by a stereo audio amplifier ([Adafruit MAX9744 breakout](https://www.adafruit.com/product/1752)). The amplifier is connected to a PC with a standard 3.5mm aux cable, allowing experiments to be run with any desired software that can output stereo audio. The timing of stimulation between arms is well-controlled by using stereo output from the PC (L/R channels corresponding to left and right arms). Stimulation intensity is coarsely controlled by an analog potentiometer, with fine-grained control possible by varying the amplitude of the stereo audio waveforms (e.g. more stimulation to one arm than the other).

![device attached](./media/device-attached.jpg)

A velcro band secures each stimulator to the arms. A snap-fit cover for the 3D-printed case prevents the velcro band from slipping. A convex bump (similar to fitness tracking watches) transmits vibration from the haptic actuator to the arm, allowing a consistent contact patch and pressure for stimulation regardless of arm/wrist size.

# Printing and Assembly

Files for 3D printing are available on [OnShape](https://cad.onshape.com/documents/0040576a95694146d5fbdbb0/w/731d4b2310d0e7d4028ab98d/e/2813ddba25609b682eb7f1b9). The combined part `tachammer-case-cover-2x` includes both cases and covers in a single part that can be broken apart by hand (useful for 3D printing shops that charge a base fee per part). I recommend using SLS or MJF nylon (the ones pictured above are in grey PA12 MJF).

![3D model screenshot](./media/device-printing.png)

The case cover snaps on and hinges from either side. The cover can be removed the same way (by hinging or snapping fully off) to attach different velcro straps or replace components.

The haptic motor leads are soldered to a 3.5mm audio jack, and a thin nut secures the audio jack to the case. All other cables are standard 3.5mm audio/aux cables and do not require any soldering.
