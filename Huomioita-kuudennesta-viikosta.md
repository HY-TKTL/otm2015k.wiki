## Paperilla palautettavat tehtävät

[Mallivastaukset 1-6](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli6.pdf)

Tehtävät osattiin tällä viikolla niin hyvin että kommentit jäävät aika vähäisiksi. Mallivastauksista löytyy hyviä huomioita, alla muutamia muita.

### Sattumanvaraisia huomioita tehtävistä
* Käyttötapauskaavion kannattaa olla mahdollisimman yksinkertainen, lyhyet nimet ja selkeät yhteydet käyttäjiin. Tapausten väliset yhteydet voi pääosin jättää tarkempiin sanallisiin kuvauksiin.
* Luokkakaavioita kannattaa yksinkertaistaa mahdollisimman paljon. Ei tarvitse merkata metodeita tai oliomuuttujia.
    * Samaa ei kuitenkaan oikein voi tehdä sekvenssikaavioille. Niissä kaikki tieto on suunnilleen yhtä tärkeää. 

Koodihajuja kannattaa oppia bongaamaan ja välttämään. Omalta ja muitten kannalta on paljon mukavampaa kun koodia lukiessa ei tarvi jäädä pohtimaan mitä se tekee ja miten se voi edes toimia.

Koodin laatu kuitenkin kannattaa miettiä toteutettavan ohjelman mukaan. Jos koodaa esimerkiksi säteilyhoitorobottia pitää olla hyvin varma, että jokainen koodin osa olisi selkeä ja testata että kaikki toimii täsmälleen niinkuin pitääkin. Jos taas tekee omaksi iloksi pientä ohjelmaa, ei ole ehkä mielekästä noudattaa kaikkia ohjelmistokehityksen periaatteita. Toisaalta on aina riski, että omasta hupiohjelmasta kasvaa jotain isompaa ja sen jälkeen alun haiseva koodi muodostuu isoksi ongelmaksi myöhemmin. Kannattaa siis kirjoittaa ainakin sellaista koodia, jota kehtaa näyttää jollekin muulle ohjelmoijalle.

Palautuksissa oli löydetty erittäin hyvin suunnitteluperiaatteita rikkovia tehtäviä ja ohjelmia ja pohdittu fiksusti miksi ne ovat tärkeitä. Syvällisempi ymmärrys suunnitteluperiaatteista ei vielä edes kuulu tälle kurssille, niin oli hienoa nähdä miten hyvin sitä jo hallitaan. Suunnitteluperiaatteista ja hyvästä ohjelmointyylistä tulee paljon lisää kurssilla "Ohjelmistotuotanto".

Esimerkkejä ~~kamalasta~~ parannuskelpoisesta koodista:
* http://www.helsinki.fi/~jetsu/tila/Oharjoitus19.m 
* https://github.com/devlab-oy/pupesoft/blob/master/datan_massalisays.php

## Sähköpostilla/kyselytunneilla tehtävät tehtävät

[Mallivastaus](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/monopoli-sekvenssi.png)  

Monopolitehtävässä tärkeimpänä juttuna on huomata, miten olioden täytyy tuntea toisensa, jotta ohjelma saadaan toimimaan. Tehtävä on hyvin vaikea ellei mahdoton toteuttaa ilman että olioita lähetetään parametreina metodikutsujen yhteydessä. Esimerkiksi mallivastauksessa pelaaja kulkee toimintaa suorittaessa kutsujen mukana nimellä 'p'. Näin saa tehdä vaikka luokkakaaviossa yhteyttä luokkien välillä ei olisi. Parametrinä kulkevan olion käytöstä seuraa vain hetkellinen käyttöyhteys, ei pysyvää yhteyttä. (Esimerkkinä tästä matkakortti ja lukijalaite, lukijalaitteelle annetaan matkakortti-olio, jotta se voi vähentää siltä rahaa. Kumpikaan ei tiedä toisistaan mitään enää operaation jälkeen) Toisin sanoen yhteytenä on katkoviiva tai <<use>>-yhteys ja ne jätetään usein merkitsemättä luokkakaavioihin, ellei erityisesti haluta korostaa niiden olemassaoloa. 