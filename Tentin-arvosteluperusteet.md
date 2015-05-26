# Tehtävä 1
* Vaatimusmäärittelyssä kartoitetaan ja dokumentoidaan asiakkaan tarpeita. Määrittelyssä selvitetään toiminnallisia vaatimuksia eli miten ohjelman tulisi toimia. Vaatimusmäärittelyssä ollaan kiinnostuttu myös toimintaympäristön asettamista rajoitteista: toteutusympäristö, suorituskykyvaatimukset, luotettavuusvaatimukset, käytettävyys. Vaatimusmäärittelyssä ei vielä puututa siihen miten järjestelmä tulisi toteuttaa.
* Vaatimusanalyysi ja määrittely, suunnittelu, toteutus, testaus ja ylläpito ovat ohjelmistokehityksen vaiheet. Vesiputousmalli on ohjelmistotuotanto menetelmä, jossa ohjelmistokehityksen eri vaiheet suoritetaan yksi kerrallaan. Vesiputousmallissa ei oteta huomioon, että asiakkaan mieli muuttuu kesken projektin.
* Komposition symboli on ”musta salmiakkikuvio”, joka liitetään yhteyden siihen päähän, johon osat sisältyvät. Kompositiota käytetään kun seuraavat ehdot toteutuvat: Osat ovat olemassaoloriippuvaisia kokonaisuudesta (Auton tuhoutuessa renkaat tuhoutuvat) Osa voi kuulua vaan yhteen kompositioon (Rengasta ei voi siirtää toiseen autoon) Osa on koko elinaikansa kytketty samaan kompositioon. Koska Rengas­olio voi liittyä nyt vain yhteen Auto­olioon, ei salmiakin puoleiseen päähän tarvita osallistumisrajoitetta koska se on joka tapauksessa 1.
* Single Responsability­periaate tarkoittaa karkeasti ottaen että metodilla, oliolla, pakkauksella tai komponentilla tulee olla vain yksi vastuu. Oliosuunnittelussa tehtävät tulee jakaa olioiden välillä niin, ettei yksikään olio tee useampaa asiaa. Tämä tekee koodista selkeämpää ja ylläpidettävämpää.
* TDD:ssä ohjelmoija (eikä siis erillinen testaaja) kirjoittaa testikoodin.Testit laaditaan ennen koodattavan luokan toteutusta, yleensä jo ennen lopullista suunnittelua. Sovelluskoodi kirjoitetaan täyttämään testien asettamat vaatimukset – Testit määrittelevät miten ohjelmoitavan luokan tulisi toimia. Testaus ohjaa kehitystyötä eikä ole erillinen toteutuksen jälkeinen laadunvarmistusvaihe. Oikeastaan TDD ei ole testausmenetelmä vaan ohjelmiston kehitysmenetelmä, joka tuottaa sivutuotteenaan automaattisesti ajettavat testit. (1) tehdään yksi testitapaus – testitapaus testaa ainoastaan yhden ”pienen” asian (2) Tehdään koodi joka läpäisee testitapauksen (3) refaktoroidaan koodia, eli parannellaan koodin laatua ja struktuuria – Testit varmistavat koko ajan ettei mitään mene rikki. Kun koodin rakenne on kunnossa, palataan vaiheeseen (1). Automaattinen testaus ja TDD ovat usein osana ketterää ohjelmistokehitystä. Mahdollistaa turvallisen refaktoroinnin.

## Pisteytys
### TDD:​
­    * 0.25 p jos ilmaistaan, että testit tehdään kerralla ensin ja koodi sitten. TDD:n sykli ei tule ilmi vastauksesta.

### Single responsibility- ­periaate
­    * 0.25 p jos single responsibility­periaatteen mainitaan koskevan vain joko luokkia tai metodeita, eikä yleisesti esim olioita tai komponentteja.

### Vesiputousmalli
* 0.25 p jos joku ohtu:n 5 vaiheesta unohtuu
* 0.5 p jos ohjelmistotuotannon vaiheiden peräkkäisyys ei tule ilmi ­0.5 p jos vaiheista ei kerrota mitään.

### Vaatimusmäärittely
­* 0.25 p ei mainita vaatimusten dokumentointia tai käyttötapausten/user storyjen keräämistä tai tuoda muuten ilmi vaatimusten kirjaamista
­* 0.25 p jos sekoitetaan teknisen tason suunnitteluun
­* 0.25 p ei mainita asiakasta tai käyttäjää vaatimusten lähteenä

### Refaktorointi
­* 0.25 p jos uusien toiminnallisuuksien lisääminen mielletään osaksi refaktorointia.

### Kompositio
­* 0.25 p jos ilmaistaan kompositiossa olevan osan “koostuvan” toisista osista. Tällöin sekoitetaan koosteeseen.
* ­0.25 jos komposition “ikuinen” luonne(tuhoutuvat ja syntyvät yhdessä) ei tule ilmi. ­0.25 p jos asia on selitetty sekavasti ja luonnollisen kielen kielioppia laiminlyöden

# Tehtävä 2
## a-kohta:
* Jos ennätyslistan toteutus puuttui -0.5 pistettä
* Jos kytkentärajoitteet puuttuivat -0.5 pistettä
* Epämääräisyys -0.5 pistettä

## b-kohta:
* Jos Haarauman ja Putken yhteys PutkistonOsiin puuttui -0.5 pistettä
* Jos sekvenssikaaviossa ei näkynyt teeMittaus-metodikutsuja - 0.25
* Jos metodikutsusta seuraavat toiset kutsut jäivät merkkaamatta -1 piste
* Jos lisätessä oliota parametrina kutsuttiin lisättävän olion metodia -0.5
* Yleinen epämääräisyys -0.5 pistettä

# Tehtävä 3
## a-kohta
* Käyttäjät löydetty +1p
* Oikeaoppinen kaavio +1p
* Mielekkäitä käyttötapauksia +1p
* Yhdistetty oikeisiin käyttäjäiin +1p

## b-kohta 
* Esiehto, nimi, kulku, käyttäjä riittävät täysiin pisteisiin. Jälkiehto plussaa
* Epämääräinen tai summittainen käyttötapauksen kulku -0.25 pistettä

## c-kohta
* Ei mahdollisuutta useammalle roolille per käyttäjä -1p
* Ei kovin näppärä ratkaisu useammalle roolille per käyttäjä -0.5p
* Ei kytkentärajoitteita -1p
* Sekoitettu käyttötapausten toiminnallisuutta luokkakaavioon (esim. lista opinnäytteistä tai kaikki käyttäjät luokkina) -0.5 pistettä
* Ei eroteltu tutkintoa ja opinnäytettä -0.5 pistettä
* Kanditutkintoon voi liittyä esim tohtorinväitöskirja opinnäytteenä -0.25 p