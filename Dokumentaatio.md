## MySQL.NET

Tarkoituksena oli tehdä pohja MySQL-tietokannan käsittelylle, jossa tietoturvallisuudesta on huolehdittu. Pohja on tietokannan rakenteesta riippumaton ja sitä voidaan käyttää kaikissa .NET-ympäristöissä (ASP, WPF jne), joissa voidaan käyttää CSharppia.

Pohjan käyttö mahdollistaa sen, että voidaan alkaa heti tekemään sovelluksen toiminnallisuutta eli kyseiselle sovellukselle ominaisia kyselyjä kantaan. Esimerkiksi ei tarvitse alkaa joka kerta miettimään alusta, kuinka SqlCommandilla muodostetaan kysely ja liitetään siihen parametrit SQL-injektion estämiseksi, vaan tämä hoituu yhdellä metodi kutsulla.

Pohjan käyttöönotto:

1. Laitetaan config-tiedostoon (Web.config, App.config) connection string nimeltä "ConnectionString", jossa kerrotaan oman kannan tiedot.
2. Liitetään Database.cs -luokka omaan projektiin ja luodaan db-olio.
3. Voidaan alkaa kirjoittamaan sovelluksessa tarvittavia kyselyjä kantaan seuraavilla tavoilla:

**Kannasta taulun kaiken sisällön hakeminen DataTableen:**

`DataTable dt = db.Table("henkilot");`

**Kannasta taulun tietyn sisällön hakeminen DataTableen:**

`DataTable dt = db.Query("SELECT etunimi, sukunimi FROM henkilot")`

**NonQueryt (UPDATE, INSERT, DELETE):**

`int affectedRows = db.nQuery("INSERT INTO henkilot...")`

**Parametrien kiinnitys kyselyyn**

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