# Moi, olen Harri Savolainen, nimimerkkinä harheisa

Kaikenlaisesta ohjelmistokehityksestä ja käytännönläheisestä koodaamisesta kiinnostunut kehittäjä. Rakennan tarkoituksenmukaisia ohjelmia yksinkertaisuutta ja toimivuutta tavoitellen.

## Teknologiat ja työkalut
* **Ohjelmointikielet:** Python, Java, JavaScript, Bash
* **Web-kehitys:** HTML5, CSS3, Flask, Fetch API, React, Bootstrap
* **Palvelimet ja järjestelmät:** Linux (Arch Linux), Nginx, Gunicorn, Systemd, nftables
* **Työkalut:** Git, GitHub, Maven, IntelliJ IDEA, VS Code

---

## Esittelyssä olevat projektit


### [BookSuggestions](https://github.com/harheisa/booksuggestions-webproject)
Avoimen rajapinnan palvelu, jonka kautta voi etsiä kirjoja, tarkastella kategorioiden suosituimpia kirjoja, luoda lukulistoja ja antaa omia arvosanoja kirjoille.
* **Teknologiat:** React & Vite, React Router, Bootstrap & React Bootstrap, React Icons, Open Library API
* **Kohokohdat:** Kevyt ja yksinkertainen verkkotyökalu kirjojen etsimiseen ja listojen ylläpitoon sekä arvostelujen mahdollistamiseen.

### [Elokuvapalveluiden hintalaskuri](https://github.com/harheisa/elokuvapalveluiden_hintalaskuri)
Arch Linux -ympäristöön rakennettu täyden palvelun verkkosovellus, joka vertailee suoratoistopalveluiden kuukausihintoja ja vuokravaihtoehtoja.
* **Teknologiat:** Python (Flask), Gunicorn, Nginx, Systemd, nftables, HTML/CSS/JS
* **Kohokohdat:** Sisältää automatisoidun Bash-asennusskriptin, käänteisvälityspalvelimen ja palomuurimääritykset.

### [Hi-Lo Card Guessing Game](https://github.com/harheisa/Hi-Lo_guessing_game)
Työpöytäkäyttöön toteutettu korttipeli, jossa pelaaja arvaa seuraavan kortin arvon ja kerää peräkkäisten oikeiden arvausten ennätysputkia.
* **Teknologiat:** Java, Maven, Swing/GUI, tiedostopohjainen ennätystallennus
* **Kohokohdat:** Selkeä olio-ohjelmointirakenne ja paikallinen ennätysten hallinta.

### [Matopeli (Snake Game)](https://github.com/harheisa/snake_with_AI_help)
Verkkoselaimessa toimiva klassinen matopeli. Tehty VS Coden Copilot-avustimen avulla.
* **Teknologiat:** HTML5, CSS3, JavaScript
* **Kohokohdat:** Kevyt selainpohjainen toteutus ja selkeä pelilogiikka.

### [Order to Ledger](https://github.com/harheisa/orderToLedger_proc)
ASP.NET Core (.NET 10)- ja PostgreSQL-pohjainen palvelu, joka muuntaa maksettujen tilausten webhook-ilmoitukset kirjanpitotositteiksi ilman tuplakirjauksia tai tilausten katoamista, vaikka kirjanpitojärjestelmä olisi poissa käytöstä.
* **Teknologiat:** C#, .NET 10, ASP.NET Core, EF Core, PostgreSQL, xUnit
* **Kohokohdat:** Muuntaa maksettujen tilausten webhookit kirjanpitotositteiksi: HMAC-tarkistus, tietokantatason idempotenssi, FOR UPDATE SKIP LOCKED -uudelleenyritykset ja virhejonon uudelleenajo.

### [TrainArrivalTracker](https://github.com/harheisa/asema_prokkis)
Reaaliaikainen Python-web-sovellus, joka seuraa valitun suomalaisen rautatieaseman (oletuksena Kuopio) saapuvia matkustajajunia hyödyntäen Fintrafficin avointa Digitraffic-rajapintaa.
* **Teknologiat:** Python 3.11+, Pydantic v2, httpx, Streamlit, Pandas, Pytest, Ruff, GitHub Actions
* **Kohokohdat:** Reaaliaikainen Python-web-sovellus valitun rautatieaseman saapuvien junien ja myöhästymisten seurantaan Digitrafficin avoimen rajapinnan avulla.
