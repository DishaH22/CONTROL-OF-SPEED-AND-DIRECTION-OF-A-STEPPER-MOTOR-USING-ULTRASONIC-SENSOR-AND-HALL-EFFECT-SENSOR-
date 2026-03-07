# CONTROL-OF-SPEED-AND-DIRECTION-OF-A-STEPPER-MOTOR-USING-ULTRASONIC-SENSOR-AND-HALL-EFFECT-SENSOR-
# Stepper Motor Speed and Direction Control using Ultrasonic and Hall Effect Sensors

## Overview
This project demonstrates the control of speed and direction of a stepper motor using an ultrasonic sensor and a hall effect sensor. The system uses an Arduino microcontroller to process sensor data and adjust the motor operation accordingly.

The ultrasonic sensor detects the distance of an object and changes the motor speed based on the measured distance. The hall effect sensor provides feedback about the motor's rotation and direction.

## Components Used
- Arduino Uno
- Ultrasonic Sensor (HC-SR04)
- Hall Effect Sensor
- Stepper Motor
- Stepper Motor Driver
- Breadboard
- Connecting Wires
- Power Supply

## System Block Diagram
<img width="536" height="703" alt="Screenshot 2026-03-06 215559" src="https://github.com/user-attachments/assets/7cdcf975-0fef-46be-8f41-f5b246b91aed" />


## Circuit Diagram
<img width="730" height="481" alt="image" src="https://github.com/user-attachments/assets/d702770b-f110-4286-9465-ad09f81664eb" />


## Hardware Setup
<img width="691" height="301" alt="image" src="https://github.com/user-attachments/assets/82171bc9-a1b0-4502-a46d-298f03db2ffb" />
<img width="700" height="800" alt="Screenshot 2026-03-06 222007" src="https://github.com/user-attachments/assets/570bcd3a-840d-4ae2-857e-c98841415d1a" />


## Working Principle
1. The ultrasonic sensor measures the distance between the object and the sensor.
2. The Arduino processes the sensor data.
3. Based on the distance value, the speed of the stepper motor is adjusted.
4. The hall effect sensor detects the motor rotation and provides feedback for direction and speed monitoring.

## Features
- Distance-based motor speed control
- Direction monitoring using hall effect sensor
- Real-time sensor feedback
- Simple Arduino-based control system

## Applications
- Industrial automation systems
- Robotics
- Distance-based motor control systems
- Smart mechanical control systems

## Technologies Used
- Arduino Programming
- Embedded Systems
- Sensor Integration
- Motor Control Systems
  
## CODES
For the code to work , the new ping master library was downloaded from [https://github.com/microflo/NewPing/blob/master/NewPing.h]
#include <Stepper.h>

// Define number of steps per revolution:
const int stepsPerRevolution = 48;
// Give the motor control pins names:

#define pwmA 3
#define pwmB 11
#define brakeA 9
#define brakeB 8
#define dirA 12
#define dirB 13

// Initialize the stepper library on the motor shield:
Stepper myStepper = Stepper(stepsPerRevolution, dirA, dirB);
#include <NewPing.h>

#define TRIGGER_PIN  7  // Arduino pin tied to trigger pin on the ultrasonic sensor.
#define ECHO_PIN     6  // Arduino pin tied to echo pin on the ultrasonic sensor.
#define MAX_DISTANCE 400 //

float distance;
NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE);

#define HALL_SENSOR 10
#define LED_ONE 5
#define LED_TWO 2
int directione;

void setup() {
  Serial.begin(9600);
  // Set the PWM and brake pins so that the direction pins can be used to control the motor:
  pinMode(pwmA, OUTPUT);
  pinMode(pwmB, OUTPUT);
  pinMode(brakeA, OUTPUT);
  pinMode(brakeB, OUTPUT);
  digitalWrite(pwmA, HIGH);
  digitalWrite(pwmB, HIGH);
  digitalWrite(brakeA, LOW);
  digitalWrite(brakeB, LOW);
  // Set the motor speed (RPMs):
  myStepper.setSpeed(200);
  pinMode(HALL_SENSOR,INPUT);
  pinMode(LED_ONE,OUTPUT);
  pinMode(LED_TWO,OUTPUT);
  digitalWrite(LED_ONE,LOW);
  digitalWrite(LED_TWO,LOW);
  
}
void runmotor() {
  // Step one revolution in one direction:
  digitalWrite(brakeA, LOW);
  digitalWrite(brakeB, LOW);
  digitalWrite(LED_ONE,HIGH);
  digitalWrite(LED_TWO,LOW);
  myStepper.step(200);
  delay(500);
  /*Step on revolution in the other direction:
  myStepper.step(-200);
  delay(2000);*/

}
void runmotor2(){
  digitalWrite(brakeA, LOW);
  digitalWrite(brakeB, LOW);
  digitalWrite(LED_ONE,LOW);
  digitalWrite(LED_TWO,HIGH);
  myStepper.step(-200);
  delay(500);
  /*Step on revolution in the other direction:
  myStepper.step(-200);
  delay(2000);*/
  }

void loop(){
  directione = !digitalRead(HALL_SENSOR);
  if(directione ==1){
    runmotor();
  }
  else{
    runmotor2();
    }
    distance = sonar.ping_cm();
    if (distance>= 5 && distance<= 20  ){

    stopmotor();
    delay(5000);
   
    
    }
  
  }


void stopmotor(){
  digitalWrite(brakeA, HIGH);
  digitalWrite(brakeB, HIGH);
  
  }



## Author
Disha Harwalkar  
M.Sc. Electrical & Electronic Engineering


