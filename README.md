# EMA
ELEKTROMANYETİK ALANLAR TEORİSİ PID KONTROLLÜ MAGLEV PROTOTİPİ
#define SENSOR_PIN A0
#define MOSFET_PIN 9

// ===== PID KAZANÇLARI =====
float Kp = 5.0;     // ÇEKİŞ GÜCÜ
float Ki = 0.03;    // AĞIRLIK DENGE
float Kd = 0.8;     // TİTREŞİM SÖNÜMLEME

// ===== HEDEF =====
int hedef = 655;    // Sensörde havada durmasını istediğin değer

// ===== SINIRLAR =====
int pwmMax = 200;
int pwmMin = 0;

// ===== PID DEĞİŞKENLERİ =====
float hata = 0;
float oncekiHata = 0;
float integral = 0;

unsigned long oncekiZaman = 0;

void setup() {
  pinMode(MOSFET_PIN, OUTPUT);
  Serial.begin(9600);
  oncekiZaman = millis();
}

void loop() {
  unsigned long simdi = millis();
  float dt = (simdi - oncekiZaman) / 1000.0;
  if (dt <= 0) dt = 0.001;

  int sensor = analogRead(SENSOR_PIN);

  hata = hedef - sensor;

  // ===== PID HESAPLAMA =====
  integral += hata * dt;
  float turev = (hata - oncekiHata) / dt;

  float cikis = (Kp * hata) + (Ki * integral) + (Kd * turev);

  int pwm = constrain((int)cikis, pwmMin, pwmMax);

  analogWrite(MOSFET_PIN, pwm);

  // ===== SERI MONITOR =====
  Serial.print("Sensor: ");
  Serial.print(sensor);
  Serial.print("  PWM: ");
  Serial.print(pwm);
  Serial.print("  Hata: ");
  Serial.println(hata);

  oncekiHata = hata;
  oncekiZaman = simdi;

  delay(2);
}
