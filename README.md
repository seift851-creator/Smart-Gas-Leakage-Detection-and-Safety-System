# Smart-Gas-Leakage-Detection-and-Safety-System
code = r'''#define gasSensor A0
#define buzzer 8
#define led 7
#define relay 9

int gasValue = 0;
int threshold = 400; // يمكن تعديلها حسب الحاجة

void setup() {
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);
  pinMode(relay, OUTPUT);

  Serial.begin(9600);

  digitalWrite(buzzer, LOW);
  digitalWrite(led, LOW);
  digitalWrite(relay, LOW);
}

void loop() {
  gasValue = analogRead(gasSensor);

  Serial.print("Gas Value: ");
  Serial.println(gasValue);

  if (gasValue > threshold) {
    digitalWrite(buzzer, HIGH);
    digitalWrite(led, HIGH);
    digitalWrite(relay, HIGH);

    Serial.println("Gas Leakage Detected!");
  } 
  else {
    digitalWrite(buzzer, LOW);
    digitalWrite(led, LOW);
    digitalWrite(relay, LOW);

    Serial.println("Safe Environment");
  }

  delay(1000);
}
'''
path = "/mnt/data/gas_leakage_project.ino"
with open(path, "w", encoding="utf-8") as f:
    f.write(code)
path
