## Tarkvaratehnika projekti analüüs - Vedaja 
Oleme valinud teostatavaks projektiks tarkvara, mis baseerub veebirakendusel ning lihtsustab veokorralduse haldamist ning pakub nn. logistiku teenust tühjade veoste täitmiseks või eraisikutele võimalikult kiire veoteenuse osutamiseks. Leiame meeskonnaga, et taoline teenus on Eestis veel korralikult välja arendamata ning usume, et seeläbi aitame nii ettevõtete kui eraisikute tasandil hoida kontrolli all maismaaveonduse ning logistikaga seotud kulutusi. 
Oleme välja arendamas platvormi, millel on lõpuks võimalik läbi kasutajaliidese registreeruda, luua uus kirje veo leidmiseks või olemasoleva veo paremaks sisustamiseks ning omavahel ühenduse võtmise võimalus, detailide täpsustamiseks. Kaalume ka kohese maksevõimaluse loomist Maksekeskuse pakutava teenuse näol, mis aitaks meie kasutajatel hoida kokku ka aja pealt ning tasuda teenuste eest koheselt. See aitab ka luua usaldust nii meile, kui annab ka kinnitust klientidele omavahel, et tegemist on legitiimse platvormiga. 

## Nõuded tarkvarale
### Funktsionaalsed nõuded
* Kasutaja registreerimine - kasutajal peab olema kolmanda iteratsiooni lõpuks võimalik end registreerida, nii et andmebaas ja teenus mäletaks kasutajat ka edaspidi ning looks seose kasutaja loodud kirjete ja teostatud tehingute vahel.
* Kasutaja salvestamine andmebaasi - registreeritud kasutaja salvestatakse andmebaasi ning luuakse nn kliendikonto, millele andmebaas omastab konkreetse kontoga siduva ID.
* Rollivaliku tegemine - nii registreerunud kasutajal, kui ka kasutajal, kes kasutab teenust ilma registreerimata (ka I iteratsioonis) on võimalik valida vastav roll, mis näitab Talle relevantseid kirjeid ja laseb vastava infovoo alla lisada oma kirje.
* Andmebaasist info kuvamine - andmebaas kuvab juba lisatud kirjeid ning aitab orienteeruda läbi filtrite. Luuakse otsinguvõimalus, mis kasutab ja filtreerib kirjeid andmebaasist.

### Mittefunktsionaalsed nõuded
 * Kasutajasõbralikkus - veebirakendust peab olema mugav kasutada ning kõik kirjed peavad olema võimalikult lihtsa ülesehitusega suurendades seeläbi kasutaja arusaama teenuse toimimisest.
 * Disain - veebirakenduse ülesehitus peab olema maitsekas ning toetama veebirakenduses orienteerumist. Disaini eesmärk on ka jääda kasutajale meelde, et kutsuda läbi hea disaini ning parima kasutajasõbralikkuse kliente tagasi meie teenust kasutama. 
 * Turvalisus - süsteem peab töötama turvaliselt, olema sõltumatu välistest teguritest ning käitlema kasutajate personaalseid andmeid vastavalt Isikuandmete kaitse seadusele. 
 * Hallatatavus/Hooldatavus - süsteemi haldamine/hooldamine peab olema süsteemiadministraatorile võimalikult mugav ning lihtne. 
 * Stabiilsus - süsteem peab säilitama ka oma töö suuremahulise võrguliikluse korral. Samuti peab vastamine ning kirjete kuvamine jms toimuma võimalikult lühikese aja jooksul, mõistlikuks hindame ligikaudu 500ms jooksul reageerimisele. Taoline soovitav tulemus on saadud keskmisena kolme veebilehe - Google, TTÜ ning BDLogistika OÜ  reageerimisaegadest. 

## Koosolekute memod
### 13. veebruar
 * Projektiplaani koostamine/rollide jagamine
 * Tehnoloogia ning lahenduse väljatöötamine
 * Visiooni loomine kursuse lõpuks

### 20. veebruar
 * Vahekokkuvõte
 * Tekkinud probleemide lahtimõtestamine ning lahenduse leidmine
 * Kasutavate tehnoloogiate selgitamine (Aurelia jms)
 * Valmisoleva testimine
 * Arengueesmärkide seadmine 
 * Kodutöö arutamine

### 8. veeburar
 * Töö ülevaatamine & testimine
 * I iteratsiooni kaitsmise arutamine
 * Projektiplaani muutused

## Hetkel valmisolevad asjad
 * Esialgne veebirakenduse demo HTML kujul
 * Andmebaas