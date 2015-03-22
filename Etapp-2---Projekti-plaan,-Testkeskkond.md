## Test keskkond

Applikatsiooni loomiseks kasutame nodejs platvormi peal paiknevat express veebi raamistikku. Andmebaasi masina valik on postgresql ning sellega liidestub nodejs Sequelize.js teegi läbi, mis pakub kiireks arenduseks tarvis olevat Objekt-Relatsiooni kaardistust.

Testkeskkonnana kasutame heroku pilve applikatsiooni majutust.

Aadress: https://pacific-oasis-5068.herokuapp.com/

## Projekti Plaan
Alates teisest etapist on arvestatud iga etapi sisse 1 punkt CSS kehtivuse, 1 punkt HTML kehtivuse ja 1 punkt eraldatuse (kujundus, sisu, loogika) eest. 

**1. Etapp [Kokku: 2p]**
  * Vaadete põhilised prototüübid [1p]
  * Põhiline applikatsiooni struktuuri paikapanek ja repo seadistus [1p]
  * Projekti raamistiku valik

**2. Etapp [Kokku: 4p]**
  * Testkeskkonna ülespanek [1p]
  * Raamistikuga tutvumine
  * HTML/CSS [2p] 
  * Decoupling [1p] 

**3. Etapp [Kokku: 5.2p]**
  * Vaadete esmased layoutid puhtas html koodis 
  * Minimaalne vajalik css
  * Andmebaasi seadistus, esmased mudelid
    * Andmete salvestamine andmebaasi [1.2p]
  * Projektiplaan [<1p] 
  * HTML/CSS [2p] 
  * Decoupling [1p] 

**KOKKU: 11.2p**

**4. Etapp [Kokku: 15p]**
 * Andmete salvestamine andmebaasi [1p]
 * Andmebaasi andmete esitamine (sh. JOIN lause) [1p]
 * Agregeeritud andmete esitamine [1p]
 * Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (Soovitatud raamat: JavaScript: The Good Parts - võimalik laenutada ka kooli raamatukogust) [1p]
 * Andmete surumine (st. data push) [1p]
 * Autentimine (ID-kaart, facebook, Google Account, Live Id, OpenId, ...) [1p]
 * AJAX kasutamine [1p]
 * Võrguühenduseta kasutatav vähemalt osa funktsionaalsust [1p]
 * Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?) [1p]
 * AJAX viited (bookmarks) [1p]
 * Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)  [1p]
 * Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) [1p] 
 * HTML/CSS [2p]
 * Decoupling [1p] 

**KOKKU: 26.2p**

**5. etapp [Kokku: 12p]**
 * Veebilehitsejate tugi [2p]
 * Aknasuuruste tugi [2p]
 * Veebilehitseja edasi-tagasi nuppude tugi [2p]
 * POST, GET, PUT, HEAD jt. käskude korrektne kasutamine [1p]
 * URI-de korrektne kasutamine [1p]
 * Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita (käitumine võib erineda javascripti toe korral käitumisest) [1p]
 * HTML/CSS [2p]
 * Decoupling [1p]

**KOKKU: 38.2p**

**6. etapp [Kokku: 5p]**
 * AutomaatTestid [1p]
 * JõudlusTestid [1p]
 * HTML/CSS [2p]
 * Decoupling [1p] 

**KOKKU: 43.2p**

<-------------------------------------------------->

**5. Etapp [Eraldatus 1p] **
  * CSS'i põhjalikum rakendamine vaadetele (Harri, Kelian)
    * 2p Aknasuuruste tugi
    * 1p CSS Kehtivus
  * Andmebaasi mudelite viimistlemine (Meelik)
  * Vaadete loogika viimistlemine (andmete saatmine kliendi poolt serverisse)
    * 1p Andmebaasi andmete salvestus
    * 1p Autoriseerimine (Vaadete täielik/osaline salastamine autentimata kasutajatele)
    * 1p Andmete surumine
    * 1p AJAX Kasutamine
  * Automaatsete testide uurimine (Harri, Kelian, Meelik)
  * Staatiliste vaadete tegemine
    * 1p HTML kehtivus
  * HTML/CSS [2p] 
  * Decoupling [1p] 

**6. Etapp [Eraldatus 1p]**
  * Testide implementeerimine (Meelik - kas keegi veel oleneb kui hästi teooriast aru saate)
    * 1p Automaattestid
    * 1p Jõudlustestid
  * Vaate kontrollerite viimistlemine (Harri, Kelian)
  * Koodi puhastus (Meelik)
  * Päringute arvu ja mahu piiramine (Optimeerimine) [1p]

(35p?)