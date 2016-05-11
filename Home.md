 
# Hardware #

## Benötigte Teile ##

* DSM-Sendemodul
* Arduino Mini Pro 3,3V
* Duo-LED rot/grün
* 2x Widerstand 220R
* Taster
* Multiplex-Empfänger, der SRXL unterstützt   1)
* Akku (2s-Lipo, z.B. Hacker TOPFUEL ECO-RX 500-2S Pack)
* Servokabel 10cm
* Servoverlängerung 10cm
* Schalter zum Abschalten der Versorgungsspannung
* optional: Gehäuse (z.B. Kemo G01B)

1) folgende Empfänger sind zu empfehlen  
RX-4/9 FLEXX: Straßenpreis um 40,- Euro; gibt 13 Kanäle aus; SRXL v2 (noch nicht unterstützt!!!); kein Rückkanal  
RX-5 M-LINK/RX-7 M-LINK: Straßenpreis um 60,- Euro; SRXL v1; Rückkanal zur Überwachung der Akku-Spannung

## Schaltplan ##

                      .-------------------.      
                      |                   |
       M-Link         |                   |          Spektrum-Module
        .---.         |                   |              .---.
    Data| o-----------| RX            11  |----------------o | SIG
        |   |         |                   |              |   |
    Batt| o-----------| RAW           VCC |----------------o | VCC
        |   |         |                   |              |   |
    GND | o-----------| GND           GND |----------------o | GND
        '---'         |                   |              '---'
                      |                   |
                      |                   |
                      |                 6 |----------o> ShutDown (to power supply, optional)
                      |                   |
                      |                   |                     
                      |                 5 |--------------------------.
                      |                   |                          |
                      |                   |                          |
                      |                 7 |--------------.           |
                      |                   |              |           |
                      |                 8 |------.       |           |
                      |                   |      |       |           |
                      |                   |     .-.     .-.          |
                      '-------------------'     | |     | |          |
                      Arduino Mini Pro 3.3V     | |     | |          |
                                                '-'     '-'          |
                                                 |       |           |
                                                 | red   | green     |
                                                 V ->    V ->      | o
                                                 -       -       |=|>
                                                 |       |         | o
                                                 '-------'           |
                                                     |               |
                                                     |               |
                                                     |               |
                                                    ---             ---

## Pinbelegung des Arduino Mini Pro ##

[[images/ArduinoProMini_Front_3v3.jpg]] 

(C) Arduino [Creative Commons Attribution ShareAlike 3.0]


## Pinbelegung der verschiedenen DSM-Module ##

**Aktuell wird nur das Full Range Modul unterstützt.**

### Short Range Modul X10EMTX ###

Dieses Modul ist im Sender MLP4DSM verbaut.

Anleitung MLP4DSM: [http://www.e-fliterc.com/ProdInfo/Files/EFLH3000-Manual.pdf](http://www.e-fliterc.com/ProdInfo/Files/EFLH3000-Manual.pdf "Anleitung MLP4DSM")

    .
    |  O    O    O              |
    |  VCC  GND  RX             |
	'---------------------------'
    Ansicht von unten, untere Seite ist Platinenrand

* Betriebsspannung: 3,3V DC
* Baudrate: 131 oder 138 kBaud

Es gibt mindestens zwei Versionen des Moduls, die man optisch nicht unterscheiden kann. Erkennen kann man es an dem Quarz des Senders. Ist ein 4,194 MHz verbaut, erwartet das Modul eine Baudrate von 131 kBaud. Der Wert des Quarz des anderen Moduls ist aktuell nicht bekannt.


### Full Range Modul X1TXN, X1TXO ###

Dieses Modul ist in den folgenden Sendern verbaut: DX4, DX4e, DX5e, DX6i, HP6DSM und LP5DSM

Anleitung DX4e: [https://www.spektrumrc.com/ProdInfo/Files/SPMR4400-Manual.pdf](https://www.spektrumrc.com/ProdInfo/Files/SPMR4400-Manual.pdf "Anleitung DX4e")

    .
    |                                                        |
    |  O    O    O    O    O    O                            |
    |  O    O    O    O    O    O                            |
    |  RX                  VCC  GND                          | 
	'--------------------------------------------------------'
    Ansicht von unten, untere Seite ist Platinenrand

* Betriebsspannung: 3, V DC
* Baudrate: 125 kBaud


# Flashen der Software auf das Arduino-Board #

Die Software kann hier herunter geladen werden:
[https://github.com/patman13/SRXL2DSM-public/releases](https://github.com/patman13/SRXL2DSM-public/releases "Releases")

Um das hex-File in das Arduino-Board zu flashen, kann zum Beispiel eines der beiden Programme verwendet werden:
* PC: [http://xloader.russemotto.com/](http://xloader.russemotto.com/ "XLoader")
* Mac: [http://paulkaplan.me/HexUploader/](http://paulkaplan.me/HexUploader/ "HexUploader")


# Bedienung #

## Eingabe über Taster ##

### Bindevorgang ###
 
* Taster beim Einschalten gedrückt halten bis grüne LED leuchtet.
* Wenn grüne LED leuchtet Taster loslassen. --> Binden-Vorbereitung (grüne LED blitzt)
* Modell für das Binden vorbereiten (Akku anschliessen)
* Taster drücken und gedrückt halten (Binden beginnt) bis Modell gebunden ist.

### Reichweitentest ###

* Taster im Betrieb für mind. 5s gedrückt halten --> Reichweitentest wird gestartet (Taster kann nun losgelassen werden)
* Taster für mind. 5s gedrückt halten --> Reichweitentest wird beendet


##  Meldungen über LEDs ##

     Normaler Betrieb:		grün

     Binden-Vorbereitung:	grün blitzen              *    *   *   *   *   *
                                                       *** *** *** *** *** ***

     Binden:				grün blinken schnell      **  **  **  **  **  **
                                                        **  **  **  **  **  **

     Reichweitentest:		rot blitzen               *   *   *   *   *   *
                                                       *** *** *** *** *** ***

     Fehler:				rot blinken               ****    ****    ****
                                                           ****    ****    ****


# Vorbereitungen an der Fernsteueranlage #
  
## SRXL Version des Empfängers ##
Es gibt bei Multiplex zwei Versionen des SRXL Protokolls.
(siehe: [http://www.multiplex-rc.de/service/downloads/schnittstellenbeschreibungen.html?eID=dam_frontend_push&docID=4233](http://www.multiplex-rc.de/service/downloads/schnittstellenbeschreibungen.html?eID=dam_frontend_push&docID=4233 "SRXL-MULTIPLEX V2"))

Welche Version der jeweilige Empfänger ausgibt, muss der Anleitung des Empfängers entnommen werden.

**Aktuell wird nur die Version 1 unterstützt.**
                                                     
## SRXL (serielle Servoausgabe) am Empfänder aktivieren ##

* MULTIPLEX Launcher starten
* Unter „Weitere Einstellungen -> Optionen…“ folgenden Menüpunkt auswählen:
„Digitale Servodaten“
* Auf den Button „Übernehmen“ klicken.
* Auf den Button „Daten senden“ klicken.
* Auf den Button „Beenden“ klicken.
* MULTIPLEX Launcher schließen, Empfänger abstecken.


## Kanal-Zuordnung am Sender ##

    | Kanal | Funktion    | Reverse | Servoweg
    |-------|-------------|---------|-------------|
    | 1     | Gas         | nein    | -75% / +75%
    | 2     | Querruder   | ja      | +75% / -75%
    | 3     | Höhenruder  | nein    | -75% / +75%
    | 4     | Seitenruder | ja      | +75% / -75%     


## Empfänger-Akku-Spannung Warnung einstellen ##

Damit man rechtzeitig mitbekommt, wann der Akku des Umsetzer-Moduls zur Neige geht, sollte man einen Alarm am Sende oder Empfänger einstellen.
