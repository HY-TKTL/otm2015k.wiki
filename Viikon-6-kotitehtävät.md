## 1

Asiakaspalaverin aikana järjestelmää tilaava asiakas kertoi seuraavaa:

Yrityksellämme on joukko ruokien ja tuotteiden asetteluun erikoistuneita työntekijöitä, joiden toimenkuvana on kerätä ideoita ja kuvia ketjumme kahviloiden ja kauppojen asetteluista.  Tällä hetkellä käytämme sähköpostia digikameralla otettujen kuvien siirtämiseen, mutta haluaisimme jotain nykyaikaisempaa. 

Tavoitteenamme on saada teiltä järjestelmä johon työntekijämme voivat lisätä työpäivien aikana kerättyjä kuvia.  Varustamme työntekijämme kännykkäkameroilla sekä normaalileilla digikameroilla.  Järjestelmän tulee tukea kuvien vastaanottamista sekä MMS-viestinä suoraan kännyköistä, sekä www-sivuna näkyvän lähetyslomakkeen kautta. 

Jokaisella työntekijällä on käyttäjätunnus järjestelmään, jota käytetään myös lähetetyissä kuvissa tietona.  Kuvia katsottaessa pitää siis näkyä kenen lähettämä kuva on.  Jokaiseen käyttäjätunnukseen liittyy myös yksi tai useampi puhelinnumero, jonka avulla MMS-viestinä lähetettyjen kuvien lähettäjä saadaan myös selville. 

Järjestelmän pitää tarjota mahdollisuus kuvien listaamiseen eri kategorioihin perustuen, esimerkiksi sesonkeihin perustuen. Sesonkikategoriaan kuuluvat muunmuassa joulukuvat, pääsiäiskuvat jne.  Jokainen kuva voi olla yhdessä tai useammassa kategoriassa, ja niitä pitää myös pystyä hakemaan kategorioiden perusteella.

Käyttäjät voivat myös kommentoida toisten lisäämiä kuvia, sekä antaa niille suosituksia __like__-tyylisesti.  Normaalien työntekijöiden lisäksi järjestelmää käyttävät myös ns. managerit, jotka eivät itse lähetä kuvia järjestelmään mutta voivat kommentoida niitä.  Managereiden pitää myös pystyä luomaan raportteja lähetetyistä kuvista. Kerran viikossa sihteerit siirtävät viikon aikana valmistuneet raportit järjestelmästä erilliseen toiminnanohjausjärjestelmäämme. 

*Tee ylläolevasta ohjelmakuvauksesta käyttötapausmalli*. Eli etsi käyttäjät (kertaa viikon 1 kalvoilta mikä on käyttötapauksen käyttäjä eli englanniksi actor), listaa käyttötapaukaukset (tarkkaa kuvausta ei tarvita, nimi, käyttäjät sekä esiehdot riittävät) ja piirrä käyttötapausdiagrammi.

## 2

Tee ylläolevasta kuvauksesta määrittelyvaiheen luokkakaavio, joka tarkentaa kuvienhallintajärjestelmän käsitteistön ja käsitteiden suhteet. 

HUOM: *älä lisää toiminnallisuutta määrittelyvaiheen luokkakaavioon*, älä mieti kuka tekee ja mitä, keskity luokkien olioiden pysyväluontoisiin yhteyksiin. 

## 3

Ohjelmoinnin jatkokurssin viikon 3 viimeisenä tehtävän oli [Numerotiedustelu](https://www.cs.helsinki.fi/group/java/s2013-ohpe/ohja/viikko9/#133numerotiedustelu.) Numerotiedustelulla on 7 eri toimintoa, joita käyttäjä käyttää "komentotulkki"-tyylisesti. Perinteiden tapa toteuttaa komentotulkki on tehdä iso valintarakenne jossa on oma if-haara jokaista komentoa kohti. Rakenne on hieman ikävä ja laajennettavuudeltaan huono sillä uuden komennon lisääminen edellyttää valintarakenteen todennäköisesti muutosten tekemistä useampaan paikkaan koodia.

Vaihtoehtoinen "olio-orientoitunut" tapa tehdä komentotulkki on tehdä jokaisesta esillisestä komennosta abstraktin luokan Komento aliluokkia. 

[Täältä](../raw/master/koodi/Numerotiedustelu.zip?raw=true) löydät numerotiedustelusta version, jossa komentotulkki on toteutettu olio-orientoituneesti.

Kokeile ohjelmaa ja selvitä itsellesi sen toimintaperiaate. Ohjelman rakennetta ja toimintaperiaatetta ei välttämättä ole aluksi ihan helppo ymmärtää.

*Kuvaa ohjelman rakenne pakkauskaaviona.* Tässä tehtävässä ei ole tarvetta kuvata pakkauskaavion tasolla pakkausten sisällä olevia luokkia.

## 4

Kuvaa edellisen tehtävän ohjelman rakenne luokkakaaviona.

Huom: Oliolla olevan HashMap:in voi ajatella luokkakaavion suhteen olevan samanlainen kuin ArrayList, eli sitä ei kannattane luokkakaavioon merkitä omana luokkanaan. 

Kaikkia Komennon periviä luokkia ei kaavioon kannata merkitä.

## 5

Kuvaa sekvenssikaaviona mitä tapahtuu kun edellisen tehtävän pääohjelma käynnistää sovelluksen eli kutsuu metodia ```suorita``` ja käyttäjä antaa komentoriville seuraavat syötteet:

```
1
pekka
040-1234567
5
pekka
x
```


Oliolla olevan HashMap:in voi ajatella myös sekvenssikaavion suhteen olevan samanlainen kuin ArrayList, eli sitä ei kannattane merkitä kaavioon omana oliona.

Aloita sekvenssikaavio siis hetkestä jolloin kaikki komento-oliot on jo luotu ja pääohjelma kutsuu luokan Sovellus metodia suorita().

## 6

Luennoilla ja kalvoissa on mainittu 3 oliosuunnittelun periaatetta:

*Single responsibility principle*

Luokilla tulisi olla vain yksi selkeä vastuu. Vastuulla oikeastaan tarkoitetaan potentiaalista syytä muutokselle. Ei ole esimerkiksi viisasta laittaa käyttäjän syötteen lukemista minkään sovellusolion tehtäväksi. Syötteen lukeminen on oma selkeä vastuunsa ja sitä varten tulisi olla oma luokka. Sovellusoliot sitten tarpeen vaatiessa kutsuvat syötteenlukijaolioita. 

*Program to interfaces, not to concrete implementations*

Älä ohjelmoi siten, että olet riippuvainen konkreettisista luokista, on järkevämpi olla riippuvainen ainoastaan rajapinnasta. Esim. lypsyrobootista (ks. viime viikon tehtävä __Maidon elämää__)  tulee monikäyttöisempi kun se määrittelee lypsettävän olevan joku rajapinnan Lypsava toteuttava olio:

``` java
    public void lypsa(Lypsava lypsettava) {
        // ...
        double maitoa = lypsettava.lypsa();
        sailio.lisaaSailioon(maitoa);
    }
```

*Favor composition over inheritance*

Rakenna toiminnallisuutta monimutkaisen perintähierarkian sijaan liittämällä yhteen joukkoon selkeän vastuun omaavia "pieniä"~olioita. Hyvänä esimerkkinä tästä ohjelmoinnin jatkokurssin viikon 4 __MuistavaTuotevarasto__ jota käsiteltiin luennolla

Tämän periaatteen soveltaminen on siis yksi keino, jonka avulla saadaan oliot noudattamaan single responsibility -periaatetta.

Tehtävät:
* Toteuttaako viime viikon tehtävä __Maidon elämä__ kaikkia em. periaatteita? Jos ei niin mikä rikkoutuu?
* Toteuttaako tehtävien 3-5 olio-orientoitu komentotulkki kaikkia em. periaatteita? Jos ei niin mikä rikkoutuu?
* Etsi ohjelmoinnin perusteiden ja jatkokurssin sekä tämän kurssin materiaaleista (luentomateriaalista ja laskareista ja mallivastauksista) esimerkkejä (ainakin 3 esimerkkiä) jotka rikkovat jonkun ym. periaatteista. Kerro miten korjaisit tilanteen.
* Minkä takia em. periaatteet ovat tärkeitä? Saako niitä rikkoa? Missä tilanteissa?

## 7 

Luentomonisteessa ja monisteessa mainituilla www-sivuilla on lueteltu joitain koodihajuja (code smell), jotka ovat siis kooditasolla näkyviä merkkejä laiskasta ohjelmointityylistä tai huonosta oliosuunnittelusta. Koodihaju yleensä johtaa jossain vaiheessa ongelmiin jos koodia on muutettava. 

Etsi omista ohjelmoinnin perusteiden ja ohjelmoinnin jatkokurssin laskarivastauksistasi tai mallivastauksista tai luentomateriaalista ainakin 4 esimerkkiä, joissa esiintyy jotain koodihajuja.

Riittää että listaat mitä koodihajuja löysit. Ei tarvitse kirjoittaa paperille koodiesimerkkejä ellei erityisesti halua.