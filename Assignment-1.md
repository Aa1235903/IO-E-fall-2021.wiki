#define ledPin                          6                  
#define buttonPin                       4                  
#define lightPin                        A3                 
#define voltagePin                      A0                 
#define buttonTriggerValue              HIGH               
#define ledOn                           HIGH               //turn on LED lifht
#define ledOff                          LOW                //tuen off LED light

int readLightValue = 0;                                    
int readVoltageValue = 0;                                  
boolean buttonState = false;                               

void setup() {
  delay(500);                                              
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);                                
  digitalWrite(ledPin, ledOff);                            
  pinMode(buttonPin, INPUT);                               
  Serial.println(F("init ok!"));                          
}

void loop() {
  if (digitalRead(buttonPin) == buttonTriggerValue) {
    delay(50);                                                  
    if (digitalRead(buttonPin) == buttonTriggerValue) {
      Serial.println(F("button click"));                        
      if (buttonState == false) {
        buttonState = true;
        Serial.println(F("light sensor will control the LED light"));                        
      }
      else {
        buttonState = false;
        Serial.println(F("turn the potentiometer, the LED light will become dark"));       
      }
      Serial.print(F("buttonState:"));                          
      Serial.println(buttonState);                              
      while (digitalRead(buttonPin) == buttonTriggerValue);     
    }
  }

  if (buttonState == false) {                                   //turn the potentiometer, the LED light will become dark
    readVoltageValue = analogRead(voltagePin);
    int temp = map(readVoltageValue, 0, 1023, 0, 255);
    analogWrite(ledPin, temp);
  }
  else {                                                        //light sensor will control the LED light
    readLightValue = analogRead(lightPin);
    Serial.print("readLightValue:");
    Serial.println(readLightValue);
    int temp = map(readLightValue, 0, 1023, 0, 255);
    analogWrite(ledPin, temp);
  }
}

