```c
void setup() {
    pinMode(3, OUTPUT);
    pinMode(7, INPUT);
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
}
```