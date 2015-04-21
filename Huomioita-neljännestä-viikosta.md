## Paperilla palautettavat tehtävät

[Mallivastaukset](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli4.pdf)

### Huomioita palautuksisista
* Mikään luokka ei voi olla luomisriippuvainen kahdesta tai useammasta luokasta.
* Polku ei myöskään ole luomisriippuvainen kylistä. Polku jatkaa olemistaan vaikka lohikäärme kävisi polttamassa kylän maan tasalle.
* ArrayListiin lisääminen ei tarvitse näkyä sekvenssikaaviossa millään lailla. Ja erityisesti lisättävät asiat eivät koskaan ole aktiivisia osia lisäämisessä. Eli lisättävistä asioista ei koskaan lähde nuolta mihinkään, eikä niihin vedetä nuolta.
    * Jos lisäämisen seurauksena tarkistetaan esimerkiksi tavaran paino, sitä varten piirretään nuoli, mutta se ei enää liity lisäämiseen. 
* Oliokaaviossa oliot voivat tosiaan jäädä "orvoksi" eli niihin ei mene yhtään viivaa.
* Sekvenssikaavioviivoja ei saa oikoa:
```
getPisteet()
---------->
   45
< - - - - -
```

Ei ole lyhennettävissä muotoon:
```
getPisteet()
<----------
```
* Joukkue-Henkilo-Pelaaja- tehtävässä rajapintojen käyttö on äärimmäisen tärkeää. Jos se toteutetaan normaaleilla yhteyksillä, niin että Pelaajan, Joukkueen ja Henkilöiden välillä on viivat, täytyy jokaiseen Pelaajaan kuulua sekä Joukkue, että Henkilö. Tällöin yksittäinen pelaaja olisi Joukkue. 

## Sähköpostilla/kyselytunneilla tehtävät tehtävät

[Mallivastaus](https://github.com/HY-TKTL/otm2015k/wiki/Viikon-4-paikanp%C3%A4%C3%A4ll%C3%A4-teht%C3%A4vien-teht%C3%A4vien-mallivastaus)

Mutaatiotestaus ja rivikattavuustestaus ovat erittäin näppärä keino selvittää mitä asioita omasta koodista voisi vielä testata. Hyvien testien keksiminen on vaikeaa ja nämä molemmat työkalut helpottavat sitä kummasti.

Pittiin ja Coberturaan törmätään seuraavan kerran Ohjelmoinnin Harjoitustyö- kurssilla, jossa ne saa käyttöön omassa koodissa.