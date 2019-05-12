Welcome to the henhouse-door-opener wiki!

# Provozní režimy

## Manuální režim

Vyřazení detekce světla. Manuální otevírání a zavírání dveří pomocí tlačítek nebo přepínačů....

## Automatický režim

Je použit světelný senzor. Po aktivaci automatického režimu se spustí autokalibrace dveří. Po úspěšné autokalibraci dveří se dveře dají do polohy odpovídající stavu světelného senzoru.

### Autokalibrace dveří

V případě, že je manipulováno s dveřmi a šňůrou je nutné provést rekalibraci dveří.

Postup rekalibrace:
1. Doba běhu motorku se nastaví na 30s (z důvodu opětovného navinutí šňurky) - option 
1. Dveře vyjedou na dorazy nahoru
1. Dveře sjedou na dorazy dolů
1. Dveře se dostanou do polohy definované světelným senzorem

# Detekce stavů senzorů

## Detekce dne

Vstup:
* Fotorezistor 
* Běžné spuštění - Pokud je po dobu 300 sekund intenzita dopadajícího světla **vyšší** než XYZ.
* První spuštění (po kalibraci) - Pokud je po dobu 10 sekund intenzita dopadajícího světla **vyšší** než XYZ.

Výstup:
* true/false

## Detekce noci

Vstup:
* Fotorezistor 
* Běžné spuštění - Pokud je po dobu 300 sekund intenzita dopadajícího světla **nižší** než XYZ.
* První spuštění (po kalibraci) - Pokud je po dobu 10 sekund intenzita dopadajícího světla **nižší** než XYZ.

Výstup:
* true/false

## Detekce zavřené dveře

Vstup:
* DOJEZD1: **log 0**
* DOJEZD2: **log 0**

Výstup:
* true/false

h4. Detekce otevřené dveře

Vstup:
* DOJEZD1: **log 1** 
* DOJEZD2: **log 1**

Výstup:
* true/false

# Ovládání dveří (motoru)

## Dveře DOLU

Podmínka zastavení:
* Rozepnutí spínače *DOJEZD1* - **log. 0**
* Rozepnutí spínače *DOJEZD2* - **log. 0**
* Pokud je motor v chodu více jak **30 s** nebo na definovanou jinou dobu (ochrana před aktivní slepici)
* V režimu "MANUAL" zmáčknutí tlačítka **NAHORU**

## Dveře NAHORU

Podmínka zastavení :
* Sepnutí spínače *DOJEZD2* - **log. 1**
* Sepnutí spínače *DOJEZD1* - **log. 1**
* Pokud je motor v chodu více jak **30 s** nebo na definovanou jinou dobu
* V režimu "MANUAL" zmáčknutí tlačítka **DOLU**

# Seznam součástek a komponent

* 1 x https://arduino-shop.cz/arduino/1164-arduino-nano-v30-atmega328-16m-5v-ch340g-zakladni-deska.html
* 2 x https://arduino-shop.cz/arduino-vystupni-periferie/834-arduino-rele-2-kanaly-1500636006.html
* 6 x odpor 10k (5%)
* 1 x fotoodpor
* 2 x tlačítko (NAHORU, DOLU)
* 1 x přepínač (AUTO/MAN)
* 1 x LED
* 1 x odpor 470 (5%)  

* 1 x solární panel 10W
* 1 x regulátor nabíjení https://www.conrad.cz/solarni-regulator-nabijeni-ivt-12-v-4-a.k113344
* 1 x baterie 12V/10Ah
* 1 x https://www.gme.cz/elektricky-motorek-s-prevodovkou-gm25-370chv-286-r

# Blokové schéma navrženého systému

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/kurnik_schema.jpg" width="80%">
<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/kurnik_mcu_vyvody.jpg" width="80%">

# Ukázka fyzického provedení

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/Arduino%20-%20control%20unit.jpeg" width="80%">

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/Control%20box%20-%20inside.jpeg" width="80%">

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/Winch%20-%20detail.jpeg" width="80%">

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/Control%20box%20-%20outside.jpeg" width="80%">

<img src="https://github.com/zokl/henhouse-door-opener/blob/master/Documentation/Control%20box%20with%20door%20-%20outside.jpeg" width="80%">


# Užitečné odkazy

* Arduino a fotorezistor: http://arduinonavody.cz/arduino-s-fotorezistorem-svetelny-senzor/
* Arduino a ovladani motoru relatky: https://forum.arduino.cc/index.php?topic=79431.0