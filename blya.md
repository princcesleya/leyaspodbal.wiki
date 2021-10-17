int trigPin = 8; 
int echoPin = 7;  
 
void setup() { 
  Serial.begin (9600); 
  pinMode(8, OUTPUT); 
  pinMode(7, INPUT); 
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
} 
 
void loop() { 
  int duration, distance;

  digitalWrite(8, LOW); 
  delayMicroseconds(2); 

  digitalWrite(8, HIGH);

  delayMicroseconds(10); 
  digitalWrite(8, LOW); 

  duration = pulseIn(7, HIGH); 

  distance = duration / 58;
  
if (distance > 10)
{
  digitalWrite(6, HIGH);
  digitalWrite(5, LOW); 
  delay(1000); 
}
}