# Radar-Detector
#include <Servo.h>

Servo radarServo;

const int trigPin = 9;
const int echoPin = 10;
const int servoPin = 6;
const int buzzer = 8;
const int led = 7;

long duration;
int distance;

void setup(){

  radarServo.attach(servoPin);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);

  Serial.begin(9600);
}

int getDistance(){

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);
  distance = duration * 0.034 / 2;

  if(distance==0 || distance>400) distance=400;

  return distance;
}

void alertON(int d){

  digitalWrite(led, HIGH);

  // closer object → faster beep (louder feeling)
  int beepDelay = map(d, 5, 30, 40, 200);
  beepDelay = constrain(beepDelay,40,200);

  tone(buzzer, 2000);   // high loud tone
  delay(beepDelay);
  noTone(buzzer);
  delay(beepDelay);
}

void alertOFF(){

  digitalWrite(led, LOW);
  noTone(buzzer);
}

void scanForward(){

  for(int pos=20; pos<=160; pos++){
    radarServo.write(pos);
    delay(18);

    int d = getDistance();

    if(d < 30) alertON(d);   // ONLY when object detected
    else alertOFF();
  }
}

void scanBackward(){

  for(int pos=160; pos>=20; pos--){
    radarServo.write(pos);
    delay(18);

    int d = getDistance();

    if(d < 30) alertON(d);
    else alertOFF();
  }
}

void loop(){

  scanForward();
  scanBackward();

}
