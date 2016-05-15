# Spannungsversorgung 

Die Spannungsversorgung für das Modul wird normalerweise mit einem Schalter ein- und ausgeschaltet. Dann muss man natürlich auch daran denken, es auszuschalten.

Wer vergesslich ist, kann sich ein Power Supply Modul besorgen und nach dem folgenden Schaltplan anschliessen.

Dann wird das Modul mit einem Taster ein- und ausgeschaltet.
Wenn dass Modul 15 Minuten keine Signale mehr vom Sender empfangen hat, dann schatet es sich selber ab.

[Pololu Pushbutton Power Switch](https://www.pololu.com/product/2808)   
[Bezugsquelle](http://www.exp-tech.de/mini-pushbutton-power-switch-with-reverse-voltage-protection-lv)

Hinweis:
Auch wer einen normalen Schalter verwendet, landet nach 15 Minuten Inaktivität im ShutDown-Mode. Die LED blinkt dann abwechslend rot-grün. Um das Modul weiter zu verwenden, muss man es aus- und wieder einschalten.


## Schaltplan


                  .-------------------.
                  |                   |
                  |                   |            M-Link RX
                  |                   |              .---.
     .------------| V_in        V_out |----------------o | VCC
     |            |                   |              |   |
    ---           |               GND |----------------o | GND
     -            |                   |              |   |
     |            |                   |              | o |
     '------------| GND               |              '---'
                  |                 A |---------.
                  |                   |         |
                  |                   |       | o
                  |                   |     |=|>
                  |                   |       | o
                  |                   |         |
                  |                 B |---------'
                  |                   |
                  |               OFF |----------<o ShutDown (from uC)
                  |                   |
                  '-------------------'
              Pololu Pushbutton Power Switch



## Pinbelegung des Pushbutton Power Switch Moduls

![](https://a.pololu-files.com/picture/0J6761.1200.jpg?a49cd139840f29608e58b4b0a77dd58f)
© Pololu Corporation
