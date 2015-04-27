Welcome to the SeniorDesign_RCDA_2014 wiki!

# Antenna Subsystem

# Control Subsystem

# Impedance Tuning Subsystem

# Pump Subsystem
This subsystem involves designing the reactive element for the fluid variation of the antenna array. The fluid control system consists of a length of plastic tubing fitted with fluid level sensors and a peristaltic pump attached at its base. The actual physical dimensions of the tubing will be dependent on the operating frequency, which in this case is set to 2.4 GHz. The reactive fluid in the tube is designed to be able to move a total of three quarter wavelengths, which corresponds to approximately 10 cm.
For this design, a peristaltic pump was chosen due to the heavy and viscous nature of the liquid metal (EGAIN) involved. The operating principle behind a peristaltic pump is the “alternating compression and relaxation of the tube drawing the contents into the tube [3].” The pump will be attached to the base of the tubing. It is also reversible, allowing the movement of fluid both up and down along the tube. A 1-cm length of Fluoriner, a type of non-conductive liquid, is inserted below the reactive fluid to act as a pushing fluid. The pump will be linked and controlled via an Arduino Uno microcontroller to the main control board.
The fluid level sensor implements a simple resistive circuit containing several probes that are fitted into the side of the tubing at equally spaced heights. When the conductive push fluid (saltwater) is in contact with the base probe and another along the tube, the circuit will complete and give a voltage reading, indicating the presence of the fluid at that corresponding height. A sensitivity of 1 cm is needed, hence a probe will be placed every 1 cm from the base to a maximum height of 10 cm. The sensor circuit would also be linked to the main control board using an Arduino Uno microcontroller, and will be programmed to read the output at each probe height to determine the current fluid height. A diagram of the subsystem is detailed in Figure 4.
The height of the fluid is determined by conduction through the corresponding sensor contacts plugged into the tubing. As the liquid level rises, it will be in contact with the sensor probes at increasing heights. Using a 3-8 decoder, each probe input will be read sequentially and with the aid of LEDs, the current height of the fluid can be determined.

