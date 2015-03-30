## Paperilla palautettavat tehtävät

[Mallivastaukset](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli3.pdf)

Tästä eteenpäin luokkakaavioista saa piirtää niin yksinkertaistettuja versioita kuin kehtaa. Metodit ja oliomuuttujat kannattaa merkata vain jos niitä haluaa erikseen korostaa.

Sekvenssikaavioissa kannattaa muistaa katsoa tarkasti mitä metodikutsusta seuraa. Jos kutsutun metodin sisällä on lisää metodikutsuja, yhdestä nuolesta voi seurata vaikka kuinka monta lisää.

### Sekvenssikaavioiden kutsujen suunta
Kun laitehallintoon lisätään lukijoita ja lataajia, viiva menee pääohjelmasta laitehallintoon (ei pääohjelmasta lukijaan, eikä lukijasta laitehallintoon, eikä laitehallinnosta lukijaan). Vaikka lukija on se joka lisätään, laitehallinnon lisaaLukija- metodia kutsutaan. Lukija kulkee vain metodikutsun parametrina eli esim:
```
lisaaLukija(ratikka6)
-------------------->
```
Tästä kutsusta ei myöskään seuraa mitään viivaa lukijalaitteeseen. Lukijalaite lisätään laitehallintoon, mutta laite itse ei siitä tiedä yhtään mitään.

Kun ostetaan matkakortti, ensin kutsutaan Kioskin ostaMatkakortti-metodia, jonka seurauksena new-kutsu lähtee Kioskista ja artonKortti on olemassa vain siitä hetkestä eteenpäin.

### Musta salmiakki eli luomisriippuvuus. 
Monopolitehtävässä ruutu on selvästi osa pelilautaa ja ruuduissa ei ole mitään järkeä ilman sitä. Sama tehtävässä 2 kurssin ja kurssitoteutuksen kohdalla. Kurssitoteutusta ei voi olla olemassa ilman kurssia ja harjoitusryhmää ilman kurssitoteutusta.

Monopolitehtävässä pelaajat eivät ole luomisriippuvaisia monopolipelistä. Pelaajia voi olla olemassa monopolipelin ulkopuolella ja pelaajat jatkavat elämäänsä iloisesti pelin loppumisen jälkeen. Noppia voi myös olla olemassa ilman Monopolipeliä.

Tässä kohtaa tulee hieman vääntöä siitä mallinnetaanko luokkakaavioilla oikeaa maailmaa vai ohjelman sisäistä toteutusta. Määrittelyvaiheessa ehdottomasti saa tulkita asiat oikean maailman kannalta (esimerkiksi sama tavara ei voi olla kymmenessä matkalaukussa). Myöhemmin määrittelyvaiheen luokkakaavioissa voi jäädä pohtimaan oliotten tilaa ohjelman kannalta.

Luomisriippuvuudesta ehkä tärkein pointti on tämä: Mustan salmiakin väärinkäyttäminen on iso virhe, sen pois jättäminen ei. Eli jos et ole täysin varma onko tilanne luomisriippuvuus, merkitse se nuolella tai normaalilla yhteydellä.

## Sähköpostilla/kyselytunneilla tehtävät tehtävät

[Mallivastaus](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/biershop-luokka.pdf)

Tehtävään on monia erilaisia toimivia ratkaisuja ja jos oma ratkaisu ei aivan malliratkaisulta näytä, se ei tarkoita että se olisi väärin. Tässä muutama huomio oleellisimmista asioista tehtävässä:

Ehkä tärkeimpänä asiana tehtävässä on Ostos-luokan keksiminen. Eli luokan johon liittyy Tuote ja määrä. Ostoksia voidaan laittaa Ostoskoriin sen sijasta että laitetaan suoraan Tuotteita. Ilman sitä on vaikea toteuttaa usean saman tuotteen ostaminen (Tuotteilla jouduttaisiin lisäämään samoja olioita monta kertaa ja ainoa keino selvittää kuinka monta kutakin tuotetta on olisi laskea ne käymällä läpi koko lista). Ostos on myös hyvä esimerkki niin sanotusta "rivien välissä" olevasta luokasta. Se ei ole suoraan asiakkaan kuvauksessa, mutta se on hyvinkin tärkeä osa ohjelman toimintaa. Hyvään suunnitteluun liittyy tällaisten luokkien löytäminen, mutta se vaatii paljon harjoittelua ja/tai ryhmätyötä.

Toinen näppärä apuluokka on Ostotapahtuma, johon tallennetaan asiakas ja hänen tekemänsä ostokset. Näitä oliota voi tallentaa järjestelmään ostohistoriaksi.

Ulkoisten järjestelmien merkkaamiseen on kaksi eri tapaa. Jos esimerkiksi Luottokunta tarjoaa sopivan rajapinnan, jota voimme suoraan käyttää ohjelmasta, merkataan katkoviivanuoli järjestelmästä Luottokuntaan. Eli maksujen yhteydessä otetaan yhteys Luottokuntaa, lähetetään tiedot Luottokunnalle ja sitten suljetaan yhteys. Jos rajapinta ei ole aivan niin näppärä, voimme tehdä omaan ohjelmaamme Luottokunta tai MaksunKasittelijä-luokan, joka tavallaan tulkkaa ohjelmamme pyynnöt Luottokunnan rajapinnalle. Tällöin tähän omassa järjestelmässämme olevaan MaksunKasittelija-luokkaan olisi normaali pysyvä yhteys.

Tietokannat ja käyttöliittymä eivät näy määrittelyvaiheen luokkakaaviossa ollenkaan. Määrittelyvaiheessa mietitään vain oliot, jotka tallentavat tietoa ja toteuttavat perustoiminnallisuuksia. Käyttäjien näkymät ja tietokannan taulut mietitään myöhemmin ja tällä kurssilla niihin ei keskitytä.