## MySQL.NET

### Johdanto
Tarkoituksena oli tehdä pohja MySQL-tietokannan käsittelylle, jossa tietoturvallisuudesta on huolehdittu. Pohja on tietokannan rakenteesta riippumaton ja sitä voidaan hyödyntää kaikissa .NET-ympäristöissä (ASP, WPF jne), joissa voidaan käyttää CSharppia.

Pohjan käyttö mahdollistaa sen, että voidaan alkaa heti tekemään sovelluksen toiminnallisuutta eli kyseiselle sovellukselle ominaisia kyselyjä kantaan. Esimerkiksi ei tarvitse alkaa joka kerta miettimään alusta, kuinka SqlCommandilla muodostetaan kysely ja liitetään siihen parametrit SQL-injektion estämiseksi, vaan tämä hoituu yhdellä metodi kutsulla. Pohjaan on toteutettu seuraavat kooditason tietoturva ratkaisut:

1. [Kyselyjen parametrisointi](#parametrit)
2. [Syötteiden tarkistukset](#syotteet)
3. [Virheilmoitusten käsittely](#virheet)
4. [Käyttäjien autentikointi ja autorisointi](#auth)
5. [Arkaluontoisen datan salaus](#hash)

### Pohjan käyttöönotto:

1. Laitetaan config-tiedostoon (Web.config, App.config) connection string nimeltä "ConnectionString", jossa kerrotaan oman kannan tiedot.
2. Liitetään Database.cs -luokka omaan projektiin ja luodaan db-olio.
3. Voidaan alkaa kirjoittamaan sovelluksessa tarvittavia kyselyjä kantaan seuraavilla tavoilla:

**Kannasta taulun kaiken sisällön hakeminen DataTableen:**

`DataTable dt = db.Table("henkilot");`

**Kannasta taulun tietyn sisällön hakeminen DataTableen:**

`DataTable dt = db.Query("SELECT etunimi, sukunimi FROM henkilot")`

**NonQueryt (UPDATE, INSERT, DELETE):**

`int affectedRows = db.nQuery("INSERT INTO henkilot...")`
<a name="parametrit">
### Parametrien kiinnitys kyselyyn SQL-injektion estämiseksi
</a>
**Tapa 1.) Annetaan parametrit suoraan Query-metodille**

esim.

`db.nQuery("UPDATE henkilot SET sukunimi=@snimi WHERE tunnus=@tunnus", new string[] { "@tunnus", tunnus, "@snimi", snimi });`

Metodille siis annetaan jokin kysely, ja pilkun jälkeen taulukko kyselyyn kiinnitettävistä parametreista. Taulukon syntaksi on: { parametri1, arvo1, parametri2, arvo2, ... }

**Tapa 2.) Kiinnitetään yksittäinen parametri Bind-metodilla**

esim.
`db.Bind("tunnus", tunnus);` 

Jonka jälkeen voidaan tehdä kysely:

`int i = db.nQuery("DELETE FROM henkilot WHERE tunnus=@tunnus");`

**Tapa 3.) Kiinnitetään useita parametreja kerralla Bind-metodilla**

esim.
`db.Bind(new string[] { "@tunnus", tunnus, "@snimi", snimi, "@enimi", enimi, "@osoite", osoite, "@puhnro", puhnro });`

Jonka jälkeen voidaan tehdä kysely:

`db.nQuery("INSERT INTO henkilot (tunnus, sukunimi, etunimi, osoite, puhnro) VALUES (@tunnus, @snimi, @enimi, @osoite, @puhnro)");`

### Miksi parametrisoida kyselyt?

Mikä hyöty kyselyjen parametrisoinnista ja näiden bindaus metodien käytöstä sitten on? OWASP:n mukaan SQL-injektio on kaikkein kriittisin riski web-sovellukselle. SQL-injektion tarkoituksena on syöttää web-sovelluksen käyttämälle tietokantasovellukselle haitallista koodia. Haitallisen koodin tarkoitus on muokata ohjelmoijan tekemää tietokantakyselyä halutulla tavalla. Tämä sarjakuva kertoo hyvin SQL-injektion idean:

![sql-injektio](http://images-cdn.9gag.com/photo/a2mO5dd_700b.jpg)

### Kuinka SQL-injektio estetään?

Parametrisoitujen kyselyjen käyttäminen on paras tapa estää SQL-injektio. Kyselyn turvallisuus perustuu siihen, ettei käyttäjän syötettä käytetä kyselyä valmistellessa. Käyttäjän syöte lisätään kyselyyn vasta siinä vaiheessa, kun tietokantasovellus tietää miltä kysely tulee näyttämään.

Vaikka SQL-injektion estäminen on varsin yksinkertainen toimenpide, se jää silti usein tekemättä. Syynä voi olla ohjelmoijan laiskuus tai asian unohtaminen. Näitä seikkoja varten toteutimme bindaus metodit. Niillä pyritään saamaan kyselyjen parametrisointi mahdollisimman helpoksi ja nopeaksi toimenpiteeksi. Tavallisesti jokaisen parametrin kiinnittäminen komentoon pitäisi tehdä yksitellen (`cmd.Parameters.AddWithValue(parametri, arvo)` ...), mutta bindaus metodit mahdollistavat useiden parametrien kiinnittämisen kerralla suoraan kyselyn yhteydessä. Bindaus voidaan tehdä kolmella eri tavalla, jotka esiteltiin aiemmin.
<a name="syotteet">
### Käyttäjän syötteiden validointi
</a>
Kaikkiin käyttäjän antamiin syötteisiin tulee suhtautua sillä varauksella, että se voi sisältää haitallista materiaalia. Käyttäjän syötteiden validoinnin ideana on tarkistaa, että käyttäjän antama syöte vastaa sovelluksen odottamaa syötettä.

Syötteiden oikeellisuutta tutkiessa kannattaa hyödyntää ns. whitelist-menetelmää. Tämän menetelmän perusajatuksena on se, että kaikki syötteessä olevat merkit ovat kiellettyjä, poislukien erikseen sallitut merkit. Syötteen rajaus riippuu täysin kontekstista, mutta rajaus on syytä tehdä aina niin tarkasti kuin mahdollista. Pohjaan on tehty esimerkkinä yleisiä syötteiden rajauksia käyttäen säännöllisiä lausekkeita (regex):

![regex](https://raw.githubusercontent.com/vuoale/MySQL.NET/master/regex.png)

Esim. UI-kerroksesta kutsutaan BL-kerroksen metodia _AddPerson_, jolle annetaan parametreinä käyttäjän syöttämät tiedot. Ennen kuin BL-kerros kutsuu DB-kerrosta kyselyn tekemiseen, tarkistetaan jokainen annettu syöte _Regex.IsMatch_ metodilla. Se vertaa annettuja syötteitä ohjelmoijan määrittelemiin säännöllisiin lausekkeisiin, ja lopettaa suorittamisen heti, jos syöte ei vastaa sitä mitä odotetaan.

Syötteitä validoidessa on muistettava se tärkeä seikka, ettei selainpuolella tehty validointi ole koskaan riittävä tietoturvan kannalta. Selainpuolen validoinnin saa helposti pois päältä, ja jos palvelinpuolen validointi on heikko tai puuttuu, on sovellus täysin avoin hyökkäyksille.
<a name="virheet">
### Ohjelman virheilmoitukset
</a>
Kun ohjelma näyttää virheilmoituksen, se ei saa kertoa sellaista tietoa, mitä hyökkääjä voi käyttää hyväkseen. Esimerkiksi jos ohjelmassa tietokantaan kirjautuminen epäonnistuu, ei näytetä virheilmoitusta, jossa näytetään käyttäjätunnus jolla kantaan yritetään kirjautua.

Pohjassa on otettu ohjelman virheilmoitukset pois päältä, ja virheen tapahtuessa käyttäjä ohjataan jollekkin sivulle, jossa näytetään käyttäjälle asianmukainen ilmoitus. ASP.NETissä tämä tehdään Web.config määrittelyllä:

```
    <customErrors mode="On" defaultRedirect="AppErrors.aspx">
      <error statusCode="404" redirect="NoSuchPage.aspx"/>
      <error statusCode="403" redirect="NoAccessAllowed.aspx"/>
    </customErrors>
```

<a name="auth">
### Autentikointi ja autorisointi
</a>
Tietoturvallisessa sovelluksessa täytyy erotella oikeat ja väärät käyttäjät. Tätä kutsutaan autentikoinniksi ja sen tarkoitus on tunnistaa käyttäjä. Autentikointia seuraa yleensä autorisointi, joka tarkoittaa tunnistetun käyttäjän rajoittamista sovelluksessa.

Pohjassa autentikointi ja authorisointi tehdään kantaa vasten, mihin käyttäjätunnukset, salasanat hashattuna sekä käyttäjän rooli on tallennettu. Autentikointi tehdään ASP.NETin Forms-menetelmällä. Käyttäjien authorisointi sivuston eri toimintoihin tehdään roolien perusteella.
<a name="hash">
### Arkaluontoisen datan salaus
</a>

Mikäli tietokanta sisältää arkaluontoista dataa kuten salasanoja, ne tulee tallentaa hashattuna.
Jos arkaluontoinen data koskaan päätyy vääriin käsiin, on sen hyödyntäminen huomattavasti vaikeampaa, kun kyseinen data ei ole tallennettuna selkokielisenä. 

### Lähteet

* [Web-kehitys ja tietoturva](http://www.theseus.fi/bitstream/handle/10024/67159/Nykanen_Risto.pdf?sequence=2)
* [Protect From SQL Injection in ASP.NET](https://msdn.microsoft.com/en-us/library/ff648339.aspx)
* [Implementing Application Security](https://www.k-state.edu/its/security/training/mstraining/application.security.pdf)
* [Display Safe Error Messages](https://msdn.microsoft.com/en-us/library/994a1482.aspx)
* [How To Implement Forms-Based Authentication](https://support.microsoft.com/en-us/kb/308157)
* [Authentication and Authorization](https://developer.apple.com/library/content/documentation/Security/Conceptual/Security_Overview/AuthenticationAndAuthorization/AuthenticationAndAuthorization.html)

