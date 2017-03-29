# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Karo Saharinen on tilannut opinnäytetyön arviointijärjestelmän prosessin kuvauksen ja eri vaiheet. Tavoitteena on selkeyttää opinnäytetyön käsittelyä ja arviontia.

### Palvelukuvaus

Asiakas (Karo) tarvitsee helppokäyttöisen ja sulavan järjestelmän, jonka läpikulku on mahdollisimman automatisoitua sekä vaivatonta. Perusideologiana on, että riittää, kun oppilas syöttää opinnäytetyönsä raakaversion järjestelmään ja prosessi lähtee etenemään eteenpäin automaattisesti. Ensimmäiseksi KV-vastaava saa opinnäytetyön ja hyväksyttyään lähettää sen eteenpäin ohjaajille (1 ja 2). Tässä tapauksessa vastuuhenkilö (Ohjaaja 1) tarkistaa ja korjauttaa opinnäytetyötä oppilaalla kunnes toteaa sen kelvolliseksi eteenpäin lähetettäväksi Ohjaaja 2:lle. Ohjaaja 2 tutkailee, lukee ja mahdollisesti korjauttaa opinnäytetyö opiskelijalla jonka jälkeen opiskelija lähettää ensimmäisen version arviointiin. Arviointisysteemi lähettää viestin muille arvioijille, josta löytyy linkki arviointilomakkeeseen. Kun vastaukset on vastaanotettu, arviointisysteemi hyväksyy ja lähettää arvostelut eteenpäin muille osapuolille.

## Asiakastarina

Ohjaaja 1 asiakastarina

Ensisijaiselle opinnäytetyön ohjaajalle (opettajalle) tulee sähköpostiviesti koulutusvastaavalta, jossa koulutusvastaava pyytää/määrää alkamaan opinnäytetyöohjaajaksi jollekin JAMKin oppilaalle. Viestissä ilmoitetaan ainakin opiskelijan nimi ja opinnäytetyön aihe, tai aihealue.

Opinnäytetyön ohjaaja saa ilmoituksen järjestelmästä, kun opiskelija on esimerkiksi päivittänyt opinnäytetyötään uudempaan versioon, jota ohjaaja voi tarkastella ja tarvittaessa ladata itselleen. Ohjaaja jättää järjestelmään korjausehdotukset, jonka jälkeen opiskelijalle tulee ilmoitus tarkistuksesta ja tarvittavista toimenpiteistä.

Vuorovaikutus ohjaajan ja opiskelijan välillä on jatkuvaa ja kaikki muutokset/tehdyt toiminnot kuitataan vastapuolella. Pätee myös Ohjaaja 2:n tullessa mukaan arviointiprosessiin, jolloin hän ilmoittaa opiskelijalle viimeistelykorjauksista, kunhan on ensin saanut raportin Ohjaaja 1:ltä.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

![Sidosryhmäkuva](http://i.imgur.com/NWmHMA3.png)

### Profiilit

- [Ohjaaja 1](Ohjaaja1)
- [Ohjaaja 2](Ohjaaja2)
- [Tilaaja](Tilaaja)
- [Vertainen](Vertainen)
- [Opiskelija](Opiskelija)
- [Koulutusvastaava](Koulutusvastaava)
- [EvilGenius/Hackerdude](EvilGeniusHackerdude)

## Asiakaspolku (Customer Journey)

![Asiakaspolku](http://i.imgur.com/X9TYnaN.png)

## Touchpoint

![Touchpoint](http://i.imgur.com/7DVAgKE.png)

## Yleiset käyttötapaukset (General Use Cases)

tekstiä

![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vuorovaikutus täytyy toimia järjestelmässä kuittaamalla toiselle osapuolelle muutoksista | Kommunikaatio | Tuomo Miettinen | 
| REQ002 | Järjestelmä ilmoittaa epäaktiivisuudesta muille käyttäjille | Prosessin eteneminen | Tuomo Miettinen | 
| REQ003 | Ylläpidolla on oikeukset asettaa esim. ohjaajan ja opiskelijan oikeuksia | Käyttöoikeudet | Tuomo Miettinen | 
| REQ004 | Ylläpidon pitää pystyä siirtämään oikeuksia poikkeustilanteissa | Käyttöoikeudet | Tuomo Miettinen | 
| REQ005 | Opiskelijan on mahdollista saada aikaisemmat opinnäytetyöraportin versiot käyttöönsä | Versionhallinta | Tuomo Miettinen | 
| REQ006 | Ohjaajan pitää pystyä muokkaamaan ja lukemaan raporttia lataamatta sitä | Käyttöoikeudet | Tuomo Miettinen | 
| REQ007 | Opinnäytetöitä pitää pystyä poistamaan järjestelmästä | Tiedonhallinta | Tuomo Miettinen | 
| REQ008 | Järjestelmän pitää pystyä ilmoittamaan missä vaiheessa arviointi on | Tiedonhallinta | Tuomo Miettinen | 
| REQ009 | Järjestelmän pitää pystyä näyttämään milloin työ on tuotu ja milloin sitä on muokattu | Tiedonhallinta | Tuomo Miettinen | 
| REQ010 | Palvelun täytyy olla yhteensopiva yleisimpien tiedostomuotojen kanssa | Tiedonhallinta | Tuomo Miettinen | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| ETV001 | Pitää toimia jokaisessa selaimessa | Yhteensopivuus | Tuomo Miettinen | 
| ETV002 | Pitää olla yhteydessä koulun tietokantaan | Yhteensopivuus | Tuomo Miettinen | 
| ETV003 | Pitää toimia kaikissa verkoissa | Yhteensopivuus | Tuomo Miettinen | 
| ETV004 | Järjestelmän täytyy olla vakaa | Versionhallinta | Tuomo Miettinen | 
| ETV005 | Järjestelmän pitää ilmoittaa muokatuista tiedoista oppilaalle | Tiedonvälitys | Tuomo Miettinen | 
	

### Suorituskyky? (Performance)

tekstiä

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

tekstiä

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

tekstiä

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

tekstiä

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


prototyyppi


## Tärkeimmät tunnistetut ominaisuudet (Features)

tekstiä

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

tekstiä

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

