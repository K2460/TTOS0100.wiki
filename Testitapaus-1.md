### Testitapaus ID: 1

* Testitapauksen suunnittelija: Tuomo Miettinen
* Testitapauksen hyväksyjä:
* Luontipvm: 1.4.2017

### Päivityshistoria

* Versio 0.1 - 1.4.2017 - Tuomo Miettinen - Testitapaus luotu

### Lähde testille

Testi on suunniteltu [Use Case 1:n](https://github.com/K2460/TTOS0100/wiki/Use-Case-1) pohjalta

### Alkutilanne (Pre-State):

* Opiskelijalla pitää olla ASIO-tuunnukset ja vaadittavat tiedot ASIO-tietokannassa

### Testiaskeleet (Test Steps)

| Askel | Odotettu tulos |
| :-: | :-: |
| Syötetään tiedot ja painetaan login nappulaa | Opiskelija pääsee sisään palveluun |
| Muunnetaan opiskelijan tietoja ASIO:ssa | Tiedot päivittyvät palveluun |

### Huomioitava testin aikana

* Ei huomioita

### Testin lopputilanne (End-State)

* Lopputilanne --> Opiskelijan pääsy palveluun ASIO tunnuksilla on varmistettu

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opiskelija pääsee kirjautumaan palveluun ASIO tunnuksilla. Palvelu myös hakee päivittyneet tiedot ASIO tietokannasta automaattisesti.

* FAIL: Opiskelija ei pääse kirjautumaan sisään palveluun, eikä tiedot päivity.


