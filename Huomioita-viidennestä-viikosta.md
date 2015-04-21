## Paperilla palautettavat tehtävät

[Mallivastaukset 1-6](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli5.pdf)
[Mallivastaus tehtävä 7](Viikon-5-kotitehtävän-7-mallivastaus)

### Perintä ja rajapinnat

Ensimmäisessä tehtävässä tärkeintä on se, että Liikkuva on rajapinta, jonka eläimet ja laumat toteuttavat ja laumaan kuuluu eläimiä jäseninä. Näin voidaan toteuttaa helposti liikkuva lauma, jossa lauman liikkuessa kaikki siihen liittyvät eläimet liikkuvat myös.

Ensimmäisen tehtävän Eliö on myös erinomainen esimerkki abstraktista luokasta. Erilaisilla eliöillä on yhteisiä ominaisuuksia, jotka voidaan niputtaa yhden luokan alle, mutta ei olisi mitään järkeä luoda geneeristä Eliö-oliota, jolla on vain nämä yhteiset ominaisuudet.

Perinnästä ja rajapinnoista erittäin tärkeä pointti: Javassa (ja siten myös tämän kurssin kaavioissa) ei ole mahdollista periä useampaa luokkaa. Tämä johtuu muun muassa siitä että jos kaksi luokka ovat toteuttaneet vaikka saman liiku()-metodin eri tavoilla, ei voida mitenkään määrittää millainen nämä kaksi luokkaa perivän luokan liiku-metodi on. Rajapinnat ovat vain sopimuksia toteuttaa tietyty metodit ja siten Javassa on mahdollista toteuttaa loputtoman monta rajapintaa. Varmistakaa siis ettei kaavioihin päädy kahta samasta luokasta lähtevää perintänuolta ja varmistakaa että piirrätte katkoviivan kun toteutetaan rajapintaa ja jatkuvan viivan ku peritään luokka.

### Sekvenssikaaviot

Sekvenssikaaviot ovat pääosin hyvin hallussa, mutta vielä muutamaa asiaa voisi parantaa. Varmistakaa, että kaavioista löytyy kaikki metodikutsuista seuraavat kutsut. Eli tarkistakaa metodien koodi tarkkaan ja katsokaa kutsutaanko siellä jonkin ohjelman olion metodeja. Mistä tahansa nuolesta voi seurata monta lisää. Jokaista metodikutsua varten pitäisi olla yksi nuoli. Paitsi jos metodikutsut kohdistuvat johonkin Javan omiin olioihin, kuten esimerkiksi ArrayList:iin ja System.out:iin.

Arvojen asettamiskäskyt eivät ole metodikutsuja, joten ne eivät näy sekvenssikaavioissa ollenkaan. Eli esimerkiksi rivi:
``` java
this.navetta = navetta;
```
vain tapahtuu. Minkään olion mitään metodia ei kutsuta, siten siitä ei tule nuolta sekvenssikaavioon.


## Sähköpostilla/kyselytunneilla tehtävät tehtävät

[Mallivastaus](Viikon-5-paikanpäällä-tehtävien-tehtävien-mallivastaukset)  

Test Driven Development on hauska tapa tehdä ohjelmia, jonka sivuvaikutuksena testit ovat todella kattavat ja mikä tärkeintä, olemassa. Testausta on tympeää tehdä jälkeenpäin, eikä sitä jaksa yleensä tehdä kunnolla. TDD yrittää korjata nämä ongelmat. Se on vähän työlästä ja yksinkertaisimman mahdollisimman koodin tekeminen voi tuntua hölmöltä, mutta TDD:n avulla oppii hyviä koodausperiaatteita. TDD kannattaa pitää mielessä tulevaisuutta varten ja jos sopiva projekti sattuu eteen, niin tehdä se testit edellä.

Refaktorointi on hyvin vaikeaa työtä, mikä on kuitenkin välttämätöntä ohjelmointialalla. Valitettavasti maailmassa on valtavat määrät huonoa koodia, jonka parissa on pakko työskennellä. Paras ratkaisu kamalan koodin perinteiden jatkamisen sijasta on refaktoroida koodia paremmaksi aina kun huomaa koodin laadun rapistuvan. 

Olemassaolevan ja toimivan koodin refaktorointi on kuitenkin todella vaarallista ja usein lähes mahdotonta ilman testejä.