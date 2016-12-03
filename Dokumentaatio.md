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