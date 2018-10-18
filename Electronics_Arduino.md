```c
void setup() {
    pinMode(3, OUTPUT);
    pinMode(7, INPUT);
    Serial.begin(9600); //init serial communication, at 9600 bits per second
}


void loop() {
    digitalWrite(3, HIGH);
    delay(400);
    if (digitalRead(7) == HIGH) {
        digitalWrite(3, HIGH);
    }
    else {
        digitalWrite(3, LOW);
    }
    analogRead(A0); //Read analog signal from pin A0
    analogWrite(2, 255); //Write value 255 through pin 2 as PWM 
}
```