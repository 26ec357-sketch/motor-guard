# motor-guard
Motor Guard is a safety system designed to protect electric motors from overload, overheating, and abnormal operating conditions. It helps prevent motor damage, improves operational reliability, extends motor life, and ensures safe and efficient performance in industrial applications.

#define CURRENT_SENSOR A0
#define TEMP_SENSOR A1

#define RELAY 8
#define BUZZER 10
#define LED 11
#define RESET_BUTTON 7

// Adjust these values for your motor
float maxCurrent = 2.0;
float maxTemperature = 60.0;

// ACS712 calibration
float sensitivity = 0.100; // 20A model: 100mV/A
float zeroCurrentVoltage = 2.50;

bool motorFault = false;

void setup() {
  Serial.begin(9600);

  pinMode(RELAY, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(LED, OUTPUT);
  pinMode(RESET_BUTTON, INPUT_PULLUP);

  // Assumes active HIGH relay module
  digitalWrite(RELAY, LOW);
  digitalWrite(BUZZER, LOW);
  digitalWrite(LED, LOW);

  Serial.println("MOTOR GUARD SYSTEM STARTED");
}

void loop() {

  int currentValue = analogRead(CURRENT_SENSOR);
  int tempValue = analogRead(TEMP_SENSOR);

  float voltage = currentValue * (5.0 / 1023.0);

  float current = abs(
    (voltage - zeroCurrentVoltage) / sensitivity
  );

  float temperature = tempValue * (5.0 / 1023.0) * 100.0;

  Serial.print("Current: ");
  Serial.print(current);
  Serial.print(" A | Temperature: ");
  Serial.print(temperature);
  Serial.println(" C");

  // Protection system
  if (current > maxCurrent ||
      temperature > maxTemperature) {

    motorFault = true;
  }

  if (motorFault) {
    digitalWrite(RELAY, LOW);
    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED, HIGH);

    Serial.println("WARNING: MOTOR FAULT!");
  }
  else {
    digitalWrite(RELAY, HIGH);
    digitalWrite(BUZZER, LOW);
    digitalWrite(LED, LOW);
  }

  // Manual fault reset
  if (digitalRead(RESET_BUTTON) == LOW) {
    delay(50);

    if (digitalRead(RESET_BUTTON) == LOW) {
      if (current <= maxCurrent &&
          temperature <= maxTemperature) {
        motorFault = false;
      }
    }
  }

  delay(500);
}
