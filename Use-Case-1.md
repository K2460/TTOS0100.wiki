## Käyttötapaus: Log in ASIOn kautta

Opiskelijan login toimii ASIO tunnuksilla. Palvelu käyttää käyttäjätietojen pohjana ASIO:n tietokantaa.

### Vaatimukset & taustatiedot

* Palvelun on päästävä ASIO tietokantaan kiinni vähintään kerran, jotta käyttäjätiedot saadaan palvelun tietokantaan
* Kirjautumisen on toimittava vaikka yhteyttä ASIO:n henkilötietokantaan ei ole.

### Käyttötapauksen kuvaus

* Käyttäjä syöttää ASIO tunnukset login ruudulla
* Palvelu etsii onko käyttäjä opiskelija
* Palvelu saa ASIO-tietokannasta oleelliset tiedot (nimi, email, puhelinnro.), jotta näkee näkee onko käyttäjä vapaaehtoinen vertaisarvostelija

### Lopputulema

Opiskelija pääsee palveluun sisään ja voi alkaa lisäämään tiedostoja. Voi myös valita vertaisarvostelijan.