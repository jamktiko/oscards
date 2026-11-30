# Jäljitettävyysmatriisi

Tämä suunnitteluvaiheen matriisi yhdistää [vaatimusmäärittelyn](./vaatimusmäärittely.md) vaatimukset niitä vastaaviin suunniteltuihin testitapauksiin. Vaatimustunnukset (NAV-01, PER-01 jne.) on lisätty tähän matriisiin jäljitettävyyttä varten; niitä ei ole alkuperäisessä vaatimusmäärittelyssä. Siksi jokaisella tunnuksella on myös lähdeviittaus vaatimusmäärittelyn kohtaan. Testitapauksia ei ole vielä toteutettu tai suoritettu. Testitapausten tunnukset eivät ole olemassa olevien testitiedostojen nimiä.

### Testitasot

- **Yksikkötesti (UNIT):** tarkistaa yksittäisen komponentin, funktion tai muun rajatun osan erillään koko sovelluksen käyttäjäpolusta.
- **Integraatiotesti (INT):** tarkistaa, että toisiinsa liittyvät osat, kuten komponentti ja ulkoinen tietolähde, toimivat yhdessä.
- **E2E-testi:** tarkistaa käyttäjän toiminnan selaimessa sovelluksen käyttöliittymän ja sivujen kautta.
- **Manuaalinen tarkistus / aineiston validointi / build-tarkistus:** erikseen nimetty tarkistus, joka ei ole yksikkö- eikä E2E-testi.

Matriisia päivitetään testauksen edetessä:

1. **Suunniteltu** – testitapaus ja odotettu tulos on määritelty.
2. **Toteutettu** – testitapaus on kirjoitettu tai muu testausvalmistelu on tehty.
3. **Suoritettu** – testitapaus on suoritettu; kirjaa tulos ja mahdollinen virhe.

## Vaatimusten ja testitapausten jäljitettävyys

| Matriisitunnus | Vaatimusmäärittelyn kohta | Vaatimus | Suunniteltu testitapaus ja odotettu tulos | Testitaso / menetelmä | Tila |
| --- | --- | --- | --- | --- | --- |
| NAV-01 | 3.1 Navigointi | Etusivulta pääsee näyttelijöiden ja ohjaajien sivuille. | **TC-NAV-01:** Avaa etusivu ja valitse näyttelijät sekä ohjaajat. Molempien sivujen tulee avautua oikeilla reiteillä. | E2E-testi | Suunniteltu |
| NAV-02 | 3.1 Navigointi | Jokaiselta sivulta voi palata etusivulle. | **TC-NAV-02:** Avaa etusivu näyttelijä-, ohjaaja-, suosikki- ja credits-sivulta. Jokaisesta siirtymästä tulee päätyä etusivulle. | E2E-testi | Suunniteltu |
| NAV-03 | 3.1 Navigointi | Käyttäjä voi siirtyä suosikkisivulle ja credits-sivulle. | **TC-NAV-03:** Käytä navigaation suosikki- ja credits-linkkejä. Linkkien tulee avata oikeat sivut. | E2E-testi | Suunniteltu |
| PER-01 | 3.2 Näyttelijät ja ohjaajat | Näyttelijät ja ohjaajat näytetään henkilökortteina, joissa on nimi, kuva, syntymäaika, kansallisuus, Oscar-ehdokkuudet ja -voitot sekä elokuvien määrä. | **TC-PER-01-UNIT:** Tarkista henkilökorttikomponentin kaikki kentät testidatalla. **TC-PER-01-E2E:** Tarkista näyttelijä- ja ohjaajasivulla, että kortit näyttävät vaaditut kentät oikeilla tiedoilla. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| PER-02 | 3.2 Näyttelijät ja ohjaajat | Henkilökortteja voi selata karusellissa. | **TC-PER-02-UNIT:** Testaa karusellin siirtymät eteen, taakse ja viereisen kortin valinnalla. **TC-PER-02-E2E:** Käytä karusellia näyttelijä- ja ohjaajasivulla ja varmista, että valittu henkilö vaihtuu. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| PER-03 | 3.2 Näyttelijät ja ohjaajat | Henkilön valinta näyttää hänen elokuvansa. | **TC-PER-03-E2E:** Valitse näyttelijä ja ohjaaja. Kummankin yhteydessä tulee näkyä juuri valitun henkilön elokuvia. | E2E-testi | Suunniteltu |
| MOV-01 | 3.3 Elokuvat | Elokuvakortissa näkyvät nimi, julkaisuvuosi, kesto, IMDb-arvosana, Oscar-voittojen määrä ja posterikuva. | **TC-MOV-01-UNIT:** Tarkista elokuvakortin kentät testidatalla. **TC-MOV-01-E2E:** Tarkista elokuvan tiedot käyttäjän avaamassa elokuvanäkymässä. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| MOV-02 | 3.3 Elokuvat | Elokuvia voi selata karusellissa. | **TC-MOV-02-UNIT:** Testaa elokuvakarusellin valinnan ja siirtymien logiikka erillään sivusta. **TC-MOV-02-E2E:** Selaa elokuvia käyttöliittymän kautta ja varmista näkyvän elokuvan vaihtuminen. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| MOV-03 | 3.3 Elokuvat | Tunnettu suoratoistopalvelu näytetään linkkinä ja puuttuva tieto ilmoitetaan tekstillä `Not available`. | **TC-MOV-03-UNIT:** Tarkista elokuvakortilta palvelulinkin ja `Not available` -tekstin renderöinti testidatalla. **TC-MOV-03-E2E:** Tarkista vastaavat tiedot elokuvanäkymässä ja linkin kohde. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| FAV-01 | 3.4 Suosikit | Elokuvan voi lisätä ja poistaa suosikeista, ja toiminnosta näytetään ilmoitus. | **TC-FAV-01-UNIT:** Testaa suosikin lisäys- ja poistotoiminnot sekä niihin liittyvät tilapäivitykset erillään sivunavigoinnista. **TC-FAV-01-E2E:** Lisää ja poista suosikki käyttöliittymän kautta; tilan ja ilmoituksen tulee päivittyä. | Yksikkötesti (UNIT); E2E-testi | Suunniteltu |
| FAV-02 | 3.4 Suosikit | Suosikit näkyvät omalla sivullaan ja tyhjä lista näyttää `No favorites yet`. | **TC-FAV-02-E2E:** Avaa suosikkisivu tyhjällä listalla ja lisää sitten suosikki. Tyhjän listan ilmoituksen tulee ensin näkyä ja lisätyn elokuvan sen jälkeen näkyä sivulla. | E2E-testi | Suunniteltu |
| FAV-03 | 3.4 Suosikit | Suosikkielokuvan tarkemmat tiedot voi avata. | **TC-FAV-03-E2E:** Avaa suosikkielokuvan tarkempi näkymä ja sulje se. Elokuvan tietojen tulee näkyä avattaessa ja näkymän sulkeutua pyydettäessä. | E2E-testi | Suunniteltu |
| FAV-04 | 3.4 Suosikit | Suosikit säilyvät vähintään nykyisen käyttöistunnon ajan. | **TC-FAV-04-E2E:** Lisää elokuva suosikiksi, siirry toiselle sivulle ja palaa suosikkisivulle saman istunnon aikana. Suosikin tulee olla edelleen tallessa. | E2E-testi | Suunniteltu |
| CRE-01 | 3.5 Credits | Credits-sivulla näytetään tekijät, kuvien lähteet sekä käytetyt verkkopalvelut ja rajapinnat. | **TC-CRE-01-E2E:** Avaa credits-sivun tietoryhmät ja tarkista, että tekijät, kuvalähteet sekä verkkopalvelut ja rajapinnat on esitetty. Linkkien tulee johtaa määriteltyihin lähteisiin. | E2E-testi | Suunniteltu |
| CRE-02 | 3.5 Credits | Credits-sivun tietoryhmiä voi avata ja sulkea. | **TC-CRE-02-E2E:** Avaa ja sulje credits-sivun tietoryhmät. Sisällön tulee tulla näkyviin avattaessa ja poistua näkyvistä suljettaessa. | E2E-testi | Suunniteltu |
| DAT-01 | 5 Tietovaatimukset | Henkilötiedoissa on vaatimusmäärittelyn mukaiset kentät. | **TC-DAT-01:** Tarkista testiaineiston henkilöiltä nimen, kuvan, syntymäajan, kansallisuuden, Oscar-ehdokkuuksien, Oscar-voittojen ja elokuvien määrän olemassaolo ja tietotyyppi. | Automaattinen aineiston validointi (ei UNIT- eikä E2E-testi) | Suunniteltu |
| DAT-02 | 5 Tietovaatimukset | Elokuvatiedoissa on nimi, vuosi, kesto, IMDb-arvosana, Oscar-voittojen määrä, yksilöivä tunniste ja suoratoistotiedot. | **TC-DAT-02:** Tarkista elokuvien vaaditut kentät, tunnisteiden yksilöllisyys sekä suoratoistotietojen sallittu puuttuminen. | Automaattinen aineiston validointi (ei UNIT- eikä E2E-testi) | Suunniteltu |
| NFR-01 | 6 Ei-toiminnalliset vaatimukset | Sovellus toimii nykyaikaisella verkkoselaimella. | **TC-NFR-01-E2E:** Avaa sovelluksen keskeiset sivut sovituissa selaimissa ja tarkista, että sivut ja keskeiset toiminnot toimivat kussakin selaimessa. | Selainkohtainen E2E-testi | Suunniteltu |
| NFR-02 | 6 Ei-toiminnalliset vaatimukset | Käyttöliittymä toimii tietokoneella ja mobiililaitteella. | **TC-NFR-02-E2E:** Tarkista etusivu, henkilö-, suosikki- ja credits-sivut sovituilla mobiili- ja työpöytänäkymillä. Sisällön ja toimintojen tulee olla käytettävissä ilman tahatonta vaakasuuntaista ylivuotoa. | Responsiivinen E2E-testi | Suunniteltu |
| NFR-03 | 6 Ei-toiminnalliset vaatimukset | Käyttöliittymä on selkeä ja yhdenmukainen, kontrasti riittävä ja painikkeet tunnistettavia. | **TC-NFR-03:** Tarkista käyttöliittymä sovittua käytettävyys- ja saavutettavuustarkistuslistaa vasten: kontrasti, painikkeiden tunnistettavuus, näppäimistökäyttö ja sivujen yhdenmukaisuus. | Manuaalinen tarkistus (ei UNIT- eikä E2E-testi) | Suunniteltu |
| NFR-04 | 6 Ei-toiminnalliset vaatimukset | Sovellus ei vaadi henkilötietoja tai kirjautumista. | **TC-NFR-04:** Käy sovelluksen päätoiminnot läpi ilman kirjautumista ja tarkista, ettei sovellus pyydä henkilötietoja. | Manuaalinen tarkistus (ei UNIT- eikä E2E-testi) | Suunniteltu |
| NFR-05 | 6 Ei-toiminnalliset vaatimukset | Ulkoisen kuvalähteen ongelma ei estä muun sisällön käyttöä. | **TC-NFR-05-INT:** Simuloi posterikuvan latausvirhe ja tarkista, että elokuvakortin muut tiedot säilyvät. **TC-NFR-05-E2E:** Tarkista, että sovelluksen muita sivuja ja toimintoja voi käyttää kuvalähteen ollessa saavuttamattomissa. | Integraatiotesti (INT); E2E-testi | Suunniteltu |
| NFR-06 | 6 Ei-toiminnalliset vaatimukset | Sovellus toteutetaan SvelteKitillä, TypeScriptillä ja Tailwind CSS:llä. | **TC-NFR-06:** Tarkista projektin riippuvuudet ja asetukset sekä suorita sovitut tarkistus- ja build-komennot. Tarkistusten tulee päättyä onnistuneesti. | Staattinen tarkistus ja build (ei UNIT- eikä E2E-testi) | Suunniteltu |

## Suorituksen seuranta

Testitapausten suorituksen jälkeen päivitetään niiden tila ja kirjataan toteutunut tulos sekä mahdollisen virheen tunniste.

| Testitapausten tila | Tulos / virheviite |
| --- | --- |
| Suunniteltu – kaikkia yllä olevia tapauksia ei ole vielä toteutettu tai suoritettu. | Ei vielä tuloksia. |

## Rajaus

Matriisi kattaa vaatimusmäärittelyssä määritellyt toiminnalliset ja ei-toiminnalliset vaatimukset. Vaatimusmäärittelyn rajauksissa mainittuja ominaisuuksia, kuten kirjautumista, vapaata tekstihakua ja suosikkien pilvitallennusta, ei käsitellä testitapauksina.
