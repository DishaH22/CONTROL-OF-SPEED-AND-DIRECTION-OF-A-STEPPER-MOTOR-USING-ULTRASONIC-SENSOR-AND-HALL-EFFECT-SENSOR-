# CONTROL-OF-SPEED-AND-DIRECTION-OF-A-STEPPER-MOTOR-USING-ULTRASONIC-SENSOR-AND-HALL-EFFECT-SENSOR-
this project demonstrates a simple and an easy method on how the speed and the direction of a stepper motor can be controlled by : the hall effect sensor and the ultrasonic sensor. The 2 white and red LEDs indicated the direction of the stepper motor. Tools : Arduino(C++)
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
 
Fig a: schematic diagram for the connections
<img width="730" height="481" alt="image" src="https://github.com/user-attachments/assets/374f2d13-df77-4e38-940b-bf38d74d0171" />

<img width="268" height="352" alt="image" src="https://github.com/user-attachments/assets/75e33441-641f-4871-a376-20baf22c55ad" />
Fig 1: the stepper motor rotates in the clockwise direction
<img width="691" height="301" alt="image" src="https://github.com/user-attachments/assets/bbb5d47b-dbc1-4ad1-a81d-63afb509f2f5" />

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/a77497d5-4b2f-4b9c-8b70-bb871c4a8a6d" />


