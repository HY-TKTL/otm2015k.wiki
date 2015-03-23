## Paperilla palautettavat tehtävät

[Mallivastaukset](Viikon 2 mallit)

Käyttötapauksia ei voi liittää suoraan toisiinsa, paitsi includella ja perinnällä, mutta niitäkään ei kannata liikakäyttää, sillä kaavioista tulee helposti epäselvä. Käyttötapauksen kulussa voi myös mainita jos jokin käyttötapaus täytyy suorittaa esiehtona tai osana käyttötapausta.

Käyttötapaukset ovat asioita jotka tapahtuvat itse tekemässämme järjestelmässä ja jossa joku tekee jotain. Ulkoisten järjestelmien sisäinen toiminta tai passiivinen päivitys omassa järjestelmässäsämme eivät ole kovin hyviä käyttötapauksia.

Kaavioitten selkeys on tärkeintä. Se saavutetaan usein yksinkertaisilla kaavioilla, jossa on n. 10 asiaa näkyvissä. Hyvin usein, etenkin käyttötapauskaavioissa, normaalit viivat riittävät.

Lastiruuma + Matkalaukku-tehtävässä on jännä ero oikean maailman ja koodimaailman välillä. Loogista olisi että laukut ja tavarat voisivat olla vain yhdessä isomman tason säiliössä, mutta koodin kannalta ne voivat olla ihan niin monessa kuin mahdollista. Eli sama kirja voi olla yhtä aikaa vaikka kymmenessä matkalaukussa. Tässä kohtaa voi miettiä kumpi on omasta mielestään parempi merkintä. Oikean maailman kannalta paikkansa pitävä tilanne, jossa yksi tavara voi olla enintään yhdessä laukussa, vai koodin kertoma tilanne jossa matkalaukussa voi olla vaikka sama tavara kymmenen kertaa. Mallivastauksessa on päädytty rajaamaan tilanne niin että Tavara voi olla enintään yhdessä laukussa, sillä jos tarkoituksena on mallintaa oikean maailman toimintaa, vastaava rajoitus on myös oikeassa maailmassa.

Luokkakaavioissa tärkeintä on luokkien väliset yhteydet. Muuttujat ja metodit merkataan jos niitä halutaan korostaa. Monella on jäänyt nimenomaan yhteysviivat merkkaamatta. Ei kuitenkaan hätää, luokkakaavioita päästään vielä piirtämään hyvät määrät.

Laitehallinnossa ei ole luomisriippuvuutta (mustaa salmiakkia) Lukijoihin ja Lataajiin. Lukijoita ja lataajia voi lisäillä ja poistaa vapaasti laitehallinnosta. Niitä kaikkia ei luoda laitehallinnon yhteydessä, eivätkä ne kaikki tuhoudu kun laitehallinto tuhotaan. Esimerkkinä tapauksesta jossa on musta salmiakki eli luomisriippuvuus on Kello/YlhäältäRajoitettuLaskuri- tehtävä. Laskurit luodaan kun kello luodaan, ne ovat aina yhteydessä kelloon, ja kellon tuhoutuessa nekin tuhotaan. Laskureita ei ole järkevää siirtää toiseen kelloon, eivätkä ne yksinään ole kovin hyödyllisiä.

Mustasta salmiakista tulee lisää esimerkkejä kurssin aikana, mutta se on aika kinkkinen ja hyvö nyrkkisääntö on jättää se pois jos ei ole täysin varma. 

Oliokaavioihin merkataan vain pysyvät yhteydet. Ei katkoviivoja <<create>>:lle tai <<use>>:lle. Jos johonkin olioon ei mene pysyviä viivoja, se jää "orvoksi".

P.S. Sydänklipsi palautetussa tehtäväpinkassa <3

## Sähköpostilla/kyselytunneilla tehtävät tehtävät

[Mallivastaus](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/biershop.pdf)

Ratebeer.com on hieman erikoinen käyttäjä tehtävässä, sillä se ei oikein aktiivisesti tee mitään. Jos järjestelmä oikeasti vain laittaa linkin ratebeer.com:iin, ei sitä tarvitse merkata käyttäjäksi. Mutta jos ratebeer.com tarjoaa palvelun, josta voi hakea esimerkiksi tiettyyn olueeseen liittyviä tietoja, se muuttuu aktiiviseksi osaksi järjestelmän toimintaa ja voidaan lisätä käyttäjäksi järjestelmään. Molemmat vastaukset ovat oikein omasta tulkinnasta riippuen.

Järjestelmä/Tietokanta/Nettisivu/Varasto eivät oikeastaan ole käyttäjiä järjestelmässä. Käyttötapauskaavio kuvaa kokonaisuudessaan järjestelmää ja kaikki passiiviset taustajärjestelmät tai käytännön toteutukset voi siinä jättää huomiotta. Käyttötapauskaavioissa tehdään vasta hyvin alustavaa kartoitusta järjestelmän toiminnasta. 

Ulkoisten järjestelmien sisäiseen toimintaan ei tarvitse ottaa kantaa. Esimerkiksi jos haluamme maksaa maksun, voimme vain kysyä Luottokunnalta meneekö maksu läpi, emme tarvitse "Käsittele maksu"-käyttötapausta luottokunnalle. Emme toteuta mitään Luottokunnan toimintaa, joten sen käyttötapauksia ei myöskään tarvita.

Käyttötapauksia voi ketjuttaa include-nuolella, mutta kaavioiden selkeys kärsii siitä helposti. Perintänuolta kannattaa käyttää vain tilanteissa, jossa on suurempi käyttötapaus josta voi tehdä pienempiä. Esimerkiksi Ylläpitäjällä "Tuotteiden hallinta", jolla on alikäyttötapauksina "Lisää tuote", "Päivitä tuotteen tietoja" yms.

Tärkeimpiä asioita käyttötapausten tarkemmissa kuvauksissa on esiehto, jälkiehto, käyttäjät, käyttötapauksen kulku ja poikkeuksellinen toiminta. Erittäin hyvä esimerkki tämän viikon tehtävässä poikkeuksellisesta toiminnasta on luottokunnan rajapinnan kautta maksun tarkistaminen. Jos maksu ei mene luottokunnasta läpi, emme todellakaan halua jatkaa käyttötapausta eteenpäin ja lähettää käyttäjälle maksamattomia tavaroita, vaan ilmoittaa käyttäjälle epäonnistuneesta maksusta ja palauttaa sopivalle sivulle järjestelmässä.