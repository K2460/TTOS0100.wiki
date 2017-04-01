### Testitapaus ID: 2

* Testitapauksen suunnittelija: Tuomo Miettinen
* Testitapauksen hyväksyjä:
* Luontipvm: 1.4.2017

### Päivityshistoria

* Versio 0.1 - 1.4.2017 - Tuomo Miettinen - Testitapaus luotu

### Testitapauksen kuvaus

* Testataan dokumentin lataamista palveluun ja palvelusta.

### Lähde testille

Testi on suunniteltu [Use Case 2:n](https://github.com/K2460/TTOS0100/wiki/Use-Case-2) pohjalta

### Alkutilanne (Pre-State):

* Opiskelijan pitää olla kirjautunut palveluun.
* Opiskelijalla pitää olla ohjaaja.

### Testiaskeleet (Test Steps)

| Askel | Odotettu tulos |
| :-: | :-: |
| Lähetetään opinnäytetyö palveluun | Työ menee palveluun |
| | Ohjaaja näkee työn |
| Työn katsominen | Työ avautuu selaimessa |
| Työn lataaminen | Työ avautuu tietokoneelle |

### Huomioitava testin aikana

* Testiä pitää seurata oppilaan ja ohjaajan näkökulmista, jotta voidaan todeta että palvelu toimii halutulla tavalla.

### Testin lopputilanne (End-State)

* Lopputilanne --> Opiskelijalta onnistuu uploading, downloading, ja reading palvelussa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opiskelija voi ladata tiedoston palveluun, katsoa tiedostoa ja ladata tiedoston palvelusta. Ohjaaja näkee ja voi lukea ohjattavansa lähettämät tiedostot.
* FAIL: Opiskelija ei saa ladattua tiedostoja palveluun. Ohjaajat eivät näe ohjattavansa tiedostoja.

