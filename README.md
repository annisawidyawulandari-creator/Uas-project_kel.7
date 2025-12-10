Project-Uas-kel.-7_Tk5a
Sistem Pet Fedder otomatis(menggunakan serangan fault Injection) 
Kelompok 7 terdiri dari :

Rizky nauval
M. Rikki
M. Raya Islami
Annisa widia
Roby Pamula 
Disini Kami memilih Pet Fedder karena terinspirasi untuk memudahkan kucing mengambil makanan Pada tahap pengujian, sistem diberikan input palsu melalui mode simulasi fault injection. Teknik ini mensimulasikan skenario serangan manipulasi data sensor tanpa menanamkan kode berbahaya. Tujuannya untuk mengobservasi respon aktuator (servo) saat sistem menerima informasi yang tidak valid.
Dalam kode Pet Feeder, fault injection dilakukan dengan fitur TEST_ON, di mana nilai jarak sensor tidak diambil dari ultrasonik, tetapi diganti angka acak. Proyek Arduino menggunakan sensor ultrasonik dan servo.

CODINGAN :
#include <Servo.h>

// ===== PIN ===== #define trigPin 9 #define echoPin 10 #define servoPin 6
Servo servoFeeder;
long duration; int distance;

// ===== MODE SIMULASI GANGGUAN ===== bool faultTestMode = false;
void setup() { Serial.begin(9600); randomSeed(analogRead(A0)); // seed random
pinMode(trigPin, OUTPUT); pinMode(echoPin, INPUT);
servoFeeder.attach(servoPin); servoFeeder.write(0); // posisi awal TERTUTUP
Serial.println("=== SMART PET FEEDER ==="); Serial.println("Ketik: TEST_ON / TEST_OFF"); }

void loop() {
// ===== CEK PERINTAH SERIAL ===== if (Serial.available()) { String cmd = Serial.readStringUntil('\n'); cmd.trim();
if (cmd == "TEST_ON") {
  faultTestMode = true;
  Serial.println(">> Mode Output Acak AKTIF");
}
if (cmd == "TEST_OFF") {
  faultTestMode = false;
  Serial.println(">> Mode Output Acak NONAKTIF");
}
}

// ===== SENSOR ULTRASONIK ===== if (faultTestMode) { distance = random(2, 100);   // jarak acak } else { digitalWrite(trigPin, LOW); delayMicroseconds(2); digitalWrite(trigPin, HIGH); delayMicroseconds(10); digitalWrite(trigPin, LOW);
duration = pulseIn(echoPin, HIGH, 30000);
if (duration == 0) return;
distance = duration * 0.034 / 2;
}

// ===== LOGIKA SERVO ===== if (faultTestMode) { // Gerakan servo acak saat mode aktif int posisi = random(0, 180); servoFeeder.write(posisi);
Serial.print("MODE ACAK | Servo: ");
Serial.print(posisi);
Serial.print("° | Jarak(sim): ");
Serial.print(distance);
Serial.println(" cm");
} else { // Mode normal if (distance < 15) { servoFeeder.write(90);   // BUKA Serial.print("Jarak: "); Serial.print(distance); Serial.println(" cm → SERVO TERBUKA"); } else { servoFeeder.write(0);    // TUTUP Serial.print("Jarak: "); Serial.print(distance); Serial.println(" cm → SERVO TERTUTUP"); } }
delay(200); }


MITIGASI:
1. password
   cpp
// DI KODE LAMA (Berbahaya):
if (cmd == "TEST_ON") {  // SIAPA PUN BISA SURUH!

// DI KODE BARU (Aman):
String password = "KELOMPOK7";  // Password kita
if (cmd == password + "_TEST_ON") {
    // Harus ketik: "KELOMPOK7_TEST_ON"

  2.Double checking data sensor
BACA SENSOR 3 KALI, AMBIL NILAI TENGAH
int bacaSensorYangAman() {
  int jarak[3];
  
  for(int i=0; i<3; i++) {
    jarak[i] = bacaSensor();  // baca sensor
    delay(50);                // tunggu sebentar
  }
  
  // Urutkan, ambil nilai tengah (median)
  // Ini menghilangkan nilai ekstrem
  return nilaiTengah(jarak[0], jarak[1], jarak[2]);
}


Kesimpulan
 Smart Pet Feeder otomatis dapat memberi makan hewan secara mandiri dengan membaca jarak pakan menggunakan sensor ultrasonik dan menggerakkan servo untuk membuka atau menutup katup makanan. Sistem juga memiliki mode simulasi gangguan untuk menguji respon alat ketika data sensor tidak valid. Pengujian ini menunjukkan cara kerja IoT serta pentingnya keamanan dan ketahanan sistem terhadap error

