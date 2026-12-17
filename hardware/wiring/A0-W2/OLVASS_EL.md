# A0-W2 – előzetes, olvasható huzalozási terv

Nem elektromosan validált autós szerelési terv. A W1 netlista alapján, minden rajzon azonos elrendezéssel. A rajzi ellenőrzés a vezetékek végpontjaira és geometriai helyességére vonatkozik, nem elektromos ERC-re.

- U2: 30 külső láb (2×15), a gyakori 30-pin ESP32 fejlesztőpanel kiosztása; ellenőrizendő a tényleges szitázás. L/R sorszámok a két tüskesor pozíciói, nem az ESP32 chip lábszámai.
- U5: DIP14; U6: SO14; U7: SO8. Az U6 két extra adapterfurata AD8/AD9 jelölésű; a tényleges adapter kiosztását és szélességét kimérni, nem feltételezni. U7 az E-L9637D adatlap szerinti. Q2/Q3 fizikai E/B/C sorrendje a szállított tok adatlapjától függ.
- U1 négy kábelvége a próbanyákra kerül; a tényleges CR-4030S-05 padköz 17,4×14 mm, nem a próbanyák rasztere. U3 és D6 szintén kábelvégek/adapterpozíciók; D6 SOT23-hoz nincs rendelt kifejtő. U4 hatpines fejléc a gyakori GY-PCM5102 változat alapján (VIN/GND/LCK/DIN/BCK/SCK); TRS tip=L, ring=R, sleeve=GND. Ha vannak további gyári opciós/test padok, azokat a kézhez kapott modulról dokumentálni kell. Az audio csatlakozási pontok a kábel végpontjai, nem új csatlakozók.
- D6 opcionális átkötéseit közvetlenül CAN-H/L kábelvégekre helyeztük át, azonos neten; nem függnek R20/R21 szerelésétől.
- C9, D4, D5, D6, R20, R21 DNP. A CAN BAT referencia 10 nF C14 és opcionális K-Line 510 Ω R23 nem volt megrendelve; nincsenek beültetve. A CAN BAT szűrése és a diagnosztikai busz felhúzása továbbra is nyitott.
- CAN_TX_A/B és K_TX_A/B különálló, nyitott tesztpadok. Járműoldali kábelek leválasztva; csak áramkorlátozott asztali tápon, szakaszos teszt. A CDC bemeneti osztó csak igazolt 5 V push-pull jelhez. A TVS/fuse kombináció nem igazolt load-dump védelem. A táp és föld csillagpontja, vezetékek fizikai nyomvonala, zaj és áramterhelhetőség véglegesítendő.
- A rajzokon a színek funkciócsoportokat, nem egyedi neteket jelölnek. A fehér megszakítások keresztezést jelölnek. A CSV-ben egy sor egy szigetelt átkötés. A forrasztási oldal a geometria pontos tükörképe, a feliratok olvashatóak.

Források: Hestore 10047987, 10043341, 10037586, 10045889; NXP TJA1055 adatlap 4. oldal, AH0801 4.1; ST L9637 Rev 8 3–6. oldal; UMW PESD2CAN adatlap 2. oldal; TI SN74AHCT125.
