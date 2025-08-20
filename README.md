# Basic-Electronics-project-4
Inductor
// ESP32 Back EMF Detector
// Reads back EMF from a voltage divider connected to analog pin 35

const int emfPin = 35;   // Analog pin connected to voltage divider
const int threshold = 100; // Threshold to filter out noise

void setup() {
  Serial.begin(115200);
  Serial.println("ESP32 Back EMF Detector Initialized");
}

void loop() {
  int emfValue = analogRead(emfPin);

  if (emfValue > threshold) {
    Serial.print("Back EMF detected! Value: ");
    Serial.println(emfValue);
  }

  delay(100); // Small delay to reduce serial spam
}
