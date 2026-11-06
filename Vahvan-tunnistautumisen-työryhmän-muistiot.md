## Palaveri 5.11.2026

Läsnä: Anneli Österman, Johanna Räisä ja Emmi Takkinen (Koha-Suomi), Kati Sillgren (Helle), Elina Uotila (Kirkes), Iina Niemi (Vaski), Hanna Hyttinen (Vaara), Janne Seppänen (Lastu), Tuomas Kunttu (Kyyti), Pirkko-Liisa Lauhikari (OUTI)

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
     * varaustunnuksen lisääminen/tarkistaminen rekistöröitymisen yhteydessä
       * tätä on joskus ehdotettu, onko tarvetta?

Päätetty:
* Aluksi vain hetullisten asiakkaiden rekisteröinti mahdolliseksi Suomi.fi-tunnistautumisen kautta
  * Seuraavassa vaiheessa myös hetuttomien asiakkaiden rekisteröinti.
  * Tämän jälkeen tutkitaan digitaallisen kirjatokortin luomista.
* Varaustunnus-kenttä lisätään lomakkeelle, mutta ei-pakollisena.
* Kaikilla kimpoilla ei ole käytössä kutsumanimi-kenttää tai etunimi-kenttään on lisättävä kaikki etunimet.
 * Lisätään etunimi-kenttään kaikki Suomi.fi:stä tulevat etunimet.
* Viestiasetuksien lisäämisestä kysytään lomakkeella ja ne lisätään käyttäjälle automaattisesti. Vaskin rekisteröitymislomakkeella on valmiit kysymykset, joita voi hyödyntää.
* Lomakkeella kysytään takaajan mahdollista korttinumeroa ja sen oikeellisuus on varmennettava syöttämällä pin-koodi.
* Suomi.fi-rajapinnan testausmahdollisuutta selvitellään Joensuun kanssa.
* Jo olemassa olevan asiakkuuden voi tarkistaa tässä vaiheessa hetulla, PatronDuplicateMatchingAddFields-asetusta ei tarvita.
* Luodaan uusi viestipohja kortin noutomuistutukselle ja croni lähettämään muistutus (lähetys lasketaan asiakkuuden luontipäivästä).
* Luodaan JS-rimpsu, joka disabloi HAKEMUS-asiakastyypin korttinumeron, näin varmistetaan asiakastyypin vaihtaminen kun asiakas tulee noutamaan korttia.
* Estetään lainaus yms. laina- ja maksusäännöillä HAKEMUS-asiakastyypeiltä.