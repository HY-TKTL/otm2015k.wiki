#Tehtävät 1 ja 2
## Käyttäjät

* Asiakas
* Vastuuhenkilö
* Ohjaaja
* Opiskelija
* Opiskelijarekisteri

Näistä viimeinen siis ei ole "ihmiskäyttäjä" vaan ulkoinen järjestelmä jonka kanssa tarkasteltava järjestelmä on interaktiossa.

## Käyttötapauskaavio

![kuva](http://yuml.me/36f1bb4c)

Tekstuaalisen kuvauksen ulkopuolelle on jäänyt paljon detaljeja, esim. on todennäköistä että järjestelmälle tarvittaisiin ainakin seuraavat käyttötapaukset:
* ilmoittautumisen sulkeminen
* ryhmien perustaminen
* vertaispalautteen käynnistäminen
* vertaispalautteen sulkeminen
* järjetelmään kirjautuminen 

Käyttötapausmalli tarkentuukin tyypillisesti matkan varrella kun ymmärrys määrittelyn alla olevasta sovelluksesta kasvaa.

## Käyttötapaus ilmoittautuminen

__Käyttäjät:__ Opiskelija, Opiskelijarekisteri

__Esiehto:__ Ilmoittautuminen on alkanut, opiskelija on kirjoitta menossa olevalla lukukaudella

__Jälkiehto:__ Opiskelija on ilmoittautunut valitsemaansa ryhmään

__Käyttötapauksen kulku:__

1. käyttäjä valitsee ilmottautumistoiminnon
2. järjestelmä näyttää listan ryhmien tehtäväkuvauksista
3. opiskelija täyttää tietonsa (opiskelijanumero) ja valitsee haluamansa ryhmän
4. järjestelmä hakee opiskelijan tiedot (email-osoite, suoritusote, osoite, puhelinnumero...) opiskelijarekisteristä
5. järjestelmä ilmoittaa opiskelijalle ilmoittautumisen onnistumisesta

__Poikkeukselinen toiminta:__

&nbsp;&nbsp;3a. opiskelija valitsee ryhmän joka on jo täysi <br>
&nbsp;&nbsp;&nbsp;1. järjestelmä ilmoittaa valitun ryhmän olevan täysi

&nbsp;&nbsp;3b. opiskelija syöttää virheellisen opiskelijanumeron <br>
&nbsp;&nbsp;&nbsp;1. järjestelmä opiskelijan syöttäneen virheellisen opiskelijanumeron


Tavoite ja laukaisija jätetty itsestäänselvyyksinä pois.

#Loput tehtävät
[Linkki (pdf)](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli2.pdf)