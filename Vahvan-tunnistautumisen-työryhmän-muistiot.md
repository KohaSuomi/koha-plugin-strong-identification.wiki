## Palaveri 5.11.2026

Läsnä: Anneli, Johanna, Emmi, Kati, Elina, Iina, Hanna, Janne, Tuomas, Pirkko-Liisa

* Valmiina:
  * REST-rajapinta, jolla haetaan:
     | Kenttä           | Sarake tietokannassa |
     | ---              | ---                  |
     | sukunimi         | surname              |
     | etunimi          | firstname            |
     | kutsumanimi      | preferred_name       |
     | syntymäaika      | dateofbirth          |
     | kirjastopiste    | branchcode           |
     | asiakastyyppi    | categorycode         |
     | osoite           | address              |
     | postinumero      | zipcode              |
     | kaupunki         | city                 |
     | sähköpostiosoite | email                |
     | puhelinnumero    | mobile               |
     | kieli            | lang                 |
     
  * Rajapinta sisältää jo asiakkaan lisäämisen tietokantaan
  * **Tarvitaanko yllä olevien asiakastietojen lisäksi muita tietoja?**
  * **Hetun lisääminen:** tutkittava saako sen suoraan Suomi:fi-rajapinnasta.

  * asiakastyypiksi päätetty:
     * Tunnus: HAKEMUS - Kuvaus: Vahva tunnistautuja
     * Säilytysaika: 2 viikkoa

  * voidaan hyödyntää asetuksia:
     * `PatronSelfRegistrationDefaultCategory`               -> voidaan määritellä asiakastyyppi itse rekisteröityneelle asiakkaalle
     * `PatronSelfRegistrationExpireTemporaryAccountsDelay`  -> määritellään aika, jonka jälkeen kyseiset asiakkaat siivotaan kannasta pois ajolla cleanup_database.pl
     
* Vielä pohdittavana:     
     * yhteys Suomi.fi-rajapintaan
     * Lapsi/huollettavaksi ilmottautuminen. Tästä ollut seuraavaa pohdintaa:
        * Suomi.fi:ssä on puolesta-asiointimahdollisuus, jota voitaneen hyödyntää.
        * Huoltajaa ei saada kiinni lapsiasiakkaaseen sähköisellä ilmoittautumisella, koska huoltajaa ei saada yksiselitteisesti tunnistettua.
           * Teknisesti voitaisiin mahdollisesti käyttää huoltajan kirjastokortin numeroa silloin, kun sellainen on olemassa.
        * Muissa tapauksissa huoltajan tiedot voitaisiin kirjoittaa lomakkeelle ja ne siirtyisivät Kohaan esim. huollettavan asiakkaan Ei-asiakas-takaaja-kenttiin. Korttia haettaessa tiedot sitten täydennettäisiin.
     * Katin ehdotus 25.8.2026: Koha ilmoittamaan asiakastietoa tallentaessa asiakastyypin muutostarpeen, kun asiakastyyppinä on Vahva tunnistautuja.
     * Hyödynnetäänkö asetusta `PatronDuplicateMatchingAddFields` -> määritetään, mitä borrowers-taulun kenttiä käytetään, kun tarkistetaan, onko lisättävä asiakas jo ennestään tietokannassa
     * varaustunnuksen lisääminen/tarkistaminen rekistöröitymisen yhtydessä
       * tätä on joskus ehdotettu, onko tarvetta?