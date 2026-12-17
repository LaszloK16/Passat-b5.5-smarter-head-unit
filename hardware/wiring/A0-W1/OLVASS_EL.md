# Passat 3BG – A0-W1 beültetés és átkötések

**Előzetes, nem validált elrendezési és huzalozási terv. Nem szabad az autóhoz csatlakoztatni a hardveres ellenőrzés előtt.**

A rajzok az A0 GitHub-netlista alapján készültek. 100 × 100 mm próbanyák, 2,54 mm raszter, 39 × 39 jelölt pozíció; a tényleges furatszámot és alkatrészméreteket érkezéskor ellenőrizni kell. Az ESP32 modul névleges mérete 53,5 × 28,8 mm, sorok távolsága 25,4 mm. A modul antennaoldala a panel szélén túlnyúlik; a közelében vezeték és fém ne legyen.

## Fájlok
- `beultetes`: alkatrészoldali pozíciók; szaggatott kontúr = DNP.
- `huzalozas`: az összes tervezett átkötés együtt.
- `forrasztasi_oldal`: ugyanaz bal-jobb irányban tükrözve. A feliratok olvashatóak, a koordináták az eredeti alkatrészoldalra utalnak.
- `power`, `gnd`, `cdc`, `can`, `kline`, `audio`: külön átkötési rétegek, azonos elrendezésben.
- `atkotesek.csv`: 144 tervezett összekötés, pontos alkatrész- és lábnévvel, előzetes furatkoordinátával. Egy sor egy szigetelt átkötővezeték. A sor/oszlop 1-től indul, felülről illetve balról, az alkatrészoldalon.

A vonalak keresztezése nem elektromos csomópont. A körök az alkatrészlábak, a négyzetek a kábelvégek/tesztpadok. Az átkötések javasolt végpontokat mutatnak, nem kész rézfólia-nyomvonalakat. A tápkábel és a földvezeték tényleges keresztmetszetét/vezetését az áram és zajmérés alapján kell véglegesíteni. Az audió GND és a táp GND fizikai vezetését a földhurok elkerülésére ellenőrizni kell. A rajzon szereplő vezeték-színek csak funkcionális jelölések.

## Megrendelt opcionális alkatrészek
- D4, D5 BAT85: CDC RX korlátozó diódák, DNP (visszatáplálás ellenőrzése előtt nem beültetendők).
- D6 PESD2CAN: tartalék hely és elvi kapcsolatok, DNP; a beérkezett SMD tokozást, lábkiosztást és a megfelelő rögzítést ellenőrizni kell. Külön SOT-23 adapter nincs a beszerzési listában.
- R20, R21 3,3 kΩ: a TJA1055 RTH és RTL ágai, DNP; a lezárási értéket a tényleges fault-tolerant CAN hálózathoz kell meghatározni.
- C9 100 µF: DAC tápági opcionális puffer, DNP; az LDO stabilitása és meglévő kondenzátorai alapján.

A tartalék darabok, a 2,7 kΩ fejlesztési készlet (lehetséges alternatív felhúzóérték), a kábel-leágaztatók, zsugorcsövek, rögzítők nem önálló áramköri pozíciók. A nem rendelt C14 (10 nF) és R23 (510 Ω/1 W) nincsenek beültetve és nem szerepelnek az átkötési listában; az A0 ezen pontjai felülvizsgálandók. Nem szerepel Arduino, MCP2515, vagy nem rendelt csatlakozó. A kábelvégekhez szabad forrszemeket jelölünk, nem új alkatrészt. Az IC adapterek a megfelelő IC-vel együtt vannak ábrázolva. A TJA1055 lábszámai az IC számai, nem a 16 lábú adapter furatszámai; az átvezetést folytonosságméréssel kell igazolni. Az E-L9637D az ST SO8 lábkiosztását követi.

## Nyitott kapcsolatok
A CAN_TX_A/B, K_TX_A/B padok egymástól leválasztottak; nem kell őket összekötni az első passzív vizsgálathoz. A jármű kábelvégei szintén leválasztva maradnak. A C16/C17, CDC, CAN, K-Line és analóg hang pontos járműoldali bekötése, tápellátási limitjei, buszterhelése, tranziensek és kikapcsolt állapot vizsgálata kötelező. Az ESP32 és DAC modullábak fizikai helyei, tranzisztorláb-sorrend és adapterfuratok csak előzetes jelölések; a név szerinti netlistát kell alapul venni, és minden tényleges furathelyet a beérkezett alkatrészhez kell igazítani. Az A0 TVS-es védelem nem igazolt load-dump megoldás. Ez nem KiCad ERC-vel ellenőrzött PCB-terv.

## Források
- https://github.com/LaszloK16/Passat-b5.5-smarter-head-unit/blob/main/hardware/schematics/rev-A0-netlist.csv
- https://www.nxp.com/docs/en/data-sheet/TJA1055.pdf
- https://www.nxp.com/docs/en/application-note/AH0801.pdf
- https://www.st.com/resource/en/datasheet/l9637.pdf
- https://www.hestore.hu/prod_10047987.html
- https://www.hestore.hu/prod_10043341.html
- https://www.hestore.hu/prod_10045889.html