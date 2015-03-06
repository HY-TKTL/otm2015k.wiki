Viimeviikon laskareissa laajensimme monopolin luokkakaavion. Esimerkkivastaus näytti seuraavalta:

![Kuva](http://www.cs.helsinki.fi/u/josalmi/otm2014/monopoli.png)

Tietokonemonopoli etenee siten, että ensin luodaan pelaaja-oliot sekä lähtöruutuun sijoitettavat pelinappulat jokaista peliin osallistuvaa henkilöä kohti. Tämän jälkeen alkaa varsinainen peli. Peli koostuu pelikierroksista. Yhden kierroksen aikana jokainen pelaaja heittää noppaa, etenee ja tekee kohderuudun edellyttävät ja mahdollistavat toimenpiteet.

Ota pohjaksi mallivastauksen luokkakaavio ja hahmotele oliosuunnittelu tilanteelle, jossa pelaaja heittää noppaa ja sitä seuraavat toimenpiteet (nappula siirtyy, suoritetaan kohderuudun toimenpiteet) suoritetaan.

Noudata viikon 5 luentokalvojen 35-52 tyyliä:
* Suunnittele toiminnallisuus sekvenssikaavioita käyttäen
    - Oliosuunnittelussahan oleellista miten oliot kutsuvat toistensa metodeja
* Oleta että ohjelmalla on ohjausolio (ks. viikon 5 kalvot) joka koordinoi yhden heittovuoron aikaisten tapahtumien suorittamista
    - Käyttöliittymä kommunikoi ohjausolion kanssa
* Mieti minkä olion vastuulle mikin heittovuoron läpiviemiseen liittyvä toiminto on mielekästä laittaa
    - Alä laita ohjausolioa tekemään kaikkiea
    - Kannattaa noudattaa ns. [tell, do not ask -periaatettaa](http://pragprog.com/articles/tell-dont-ask)  "That is, you should endeavor to tell objects what you want them to do; do not ask them questions about their state, make a decision, and then tell them what to do."
