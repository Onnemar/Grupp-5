# 67Robot onu Uuno Kuuskendseitse:)

### Projekti eesmärk:

- Projekti eesmärgiks oli luua robot, mis liigse süvenemise ajal segaks kasutajat, et vältida ajataju kadu.
- Seadet saab kasutada näiteks meelelahutuseks, inimeste üllatamiseks ja tähelepanu juhtimiseks.
- Peamised komponendid: arduino mikrokontroller, mp3 mängija, servo mootor, kõlarid ja pasiivne infrapunaandur.

### Sisendid:

- OFF nupp -> arduino mõõdab nupu signaali
- liikumine -> PIR sensor loeb infrapuna muutumist

### Väljundid:

- muusika hakkab mängima / muusika lõppeb -> mp3 mängija
- käed hakkavad liikuma / lõpetavad liikumise -> servo mootor
- PIR andur lõpetab / alustab infrapuna mõõtmist -> PIR andur


### Komponendid:

- DFPlayer
- 2 kõlarit
- Servo mootor
- Nupp
- Arduino R4 wifi
- 4 AA patareid
- Pasiivne infapunaandur - PIR


### Valmistamine:

Ümbrise jaoks kasutades papp karpi, lõigake kaks ava ja kinnitage esi plaadi ülemisse osas sissepoole kõlarid kahepoolse teibiga. Karbi küljele teha augud, läbi mille lähevad traadid, mis on rootori küljes. Tee kõlaritest alla keskele kaks auku, läbi mille lähevad nupu juhtmed karbi sisse.
Kui servo mootor on 90 kraadi seisundis, lisa risti seisundisse traat ja otsad väänata risti vastandikult mootorile. Sensori jaoks teha auk ja kinnitada nupust allapoole.
Laadida mp3 mängijale heli fail. Nimi peab olema 0001.mp3.


### Ühendused:

Joonisel on kasutatud Uno R3 asemel kasutada Arduino R4 wifi ja DIP switchi asemel dfplayer, ning servo on 3 juhtmega


[link joonisele](https://www.tinkercad.com/things/3GelhVMw0cE-bodacious-albar-jaagub?sharecode=HPGOQ3_pw4c-1Dmf1js5uBEWLZD1iG6T040m8Y_uBEo)


### Kasutamine:

PIR andurist mööda liikudes, hakkab mp3 mängijast mängima muusika ja servo hakkab liigutama roboti käsi. Pärast seda nupule vajutades jääb seisma ja pärast viite sekundit hakkab PIR uuesti liikumist ootama.

### Valminud robot:

<img width="720" height="1242" alt="image" src="https://github.com/user-attachments/assets/a442dfa1-05d2-4eb2-8250-1be7e55aee2f" />


### Arduino sketch kood:

```
#include <Servo.h>
#include <SoftwareSerial.h>
#include <DFRobotDFPlayerMini.h>

// DFPlayer Mini
SoftwareSerial mp3Serial(10, 11); // RX = D10, TX = D11
DFRobotDFPlayerMini player;

// Servo mootor
Servo mootor;

// Nupp 1
const int nupp1 = 5;

// PIR andur
const int pirAndur = 6;

// Servo viik
const int servoViik = 3;

// Muutujad
bool mootorSees = false;

bool eelmineNupp1 = HIGH;
bool eelminePIR = LOW;

bool pirAktiivne = true;

unsigned long ootamiseAlgus = 0;
unsigned long mootoriAeg = 0;

int mootoriAsend = 120;

void setup() {

  pinMode(nupp1, INPUT_PULLUP);

  // PIR andur
  pinMode(pirAndur, INPUT);

  Serial.begin(115200);
  mp3Serial.begin(9600);

  delay(2000);

  // DFPlayer käivitamine
  if (!player.begin(mp3Serial, true, true)) {

    Serial.println("DFPlayer ei vasta!");

    while (true) {
      delay(100);
    }

  } else {

    Serial.println("DFPlayer vastab!");

  }

  player.volume(30);

  // Servo alguses välja lülitatud
  mootor.detach();
}



void loop() {

  bool nupp1Olek = digitalRead(nupp1);
  bool pirOlek = digitalRead(pirAndur);

  // NUPP 1 - peatab süsteemi
  if (nupp1Olek == LOW && eelmineNupp1 == HIGH) {

    player.stop();

    mootorSees = false;
    mootor.detach();

    pirAktiivne = false;
    ootamiseAlgus = millis();

    Serial.println("Süsteem peatatud!");
    Serial.println("PIR ootab 5 sekundit!");
  }

  eelmineNupp1 = nupp1Olek;

  // PIR paus
  if (!pirAktiivne) {

    if (millis() - ootamiseAlgus >= 5000) {

      pirAktiivne = true;

      // Uuesti alustamisel lähtestame PIR oleku
      eelminePIR = LOW;

      pirOlek = digitalRead(pirAndur);

      Serial.println("PIR uuesti aktiveeritud!");
      Serial.println("Liikumise jälgimine jätkub!");

    } else {

      delay(10);
      return;
    }
  }

  // PIR liikumise tuvastamine
  if (pirOlek == HIGH && eelminePIR == LOW) {

    // Ootame 500 ms ja kontrollime uuesti
    delay(500);

    if (digitalRead(pirAndur) == HIGH) {

      if (!mootorSees) {

        mootorSees = true;

        player.loop(1);

        mootor.attach(servoViik, 500, 2500);

        mootoriAsend = 120;
        mootor.write(mootoriAsend);

        mootoriAeg = millis();

        Serial.println("Liikumine tuvastatud!");
        Serial.println("Muusika ja servo käivitatud!");
      }
    }
  }

  eelminePIR = digitalRead(pirAndur);

  // Servo liikumine iga sekundi järel
  if (mootorSees) {

    if (millis() - mootoriAeg >= 1000) {

      mootoriAeg = millis();

      if (mootoriAsend == 120) {
        mootoriAsend = 60;
      } else {
        mootoriAsend = 120;
      }

      mootor.write(mootoriAsend);
    }
  }

  delay(10);
}

```
