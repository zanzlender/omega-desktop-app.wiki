U ovome dokumentu nalazi se opis budućeg sustava **OmegaBook** za internu uporabu poduzeća _Omega Software d.o.o._

# Sadržaj

- [1. Uvod](#1-uvod)

  - [1.1 Korisnički zahtjevi](#11-korisnički-zahtjevi)
  - [1.2 Arhitektura zahtjeva](#12-arhitektura-sustava)
  - [1.3 Svrha](#13-svrha)
  - [1.4 Namijenjeni čitatelji](#14-namijenjeni-čitatelji)
  - [1.5 Pregled specifikacija](#15-pregled-specifikacija)

- [2. Opis sustava](#2-opis-sustava)

  - [2.1 Definicija sustava](#21-definicija-sustava)
  - [2.2 Vrste uloga korisnika](#22-vrste-uloga-korisnika)
  - [2.3 Ciljevi](#23-ciljevi)
  - [2.4 Primjena](#24-primjena)

- [3. Funkcionalni i nefunkcionlani zahtjevi](#3-funkcionalni-i-nefunkcionalni-zahtjevi)

  - [3.1 Zajedničke funkcionalnosti](#31-zajedničke-funkcionalnosti)
    - [3.1.1 Prijava u aplikaciju](#311-prijava-u-aplikaciju)
  - [3.2 Uloga administrator](#32-uloga-administrator)
    - [3.2.1 Administriranje korisnika](#321-administriranje-korisnika)
  - [3.3 Uloga korisnik (zaposlenik)](#33-uloga-korisnik-zaposlenik)

- [4. Podatkovni zahtjevi](#4-podatkovni-zahtjevi)

  - [4.1 Ulazni i izlazni skup podataka](#41-ulazni-i-izlazni-skup-podataka)
    - [4.1.1 Ulazni skupo podataka sustava](#411-ulazni-skup-podataka-sustava)
      - [4.1.1.1 Registracija](#4111-registracija)
      - [4.1.1.2 Prijava](#4112-prijava)
  - [4.2 ERA model podataka](#42-era-model-podataka)
    - [4.2.1 Opis entiteta ERA modela podataka](#421-opis-entiteta-era-modela-podataka)
      - [4.2.1.1 Korisnik](#4211-korisnik)
      - [4.2.1.2 Uloga](#4212-uloga)
      - [4.2.1.3 Korisnicki_racun](#4213-korisnicki_racun)
      - [4.2.1.4 Odjel](#4214-odjel)
      - [4.2.1.5 Radno_mjesto](#4215-radno_mjesto)

- [5. Dodaci](#5-dodaci)
  - [5.1 Prijava](#51-prijava)
  - [5.2 Administracija korisnika](#52-administracija-korisnika)

# 1. Uvod

Cilj ovog projekta je izraditi internu aplikaciju za zaposlenike tvrtke Omega Software koja će pomoći zaposlenicima u snalaženju u tvrtci i informiranju te provedbi administrativnih radnji koje moraju obavljati u svom svakodnevnom radu. Ovakvim softverom moguće je pojednostavniti i ubrzati komunikaciju među zaposlenicima i razmjenu poslovnih dokumenata i materijala što je nužno za uspješan tijek rada. Dakle, svrha aplikacije je poboljšati radni proces te smanjiti vrijeme potrebno za obavljanje pojedinih aktivnosti, uglavnom administrativnih.

## 1.1 Korisnički zahtjevi

Djelatnicima tvrtke Omega Software ovom se aplikacijom omogućuje lakše snalaženje u tvrtci i informiranju, provedbi administrativnih radnji kao npr. informacije i obavijesti, zahtjevi za putnim nalozima, zahtjevi za rezervacijom službenih vozila, zahtjevi za godišnjim odmorima, prijava inovacija, prijava poteškoća u radu, upute za rad, prijedlog kolega za rad u Omegi, tržnica, dolasci i odlasci zaposlenica. Kroz navedenu aplikaciju mogle bi se dobiti upute u snalaženju u radnim prostorima tvrtke te drugim obvezama i aktivnostima zaposlenika vezanim za rad tvrtke (dobrovoljno darivanje krvi, tečajevi plesa, naručivanje kave, parkingu itd.).

Cjelokupna aplikacija sastojat će se od više modula te stoga više timova radi na projektu, odnosno svaki tim radi na svojem modulu te će se u konačnici sva rješenja spojiti u jedno funkcionalno zajedničko rješenje.

Administracijski i korisnički dijelovi aplikacije imaju sljedeće module:

- Tim 1: Prijava i ulaz u aplikaciju (ovisno o ulozi) i spajanje rješenja svih timova u jedinstveno rješenje
- Tim 1: Administriranje korisnika
- Tim 2: Novosti i obavijesti
- Tim 2: Prijava inovacija (korisnik) i upravljanje inovacijama (admin)
- Tim 3: Prijava poteškoća u radu pomoću chat-boota i upravljanje poteškoćama (admin)
- Tim 4: Upute za rad u poduzeću i kreiranje uputa (admin)
- Tim 4: Predloži kolegu za Omegu i upravljanje prijedlozima (admin)
- Tim 5: Tržnica (obični korisnici)
- Tim 5: Razvoj zaposlenika (admin)

## 1.2 Arhitektura sustava

Arhitektura ovog informacijskog sustava sastoji se od administratorske i korisničke desktop aplikacije te baze podataka koja pohranjuje sve podatke sustava, što je prikazano na slici 1.

[![Arhitektura sustava](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Arhitektura.png)](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Arhitektura.png)

_Slika 1. Arhitektura sustava OmegaBook_

## 1.3 Svrha

Ovaj dokument predstavlja specifikaciju korisničkih zahtjeva interne aplikacije za korisnike zaposlenike tvrtke Omega Software koja će pomoći zaposlenicima u lakšem snalaženju na radnom mjestu i u tvrtci te lakšem obavljanju svakodnevnih administracijskih radnji te međusobne komunikacije među zaposlenicima. Cilj dokumenta je upoznati korisnike odnosno čitatelje s definicijom, primjenom, ograničenjima, ciljevima i zahtjevima aplikacije.

## 1.4 Namijenjeni čitatelji

Ovaj dokument namijenjen je sljedećim grupama čitatelja:

- Zaposlenici tvrtke Omega Software d.o.o., odnosno sami korisnici aplikacije
- Nastavnici kolegija Programsko Inženjerstvo Fakulteta organizacije i informatike u Varaždinu
- Studenti kolegija Programsko inženjerstvo Fakulteta organizacije i informatike u Varaždinu
- Studenti Fakulteta koji sudjeluju u izradi programskog proizvoda i dokumentacije
- Mentor na projektu: Doc. dr. sc. Zlatko Stapić

## 1.5 Pregled specifikacija

Sadržaj ovog dokumenta organiziran je u sljedeća poglavlja:

- Uvod – uvodi čitatelja u opis i sadržaj ovog dokumenta
- Opis sustava – čitatelju predstavlja sustav kroz njegovu definiciju, definiciju vrsta uloga korisnika sustava, ciljeve i primjenu
- Funkcionalni i nefunkcionalni zahtjevi – specificira popis i definiciju funkcijskih i nefunkcijskih zahtjeva kupaca
- Podatkovni zahtjevi – specificira podatkovne zahtjeve sustava putem ERA modela podataka i njegovog opisa
- Dodaci – priloženi dokumenti kao dodatan izvor informacija za specifikaciju korisničkih zahtjeva

# 2. Opis sustava

Ovo poglavlje predstavlja definiciju sustava i vrsta uloga korisnika sustava, ciljeve i primjenu desktop aplikacije te sučelja pomoću kojih sustav komunicira sa svojom okolinom.

## 2.1 Definicija sustava

Ova aplikacija je informacijski sustav za tvrtku Omega Software koja će zaposlenicima olakšati administrativne poslove i komunikaciju u tvrtci putem stolne aplikacije s dvije vrste uloga: administrator i korisnik (zaposlenik).

## 2.2 Vrste uloga korisnika sustava

Sustav će koristiti dvije vrste korisnika podijeljene prema ulogama Korisnik i Administrator:

**Uloga Korisnik**

- Korisnik zaposlenik se prijavljuje u sustav pomoću „login“ sučelja te ga sustav sam prepoznaje kao pripadnika određenog odjela i radnog mjesta te ga ulogira prema danim postavkama za taj odjel i radno mjesto

**Uloga Administrator**

- Administrator se prijavljuje na istom „login“ sučelju kao i korisnik zaposlenik te ga sustav prepoznaje kao administratora te ga ulogira u sustav gdje on ima pripadajuće ovlasti u vezi uređivanja i upravljanja aplikacijom i bazom korisnika

## 2.3 Ciljevi

Ciljevi sustava su sljedeći:

- Omogućiti tvrtci Omega Software prijavu u aplikaciju te korištenje usluga koje aplikacija nudi u skladu s ulogom koju korisnik sustava ili administrator ima.
- Omogućiti korisnicima dostupnost informacija i funkcionalnosti koje aplikacija nudi, a nužni su za obavljanje rada zaposlenika.
- Omogućiti administratoru upravljanje aplikacijom te unos novih korisnika ili brisanje/uređivanje postojećih.

## 2.4 Primjena

Primjena sustava proizlazi iz njegovih ciljeva. Korisnici će se prijaviti u sustav pomoću „login“ sučelja te će ih sustav prepoznati kao korisnika zaposlenika i ulogirati ih u sustav prema danim postavkama predviđenim za njihovu ulogu. Administrator aplikacije prijavljivat će se u sustav preko istog sučelja kao i korisnici zaposlenici te će ga sustav sam prepoznati kao administratora te ulogirati u aplikaciju s danim postavkama predviđenim za njegovu ulogu. Isto tako, administrator će imati mogućnost upravljanja aplikacijom odnosno upravljanja bazom korisnika te mogućnost dodavanja novih korisnika i uređivanja/brisanje postojećih korisnika.

# 3. Funkcionalni i nefunkcionalni zahtjevi

U ovom su poglavlju definirani i opisani funkcionalni i nefunkcionalni zahtjevi sustava. Funkcionalni zahtjevi, odnosno funkcionalnosti sustava su podijeljeni u tri skupine – zajedničke funkcionalnosti te funkcionalnosti prema dvjema vrstama uloga korisnika sustava.

## 3.1 Zajedničke funkcionalnosti

Funkcionalnost opisana u ovom podpoglavlju odnosi se na obje vrste uloga (korisnik i administrator).

### 3.1.1 Prijava u aplikaciju

Funkcionalnost prijave služi za autentifikaciju korisnika aplikacije. Mogući rezultati ove funkcionalnosti su ili uspješna prijava ili promjena korisničkih podataka korisniku koji je zaboravio svoju kombinaciju korisničkog imena i lozinke. Nakon uspješne prijave sustav prepoznaje radi li se o korisniku zaposleniku ili administratoru te ga ulogira u sustav u skladu s ulogom.

## 3.2 Uloga administrator

U ovom su podpoglavlju opisani funkcionalni i nefunkcionalni zahtjevi karakteristični za vrstu uloge u sustavu Administrator.

### 3.2.1 Administriranje korisnika

Administrator dakle ima mogućnost manevriranja korisnicima u bazi podataka, odnosno omogućeno mu je dodavanje novih korisnika (svih podataka koji su navedeni u ERA dijagramu za bilo kojeg korisnika) te generiranje njihovih podataka za prijavu (korisničko ime i lozinka). Isto tako, administrator ima mogućnost mijenjanja podataka za svakog korisnika koji se nalaze u sustavu (npr. promjena lozinke ili kontakta korisnika). Administrator ima i mogućnost brisanja korisnika iz baze (ako dođe do otpuštanja zaposlenika).

## 3.3 Uloga korisnik (zaposlenik)

U ovom su podpoglavlju opisani funkcionalni i nefunkcionalni zahtjevi karakteristični za vrstu uloge u sustavu Korisnik (Zaposlenik).

# 4. Podatkovni zahtjevi

U ovom su poglavlju definirani i opisani ulazni i izlazni podaci sustava te ERA model podataka sustava.

## 4.1 Ulazni i izlazni skup podataka

Ulazni i izlazni skupovi podataka predstavljaju podatke koje sustav razmjenjuje s okolinom pomoću svojih sučelja. Ovdje će biti predstavljeni konkretni skupovi podataka koje sustav razmjenjuje pomoću tih sučelja. Ulazni i izlazni skupovi podataka podijeljeni su prema funkcionalnostima sustava opisanima u poglavlju 3.

### 4.1.1 Ulazni skup podataka sustava

#### 4.1.1.1 Registracija

Registraciju korisnika sustava obavlja administrator.

| Naziv                  | Opis                                                                | Izvor                    | Odredište             | Domena                    | Mjerna jedinica | Završna poruka                        |
| ---------------------- | ------------------------------------------------------------------- | ------------------------ | --------------------- | ------------------------- | --------------- | ------------------------------------- |
| Podaci za registraciju | Ime, Prezime, OIB, Adresa, E-mail, Kontakt, Korisničko ime, Lozinka | Standardni ulaz podataka | Forma za registraciju | Svi alfanumerički znakovi | Broj znakova    | Povratna poruka o ishodu registracije |

Format podataka:

- **Ime** → do 20 abecednih znakova
- **Prezime** → do 30 abecednih znakova
- **OIB** → točno 12 brojevnih znakova
- **Adresa** → do 50 alfanumeričkih znakova
- **E-mail** → uobičajenog formata e-maila
- **Kontakt** → do 13 brojevnih znakova
- **Korisničko ime** → najviše 12, a najmanje 2 znaka
- **Lozinka** → najmanje 6 znakova od kojih 2 znaka moraju biti brojevni

#### 4.1.1.2 Prijava

| Naziv                  | Opis                    | Izvor                     | Odredište        | Domena                    | Mjerna jedinica | Završna poruka                   |
| ---------------------- | ----------------------- | ------------------------- | ---------------- | ------------------------- | --------------- | -------------------------------- |
| Podaci za registraciju | Korisničko ime, Lozinka | Standardni ulaz korisnika | Forma za prijavu | Svi alfanumerički znakovi | Broj znakova    | Povratna poruka o ishodu prijave |

Svi podaci su analogni podacima unesenim prilikom registracije.

## 4.2 ERA model podataka

Pri izradi ERA modela, naveli smo ključni entitet: korisnik. Njemu se pridodaju entiteti: uloga, korisnički račun, radno mjesto i odjel. Prikaz ERA dijagrama nalazi se na slici ispod, a njegovo objašnjenje slijedi u nastavku.

[![ERA dijagram moedla podataka](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/ERA%20model.png)](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/ERA%20model.png)
_Slika 2 - ERA dijagram modela podataka_

### 4.2.1 Opis entiteta ERA modela podataka

Kod opisa pojedinog entiteta opisani su samo najznačajniji atributi tablica.

#### 4.2.1.1 Korisnik

| Atribut        | Objašnjenje                                                                                                                                                |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id_korisnika   | Jedinstveni identifikacijski broj korisnika sustava                                                                                                        |
| uloga          | Vrsta uloge korisnika: korisnik može imati ulogu **korisnika zaposlenika** ili **administratora**. _„uloga“_ jest vanjski ključ na istoimenu tablicu Uloga |
| korisnicko_ime | Korisničko ime korisnika kojim će se prijavljivati u sustav. _„korisnicko_ime“_ jest vanjski ključ za istoimenu tablicu Korisnički račun                   |
| odjel          | Pripadajući odjel u kojem je zaposlen zaposlenik. _„odjel“_ jest vanjski ključ za istoimenu tablicu Odjel                                                  |
| radno_mjesto   | Pripadajuće radno mjesto na kojem je zaposlen zaposlenik. _„radno_mjesto“_ jest valjnski ključ za istoimenu tablicu                                        |

#### 4.2.1.2 Uloga

U sustavu postoje dvije uloge: **administrator** i **korisnik zaposlenik**.

| Atribut     | Objašnjenje                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| id_uloge    | Jedinstveni broj uloge, primarni je ključ koji se veže na vanjski ključ _„uloga“_ u tablici Korisnik |
| naziv_uloge | Naziv uloge                                                                                          |
| opis_uloge  | Opis uloge u kojem je objašnjeno koja ograničenja i koje mogućnosti uloga ima                        |

#### 4.2.1.3 Korisnicki_racun

| Atribut   | Objašnjenje                                                                                                                 |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| id_racuna | Jedinstveni ključ korisničkog računa, primarni je ključ koji se veže na vanjski ključ _„korisnicko_ime“_ u tablici Korisnik |
| lozinka   | Jedinstvena tajna lozinka za korisnički račun korisnika kojim se korisnik prijavljuje u sustav                              |

#### 4.2.1.4 Odjel

| Atribut      | Objašnjenje                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| id_odjela    | Jedinstveni identifikacijski broj odjela, primarni je ključ koji se veže na vanjski ključ _„odjel“_ u tablici Odjel |
| naziv_odjela | Naziv odjela                                                                                                        |

#### 4.2.1.5 Radno_mjesto

| Atribut             | Objašnjenje                                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| id_radnog_mjesta    | Jedinstveni identifikacijski broj radnog mjesta, primarni je ključ koji se veže na vanjski ključ _„radno_mjesto“_ u tablici Korisnik |
| naziv_radnog_mjesta | Naziv radnog mjesta                                                                                                                  |
| opis_radnog_mjesta  | Kratak opis radnog mjesta, zaduženja i obveze radnika                                                                                |

# 5. Dodaci

U ovom se poglavlju nalaze dodaci koji su poslužili kao dodatan izvor informacija potrebnih za izradu ovog dokumenta.

## 5.1 Prijava

[![Početni zaslon – prijava korisnika](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Login%20zaslon.png)](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Login%20zaslon.png)

_Slika 3 - Početni zaslon - Prijava korisnika_

Prvi zaslon nakon pokretanja aplikacije s kojim se korisnik susretne jest zaslon za prijavu. Ovdje se korisnik prijavljuje unosom svojih podataka odnosno podataka korisničkog računa – korisničkim imenom i tajnom lozinkom. U slučaju da korisnik ipak želi zatvoriti aplikaciju, može to učiniti klikom na „Exit“. Nakon što upiše ispravne podatke, otvara mu se novi zaslon odnosno početna stranica prikazana na Slici 3 koja se nalazi ispod ovog teksta. Ovisno o ulozi na računu preko kojeg se korisnik prijavio, na novom zaslonu, kao i na ostalima, vidjet će drugačije opcije i podatke.

[![Početna stranica aplikacije nakon prijave korisnika u sustav](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Po%C4%8Detni%20zaslon.png)](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Po%C4%8Detni%20zaslon.png)

_Slika 4 - Početna stranica aplikacije nakon prijave korisnika u sustav_

## 5.2 Administriranje korisnika

[![Baza zaposlenika iz pogleda uloge Administrator](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Admin%20view%20-%20svi.png)](https://github.com/zanzlender/omega-desktop-app/blob/master/Documentation/Admin%20view%20-%20svi.png)

_Slika 5 – Baza zaposlenika iz pogleda uloge Administrator_

Na slici 4 vidimo pogled iz uloge Administrator gdje administrator vidi popis svih zaposlenika i njihovih podataka iz baze podataka. Kako administrator ima mogućnost dodavanja, brisanja i uređivanja zaposlenika odnosno podataka o zaposlenicima, na sljedećoj slici vidimo zaslon na kojem administrator može dodati zaposlenika u bazu.

[![Zaslon administratora za dodavanje ili brisanje zaposlenika iz sustava](https://github.com/zanzlender/omega-desktop-app/blob/main/Documentation/Admin%20view%20-%20svi.png?raw=true)](https://github.com/zanzlender/omega-desktop-app/blob/main/Documentation/Admin%20view%20-%20svi.png?raw=true)

_Slika 6 – Zaslon administratora za dodavanje ili brisanje zaposlenika iz sustava_
