Welcome to the SeniorDesign_RCDA_2014 wiki!

# Antenna Subsystem

# Control Subsystem

# Impedance Tuning Subsystem

# Pump Subsystem
This subsystem involves designing the reactive element for the fluid variation of the antenna array. The fluid control system consists of a length of plastic tubing fitted with fluid level sensors and a peristaltic pump attached at its base. The actual physical dimensions of the tubing will be dependent on the operating frequency, which in this case is set to 2.4 GHz. The reactive fluid in the tube is designed to be able to move a total of three quarter wavelengths, which corresponds to approximately 10 cm.

For this design, a peristaltic pump was chosen due to the heavy and viscous nature of the liquid metal (EGAIN) involved.  The pump will be attached to the base of the tubing. It is also reversible, allowing the movement of fluid both up and down along the tube. A 1-cm length of Fluoriner, a type of non-conductive liquid, is inserted below the reactive fluid to act as a pushing fluid. The pump will be linked and controlled via an Arduino Uno microcontroller to the main control board.

The fluid level sensor implements a simple resistive circuit containing several probes that are fitted into the side of the tubing at equally spaced heights. When the conductive push fluid (saltwater) is in contact with the base probe and another along the tube, the circuit will complete and give a voltage reading, indicating the presence of the fluid at that corresponding height. A sensitivity of 1 cm is needed, hence a probe will be placed every 1 cm from the base to a maximum height of 10 cm. The sensor circuit would also be linked to the main control board using an Arduino Uno microcontroller, and will be programmed to read the output at each probe height to determine the current fluid height. 

Arduino code:
    ##define E1 10  // motor enable 
#define I1 8  // motor input 1 
#define I2 9  // motor input 2 

#define selA0 5 // decoder input A0
#define selA1 4 // decoder input A1
#define selA2 3 // decoder input A2
#define E3 2 // decoder input enable 3
//const int selA0 = 5;
//const int selA1 = 4;
//const int selA2 = 3;
//const int E3 = 2;
 
void setup() { 
  // initialize sensor outputs
  pinMode(selA0, OUTPUT);
  pinMode(selA1, OUTPUT);
  pinMode(selA2, OUTPUT);
  
  digitalWrite(selA0, LOW);
  digitalWrite(selA1, LOW);
  digitalWrite(selA2, LOW);
  digitalWrite(E3, HIGH); 
  
  // initialize pump outputs
  pinMode(E1, OUTPUT); // Enable 
  pinMode(I1, OUTPUT); // Input 1
  pinMode(I2, OUTPUT); // Input 2
  
  Serial.begin(9600);    
  analogWrite(E1, 200); // set pump rate (0-255)
  
  Serial.println("Type 'u' to move up or 'd' to move down:");
}
 
void loop() {
    
  if(Serial.available())
  {
    char ch = Serial.read();
    switch(ch) {
    case 'f': // pump liquid forward continuously
      digitalWrite(I1, LOW);
      digitalWrite(I2, HIGH);
      break;
    case 'r': // pump liquid backward continuously
      digitalWrite(I1, HIGH);
      digitalWrite(I2, LOW);
      break;
    case 'u': // move liquid up
      digitalWrite(I1, LOW);
      digitalWrite(I2, HIGH);
      delay(350);
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);
      break;
    case 'd': // move liquid down
      digitalWrite(I1, HIGH);
      digitalWrite(I2, LOW);
      delay(350);
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);
      break;
    default:
    //turn off pump
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);            
    }        
  }
    /*turn on LED 1 */
  digitalWrite(selA0, LOW);
  digitalWrite(selA1, LOW);
  digitalWrite(selA2, LOW);

  /*turn on LED 2 */
  digitalWrite(selA0, HIGH);
  digitalWrite(selA1, LOW);
  digitalWrite(selA2, LOW);  
 
    /*turn on LED 3 */
  digitalWrite(selA0, LOW);
  digitalWrite(selA1, HIGH);
  digitalWrite(selA2, LOW);
  
}

 
void loop() {
    
  if(Serial.available())
  {
    char ch = Serial.read();
    switch(ch) {
    case 'f': // pump liquid forward continuously
      digitalWrite(I1, LOW);
      digitalWrite(I2, HIGH);
      break;
    case 'r': // pump liquid backward continuously
      digitalWrite(I1, HIGH);
      digitalWrite(I2, LOW);
      break;
    case 'u': // move liquid up
      digitalWrite(I1, LOW);
      digitalWrite(I2, HIGH);
      delay(350);
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);
      break;
    case 'd': // move liquid down
      digitalWrite(I1, HIGH);
      digitalWrite(I2, LOW);
      delay(350);
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);
      break;
    default:
    //turn off pump
      digitalWrite(I1, LOW);
      digitalWrite(I2, LOW);            
    }        
  }
    /*turn on LED 1 */
  digitalWrite(selA0, LOW);
  digitalWrite(selA1, LOW);
  digitalWrite(selA2, LOW);

  /*turn on LED 2 */
  digitalWrite(selA0, HIGH);
  digitalWrite(selA1, LOW);
  digitalWrite(selA2, LOW);  
 
    /*turn on LED 3 */
  digitalWrite(selA0, LOW);
  digitalWrite(selA1, HIGH);
  digitalWrite(selA2, LOW);
  
}