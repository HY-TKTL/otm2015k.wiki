## Laskuri
Monet tekivät Laskurin testejä tähän tyyliin:

`assertEquals("00", laskuri.toString());`

Tämä on ihan toimiva tapa, mutta assertEquals osaa myös vertailla muita arvoja. Eli laskuritehtävässä testejä olisi voinut myös tehdä myös laskurin arvo()-metodin avulla. Esimerkiksi

`assertEquals(0, laskuri.arvo());`

Tässä on se etu verrattuna ensimmäisen esimerkkiin, että jos etunolla ei enää toimi, tai toString()-metodin toimintaa muutetaan, niin vähemmän testejä hajoaa. Jos kaikki testit on tehty toString()-metodilla, kaikki niistä ilmoittavat epäonnistuneensa toString():n muuttuessa, vaikka tarkoitus ei edes ollut sitä testata.

Toinen hyvä huomio on tehdä apumetodeja ja käyttää for-looppia testeissäkin. Jos huomaatte tehneenne tällaisen koodin:

```java
laskuri.etene();
laskuri.etene();
laskuri.etene();
laskuri.etene();
laskuri.etene();
```

Kannattaa miettiä voisiko sitä lyhentää sopivalla while:llä tai for:lla.

## Lukutilasto ja kattavat testit

Lukutilastossa kattavat testit olivat sellaiset jotka varmistivat ainakin seuraavat asiat:
* Lukujen summa on alussa 0
* Lukujen määrä on alussa 0
* Yhden luvun lisäämisen jälkeen summa on päivittynyt oikein
* Yhden luvun lisäämisen jälkeen määrä on päivittynyt oikein
* Samat kahdella tai useammalla luvulla.
* Keskiarvo toimii ennenkuin lukuja on lisätty (palauttaa 0, eikä kaadu nollalla jakamiseen)
* Keskiarvo toimii yhdellä luvulla
* Keskiarvo toimii useammalla luvulla

Negatiivisten lukujen toiminnan varmistaminen on hyvä bonus. 

Palaamme muutaman viikon kuluttua ohjelmien kattavaan testaamiseen rivikattavuutta ja mutaatiotestausta hyödyntäen.













