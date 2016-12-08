## MySQL.NET

### Johdanto
Tarkoituksena oli tehdä pohja MySQL-tietokannan käsittelylle, jossa tietoturvallisuudesta on huolehdittu. Pohja on tietokannan rakenteesta riippumaton ja sitä voidaan hyödyntää kaikissa .NET-ympäristöissä (ASP, WPF jne), joissa voidaan käyttää CSharppia.

Pohjan käyttö mahdollistaa sen, että voidaan alkaa heti tekemään sovelluksen toiminnallisuutta (kyseiselle sovellukselle ominaisia kyselyjä kantaan). Esimerkiksi ei tarvitse alkaa joka kerta miettimään alusta, kuinka SqlCommandilla muodostetaan kysely ja liitetään siihen parametrit SQL-injektion estämiseksi, vaan tämä hoituu yhdellä metodi kutsulla. Pohjaan on toteutettu seuraavat kooditason tietoturva ratkaisut:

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

Mikä hyöty kyselyjen parametrisoinnista ja näiden bindaus-metodien käytöstä sitten on? OWASP:n mukaan SQL-injektio on kaikkein suurin riski web-sovelluksille. SQL-injektion tarkoituksena on syöttää web-sovelluksen käyttämälle tietokantasovellukselle haitallista koodia. Haitallisen koodin tarkoitus on muokata ohjelmoijan tekemää tietokantakyselyä halutulla tavalla. Tämä sarjakuva kertoo hyvin SQL-injektion idean:

![sql-injektio](http://images-cdn.9gag.com/photo/a2mO5dd_700b.jpg)

### Kuinka SQL-injektio estetään?

Parametrisoitujen kyselyjen käyttäminen on paras tapa estää SQL-injektio. Kyselyn turvallisuus perustuu siihen, ettei käyttäjän syötettä käytetä kyselyä valmistellessa. Käyttäjän syöte lisätään kyselyyn vasta siinä vaiheessa, kun tietokantasovellus tietää miltä kysely tulee näyttämään.

Vaikka SQL-injektion estäminen on varsin yksinkertainen toimenpide, se jää silti usein tekemättä. Syynä voi olla ohjelmoijan laiskuus tai asian unohtaminen. Näitä seikkoja varten toteutimme bindaus-metodit. Niillä pyritään saamaan kyselyjen parametrisointi mahdollisimman helpoksi ja nopeaksi toimenpiteeksi. Tavallisesti jokaisen parametrin kiinnittäminen komentoon pitäisi tehdä yksitellen (`cmd.Parameters.AddWithValue(parametri, arvo)` ...), mutta bindaus-metodit mahdollistavat useiden parametrien kiinnittämisen kerralla suoraan kyselyn yhteydessä. Bindaus voidaan tehdä kolmella eri tavalla, jotka esiteltiin aiemmin.
<a name="syotteet">
### Käyttäjän syötteiden tarkistus
</a>
Kaikkiin käyttäjän antamiin syötteisiin tulee suhtautua sillä varauksella, että se voi sisältää haitallista materiaalia. Käyttäjän syötteiden validoinnin ideana on tarkistaa, että käyttäjän antama syöte vastaa sovelluksen odottamaa syötettä.

Syötteiden oikeellisuutta tutkiessa kannattaa hyödyntää ns. whitelist-menetelmää. Tämän menetelmän perusajatuksena on se, että kaikki syötteessä olevat merkit ovat kiellettyjä, poislukien erikseen sallitut merkit. Syötteen rajaus riippuu täysin kontekstista, mutta rajaus on syytä tehdä aina niin tarkasti kuin mahdollista. Pohjaan on tehty esimerkkinä yleisiä syötteiden rajauksia käyttäen säännöllisiä lausekkeita (regex):

```
    // Allow only characters a-z, A-Z, 0-9. Username cannot start with numbers. Length min 1, max 6.
    protected string tunnusRegex = @"^[a-zA-Z][a-zA-Z0-9]{1,6}$";

    // Allow only characters a-z, A-Z, - and space
    protected string nimiRegex = @"^[a-zA-Z- ]+$";

    // Allow only characters a-z, A-Z, 0-9, - and space
    protected string osoiteRegex = @"^[a-zA-Z0-9- ]+$";

    // Allow only numbers and spaces
    protected string puhnroRegex = @"^[0-9 ]+$";

    // Valid email addresses
    protected string emailRegex = @"^[_a-z0-9-]+(.[a-z0-9-]+)@[a-z0-9-]+(.[a-z0-9-]+)*(.[a-z]{2,4})$";


    // ** UPDATE **
    public bool UpdatePerson(string tunnus, string snimi, string enimi, string osoite, string puhnro, string email)
    {
        if (Regex.IsMatch(tunnus, tunnusRegex) && Regex.IsMatch(snimi, nimiRegex) && Regex.IsMatch(enimi, nimiRegex) &&
            Regex.IsMatch(osoite, osoiteRegex) && Regex.IsMatch(puhnro, puhnroRegex) && Regex.IsMatch(email, emailRegex)) {
            try
            {
                // Give parameters straight to Query-method and update database
                int i = db.nQuery("UPDATE henkilot SET sukunimi=@snimi, etunimi=@enimi, osoite=@osoite, puhnro=@puhnro, email=@email WHERE tunnus=@tunnus",
                new string[] { "@tunnus", tunnus, "@snimi", snimi, "@enimi", enimi, "@osoite", osoite, "@puhnro", puhnro, "@email", email });
                if (i > 0) return true;
            }
            catch (Exception)
            {
            }
        }
        return false;
    }
```

Esim. UI-kerroksesta kutsutaan BL-kerroksen metodia _UpdatePerson_, jolle annetaan parametreinä käyttäjän syöttämät tiedot. Ennen kuin BL-kerros kutsuu DB-kerrosta kyselyn tekemiseen, tarkistetaan jokainen annettu syöte _Regex.IsMatch_ metodilla. Se vertaa annettuja syötteitä ohjelmoijan määrittelemiin säännöllisiin lausekkeisiin, ja lopettaa suorittamisen heti, jos syöte ei vastaa sitä mitä odotetaan.

Syötteitä validoidessa on muistettava se tärkeä seikka, ettei selainpuolella tehty validointi ole koskaan riittävä tietoturvan kannalta. Selainpuolen validoinnin saa helposti pois päältä, ja jos palvelinpuolen validointi on heikko, on sovellus täysin avoin hyökkäyksille.
<a name="virheet">
### Ohjelman virheilmoitukset
</a>
Kun ohjelma näyttää virheilmoituksen, se ei saa kertoa sellaista tietoa, mitä hyökkääjä voi käyttää hyväkseen. Esimerkiksi jos ohjelmassa tietokantaan kirjautuminen epäonnistuu, ei näytetä virheilmoitusta, jossa näytetään käyttäjätunnus jolla kantaan yritetään kirjautua.

Pohjassa on otettu ohjelman virheilmoitukset pois päältä, ja virheen tapahtuessa käyttäjä ohjataan jollekkin sivulle, jossa näytetään käyttäjälle asianmukainen ilmoitus. ASP.NETissä tämä tehdään Web.config määrittelyillä:

```
    <customErrors mode="On" defaultRedirect="AppErrors.aspx">
      <error statusCode="404" redirect="NoSuchPage.aspx"/>
      <error statusCode="403" redirect="NoAccessAllowed.aspx"/>
    </customErrors>
```

<a name="auth">
### Autentikointi ja autorisointi
</a>
Tietoturvallisessa sovelluksessa täytyy erotella oikeat ja väärät käyttäjät. Tätä kutsutaan autentikoinniksi ja sen tarkoitus on tunnistaa käyttäjä. Autentikointia seuraa yleensä autorisointi, joka tarkoittaa käyttäjän rajoittamista sovelluksessa.

Pohjassa autentikointi ja authorisointi tarkistetaan kantaa vasten, mihin käyttäjätunnukset, salasanat hashattuna ja suolat on tallennettu. Tämä tapahtuu metodilla _ValidateUser_:

```
protected bool ValidateUser(string username, string password)
    {
        string usernameRegex = @"^[a-zA-Z][a-zA-Z0-9]{1,6}$";
        if (!Regex.IsMatch(username, usernameRegex)) return false;

        DataTable dt = new DataTable();
        string checkSALT = "";
        string checkPW = "";
        try
        {
            // Fast and secure queries to db!
            dt = db.Query("SELECT password, salt FROM henkilot WHERE tunnus=@username", new string[] { "@username", username });
            checkPW = Convert.ToString(dt.Rows[0]["password"]);
            checkSALT = Convert.ToString(dt.Rows[0]["salt"]);
        }
        catch (Exception ex)
        {
            throw;
        }

        // Generates check pattern from user inputs to check if hash matches one in db
        string pw = username + checkSALT + password;
        byte[] pw_bytes = ASCIIEncoding.ASCII.GetBytes(pw);
        SHA512Managed sha512 = new SHA512Managed();
        var hashed_byte_array = sha512.ComputeHash(pw_bytes);

        if (Convert.ToBase64String(hashed_byte_array) == checkPW)
        {
            Session["LoggedUser"] = username; // Save logged user to session
            return true;
        }
        return false;
    }
```

Autentikointi tehdään ASP.NETin Forms-menetelmällä. Authorisointi tehdään rajoittamalla kirjautumaton käyttäjä vain sivuille Login ja Register. Nämä määritellään Web.Configiin:

```
<!-- Authentication settings -->
    <authentication mode="Forms">
      <forms loginUrl="Login.aspx"
             protection="All"
             timeout="30"
             name=".ASPXAUTH"
             path="/"
             requireSSL="false"
             slidingExpiration="true"
             defaultUrl="Index.aspx"
             cookieless="UseDeviceProfile"
             enableCrossAppRedirects="false" />
    </authentication>
    <!-- Deny access to all pages for non-authenticated users -->
    <authorization>
      <deny users="?"/>
    </authorization>
  </system.web>
  <!-- Allow access to the following pages for non-authenticated users -->
  <location path="Login.aspx">
    <system.web>
      <authorization>
        <allow users="*"/>
      </authorization>
    </system.web>
  </location>
  <location path="Register.aspx">
    <system.web>
      <authorization>
        <allow users="*"/>
      </authorization>
    </system.web>
  </location>
  <!-- END of allowed pages for non-authenticated users -->
```

<a name="hash">
### Arkaluontoisen datan salaus
</a>

Mikäli tietokanta sisältää arkaluontoista dataa kuten salasanoja, ne tulee tallentaa hashattuna eli tiivisteinä.
Jos arkaluontoinen data koskaan päätyy vääriin käsiin, on sen hyödyntäminen huomattavasti vaikeampaa, kun kyseinen data ei ole tallennettuna selkokielisenä. 

Pelkkä tiiviste ei takaa riittävää suojaa, sillä on olemassa valmiiksi laskettuja taulukoita (reverse lookup table, rainbow table) joista löytyy kaikkien yleisimpien salasanojen tiivisteet. Käyttämällä suolaa voidaan suojautua taulukoinnilta. Suola on satunnainen merkkijono, joka tekee taulukoinnista mahdottoman, koska jokainen lisäbitti tuplaa vaaditun hakutaulukon koon. Suolat korjaavat samalla toisen ongelman: sama salasana ei enää tuota samaa tiivistettä, joten pelkästään tietokantaa tarkastelemalla ei pysty sanomaan kenellä kahdella käyttäjällä on sama salasana.

Pohjassa salasanojen hashaus (SHA512) ja suolaus tehdään rekisteröinnin yhteydessä metodissa _AddUserToDB_:
```
    protected bool AddUserToDB(string username, string password)
    {
        // Hash password and salt it
        string salt = pwMixer.CreateSalt();
        string pw = username + salt + password;
        byte[] pw_bytes = ASCIIEncoding.ASCII.GetBytes(pw);
        SHA512Managed sha512 = new SHA512Managed();
        var hashed_byte_array = sha512.ComputeHash(pw_bytes);
        string hashedPassword = Convert.ToBase64String(hashed_byte_array);

        try
        {
            // Add new user to DB
            int rows = db.nQuery("INSERT INTO henkilot(tunnus, password, salt) values(@username,@hashedPassword,@salt)", 
                                new string[] { "@username", username, "@hashedPassword", hashedPassword, "@salt", salt});
            if (rows > 0)
                return true; // Added successfully
        }
        catch (Exception)
        {
            throw;
        }
        return false;
    }
```

Suolan luonti:

```
    public static string CreateSalt()
    {
        Random rand = new Random();
        int random_number = rand.Next(0, 100);
        var rng = new System.Security.Cryptography.RNGCryptoServiceProvider();
        var buff = new byte[random_number];
        rng.GetBytes(buff);
        return Convert.ToBase64String(buff);
    }

```

### Keskeiset koodi tiedostot

* [Database.cs](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/App_Code/Database.cs)
  * Tietokannan käsittely tietoturvallisesti, nopeasti ja kannan rakenteesta riippumatta
* [Index.aspx.cs](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/Index.aspx.cs)
  * Esimerkit syötteiden tarkistuksesta regexillä, READ / UPDATE / DELETE esimerkit
* [Login.aspx.cs](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/Login.aspx.cs)
  * Käyttäjän validointi kantaa vasten
* [Register.aspx.cs](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/Register.aspx.cs)
  * Salasanan hashaus, suolaus, INSERT esimerkki
* [pwMixer.cs](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/App_Code/pwMixer.cs)
  * Suolan luonti
* [Web.config](https://github.com/vuoale/MySQL.NET/blob/master/MySQL.NET/Web.config)
  * Virheilmoitukset, autentikointi, autorisointi

### Lähteet

* Stackoverflow
* [How To: Protect From SQL Injection in ASP.NET](https://msdn.microsoft.com/en-us/library/ff648339.aspx)
* [How To: Use Regular Expressions to Constrain Input in ASP.NET](https://msdn.microsoft.com/en-us/library/ff650303.aspx)
* [How To: Display Safe Error Messages](https://msdn.microsoft.com/en-us/library/994a1482.aspx)
* [How To: Implement Forms-Based Authentication](https://support.microsoft.com/en-us/kb/308157)
* [Web-kehitys ja tietoturva](http://www.theseus.fi/bitstream/handle/10024/67159/Nykanen_Risto.pdf?sequence=2)
* [Implementing Application Security](https://www.k-state.edu/its/security/training/mstraining/application.security.pdf)
* [Authentication and Authorization](https://developer.apple.com/library/content/documentation/Security/Conceptual/Security_Overview/AuthenticationAndAuthorization/AuthenticationAndAuthorization.html)
* [Salasanat talteen turvallisesti](https://www.sofokus.com/blogi/salasanat-talteen-turvallisesti/)

