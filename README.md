# Animatronic Flopping Fish

A 3D-printed, servo-driven animatronic fish designed to replicate realistic flopping movements. Built with Arduino control and customizable code for motion patterns.

## Demo

[![Demo Video](https://img.youtube.com/vi/cgwotqiWc_Y/0.jpg)](https://youtube.com/shorts/cgwotqiWc_Y?si=5QF_pSWq-hvTNy_3)

## Hardware Requirements

- Arduino (Uno/Nano)
- Adafruit PWM Servo Driver (PCA9685)
- 6 Servo motors
- Potentiometers (3x for X, Y, and trim control)
- Push button switch
- 3D printed fish body

## 3D Models

The 3D models for this project are included in the repository. You can print these models to build your own animatronic fish.

## Arduino Code

```cpp
#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();

#define SERVOMIN  140 // this is the 'minimum' pulse length count (out of 4096)
#define SERVOMAX  520 // this is the 'maximum' pulse length count (out of 4096)

uint8_t servonum = 0;

int xval;
int yval;

int lexpulse;
int rexpulse;

int leypulse;
int reypulse;

int uplidpulse;
int lolidpulse;

int trimval;

const int analogInPin = A0;
int sensorValue = 0;
int outputValue = 0;
int switchval = 0;

void setup() {
  Serial.begin(9600);
  Serial.println("8 channel Servo test!");
  pinMode(analogInPin, INPUT);
  pinMode(2, INPUT);
 
  pwm.begin();
  
  pwm.setPWMFreq(60);  // Analog servos run at ~60 Hz updates

  delay(10);
}

void setServoPulse(uint8_t n, double pulse) {
  double pulselength;
  
  pulselength = 1000000;   // 1,000,000 us per second
  pulselength /= 60;   // 60 Hz
  Serial.print(pulselength); Serial.println(" us per period"); 
  pulselength /= 4096;  // 12 bits of resolution
  Serial.print(pulselength); Serial.println(" us per bit"); 
  pulse *= 1000000;  // convert to us
  pulse /= pulselength;
  Serial.println(pulse);
}

void loop() {
  xval = analogRead(A1);
  lexpulse = map(xval, 0, 1023, 390, 270); // Reversed direction for lexpulse
  rexpulse = lexpulse;

  switchval = digitalRead(2);
    
  yval = analogRead(A0);
  leypulse = map(yval, 0, 1023, 280, 400);
  reypulse = map(yval, 0, 1023, 400, 280);

  trimval = analogRead(A2);
  trimval = map(trimval, 320, 580, -40, 40);
  uplidpulse = map(yval, 0, 1023, 280, 420);
  uplidpulse += (trimval - 40);
  uplidpulse = constrain(uplidpulse, 280, 400);
  lolidpulse = map(yval, 0, 1023, 410, 280);
  lolidpulse += (trimval / 2);
  lolidpulse = constrain(lolidpulse, 280, 400);      
    
  pwm.setPWM(0, 0, lexpulse);
  pwm.setPWM(1, 0, leypulse);
  pwm.setPWM(2, 0, rexpulse);
  pwm.setPWM(3, 0, reypulse); 

  if (switchval == HIGH) {
    pwm.setPWM(4, 0, 240);
    pwm.setPWM(5, 0, 240);
  } else if (switchval == LOW) {
    pwm.setPWM(4, 0, uplidpulse);
    pwm.setPWM(5, 0, lolidpulse);
  }

  Serial.println(lexpulse);
  delay(5);
}
```

## Wiring

- A0: Y-axis potentiometer
- A1: X-axis potentiometer  
- A2: Trim potentiometer
- Pin 2: Switch input
- PWM channels 0-5: Servo motors

## Features

- Real-time servo control via potentiometers
- Eye movement coordination
- Switch-controlled eyelid operation
- Trim adjustment for fine-tuning
- Serial output for debugging
