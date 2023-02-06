# Sadržaj
* [1. Uvod](#1-uvod)
  * [1.1 Svrha](#11-svrha)
  * [1.2 Opseg](#12-opseg)
  * [1.3 Namijenjeni čitatelji](#13-namijenjeni-čitatelji)
  * [1.4 Pojmovnik](#14-pojmovnik)

* [2. Arhitektura](#2-arhitektura)
  * [2.1 Komponente i grafička rješenja](#21-komponente-i-grafička-rješenja)
    * [2.1.1 Komponente](#211-komponente)
    * [2.1.2 Sučelja](#212-sučelja)
  * [2.2 Arhitektura sustava](#22-arhitektura-sustava)

* [3. Baza podataka](#3-baza-podataka)

* [4. Funkcionalni i nefunkcionalni zahtjevi](#4-funkcionalni-i-nefunkcionalni-zahtjevi)
  * [4.1 Prijava](#41-prijava)
  * [4.2 Administriranje korisnika](#42-administriranje-korisnika)
    * [4.2.1 Unos korisnika ](#421-unos-korisnika)
    * [4.2.2 Brisanje korisnika i izmjena podataka korisnika](#422-brisanje-i-izmjena-podataka-korisnika)
  * [4.3 Slučajevi korištenja](#43-slučajevi-korištenja)


# 1. Uvod
## 1.1 Svrha
Software design specification radi se u svrhu detaljnog opisivanja arhitekture i dizajna sustava za aplikaciju OmegaBook, internu aplikaciju za potrebe poduzeća Omega Software d.o.o. Ovaj dokument će objasniti i prikazati rješenje za sve korisničke funkcionalne i ne funkcionalne zahtjeve. Također, sadržana je detaljno razrađena komunikacija unutar samog sustava, kako bi se pružio bolji uvid u dizajn samog sustava. Cilj dokumenta je upoznati njegove čitatelje s definicijom, primjenom, ograničenjima, zahtjevima i ciljevima sustava.

## 1.2 Opseg
Software design specification dokument pružiti će uvid u rješenje developera za sve funkcionalne i nefunkcionalne zahtjeve korisnika, kao što je opisano u Software requirements specification (SRS) dokumentu. Opisuje se: okvir sustava, komponente, arhitektura, grafička sučelja, baza podatka i iskorišteni algoritmi; što se postiže uporabom smjernica za dizajn, dijagrama slijeda, use-case dijagrama, dijagrama toka podataka, klasnih dijagrama i modela entiteta.

## 1.3 Namijenjeni čitatelji
Ovaj dokument namijenjen je sljedećim grupama čitatelja:
* Zaposlenici tvrtke Omega Software d.o.o., odnosno sami korisnici aplikacije
* Nastavnici kolegija Programsko Inženjerstvo Fakulteta organizacije i informatike u Varaždinu
* Studenti kolegija Programsko inženjerstvo Fakulteta organizacije i informatike u Varaždinu
* Studenti Fakulteta koji sudjeluju u izradi programskog proizvoda i dokumentacije
* Mentor na projektu: Doc. dr. sc. Zlatko Stapić

## 1.4 Pojmovnik
 Pojam | Objašnjenje 
------ | ---------- 
SRS | Software requirements specification 
SDS | Software design specification 
Dijagram slijeda | Interakcijski dijagram koji prikazuje komunikaciju između različitih procesa 
ERA model (dijagram) | Entity Relationship Attribute model – model entitea-relacije-atributa; Podatkovni model namijenjen opisivanju podataka koji se koriste
Baza podataka | Spremište svih potrebnih podataka spomenutih u ER modelu 


# 2. Arhitektura
## 2.1 Komponente i grafička sučelja

### 2.1.1 Komponente
* **Korisnik**

Korisnička komponenta jedna je od najbitnijih komponenti ovog sustava, kako je ona namijenjena za korištenje zaposlenika unutar tvrtke. Korisnik će moći lakše snalaziti unutar tvrtke, dobivati informacije i obavijesti od nadređenih, pronalaziti dodatne informacije, upute za rad, putne naloge i dr., što će biti objašnjeno naknadno.

* **Administrator**

Glavna uloga administratora je administriranje korisnika, odnosno mogućnost dodavanja novih korisnika, te brisanje ili uređivanje postojećih. Tako će mu se unutar sučelja koje je identično Korisniku, prikazati dodatne opcije za upravljanje bazom podataka korisnika.

* **Autentifikacija**

Komponenta autentifikacije izrazito je bitna za susta, jer će se pomoću nje korisnici moći prijavljivati  u sustav, a ovisno o tipu korisnika (administrator, zaposlenik), biti će proslijeđeni na drugačija sučelja.

### 2.1.2 Sučelja
* **Korisnik**

**- pocetniZaslon:**
Nakon uspješne prijave korisnika se otvara početni zaslon aplikacije **OmegaBook** sa otvorenom prvom funkcionalnošću iz izbornika, odnosno „Novosti i obavijesti“.

* **Administrator**

**- pregledajSveKorisnike:** 
Administrator će pomoću ovog sučelja imati pregled nad svih registriranim korisnicima u poduzeću, te će moći vidjeti sve njihove podatke.

**- dodajKorisnika:**
Kako administrator unosi nove zaposlenike, ovom sučelju nalazi se forma za unos novog zaposlenika.

**- izmijeniKorisnika:**
Ovom sučelju pristupa se preko sučelja pregledajSveKorisnike i otvara dodatne podatke o odabranom korisniku, te mogućnost izmjene, odnosno brisanja, korisnika


* **Autentifikacija**

**- prijaviKorisnika:**
Ovo sučelje će služiti za prijavu korisnika poduzeća u sustav. Ako su podaci ispravno uneseni, odnosno korisnik se nalazi u bazi podataka, proslijediti će ga se na početni zaslon za tu vrstu korisnika (Zaposlenik, Administrator)  


## 2.2 Arhitektura sustava
[![Arhitektura sustava OmegaBook](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Arhitektura.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Arhitektura.png)

*Slika 1. Arhitektura sustava OmegaBook*


Središnji element sustava OmegaBook je stolna aplikacija, preko koje korisnici mogu pristupiti svojim računalima. Analogno, postoji mogućnost prijave na aplikaciju kao Administratora i Zaposlenik. Svi podaci kojima će korisnici imati biti će spremljeni u bazu podataka na serveru unutar poduzeća. Na poziv iz aplikacije poslati će se zahtjev bazi za dohvaćanje tih podataka. A prilikom unosa novog korisnika, od strane administratora, podaci će se poslati u bazu, koja će se ažurirati.


# 3. Baza podataka
Prvi korak u izrađivanju baze podataka jest analiziranje svih korisnika i objekata koji se mogu javljati unutar sustava. Prvenstveno, to su Korisnici koji će činiti zaposlenike unutar poduzeća koji će koristiti ovu aplikaciju. Svaki korisnik određen je šifrom, imenom, prezimenom, OIB-om, adresom, e-mailom i kontakt brojem. Dodatno svaki zaposlenik radi u nekom Odjelu i ima svoje određeno radno mjesto, odnosno poziciju, te ulogu koju poprima. Kako bi se mogli prijaviti u sustav potrebna im je lozinka, koja je zbog sigurnosnih razloga smještena u zasebnu tablicu. Iz navedenog opisa kreirali smo ERA model, koji možete vidjeti na slici 2.

[![ERA model](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/ERA%20model.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/ERA%20model.png)

*Slika 2. ERA model aplikacije OmegaBook*


# 4. Funkcionalni i nefunkcionalni zahtjevi
U ovom poglavlju detaljno će se razjasniti svi funkcionalni i nefunkcionalni zahtjevi od strane poduzeća. Svaki zahtjev biti će opisan i prikazati će se koraci koje je potrebno napraviti kako bi se izvršila ta funkcionalnost te poprati podaci koji se koriste prilikom iste.

## 4.1 Prijava
Obrazac za prijavu pojavljuje se nakon kratkog učitavanja i prikaza zaslona za učitavanje. Korisnik unosi svoje podatke u tekstualne okvire Korisničko ime i Lozinka, te mora kliknuti na gumb **Prijavi se** kako bi se prijavio. Izvršava se provjera podataka u bazi podataka, u slučaju da su podaci pogrešno uneseni ispisuje se poruka „Krivi podaci“ i zahtijeva se ponovni upis, dok se u suprotnom provjerava uloga korisnika. Ovisno o ulozi otvara se početna stranica za Zaposlenika, odnosno Administratora. Navedeni koraci vizualizirani su dijagramom aktivnosti na slici 3. 

[![Dijagram aktivnosti - prijava](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20prijava.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20prijava.jpg)

*Slika 3. Dijagram aktivnosti - prijava*


U programskom rješenju za aktivnost prijave potrebni podaci za prijavu su Korisničko ime i lozinka, kojima se jednoznačno određuje svaki korisnik. Podaci se prosljeđuju u metodu za provjeru podataka, koja pak vraća poruku o ispravnosti, odnosno neispravnosti podataka, kao što je prikazano na dijagramu toka podataka na slici 4.

[![Dijagram toka podataka](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20toka%20podataka%20-%20prijava%20korisnik.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20toka%20podataka%20-%20prijava%20korisnik.png)

*Slika 4. Dijagram toka podataka - prijava*


Na sljedećoj slici možemo vidjeti dijagram slijeda koji opisuje kako se odvija sam proces prijave u aplikaciju. Dakle, proces prijave započinje otvaranjem aplikacije nakon čega se otvara zaslon za prijavu. Tada korisnik unosi korisničko ime i lozinku te klikom na gumb Prijava aplikacija dohvaća podatke za prijavu iz baze podataka, odnosno provjerava nalaze li se uneseni podaci u bazi podataka. Nakon toga slijedi autentifikacija korisnika te slanje povratne informacije o tome da je korisnik prijavljen u sustav. Ako su uneseni podaci pogrešni, sustav će izbaciti poruku o pogrešnom unosu. Kada se korisnik prijavi u sustav, ovisno o njegovoj ulozi otvara mu se početni zaslon za korisnika ili administratora. 


[![Dijagram slijeda - prijava](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20prijava.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20prijava.jpg)

*Slika 5. Dijagram slijeda - prijava*



## 4.2 Administriranje korisnika
Administrator ima mogućnost unosa novih korisnika u bazu podataka, brisanje postojećeg korisnika iz baze podataka te mijenjanje podataka postojećeg korisnika. Kod prijave korisnika kao uloge administratora, njemu se otvara zaslon na kojem su mu ponuđene mogućnosti unosa, brisanja te mijenjanja podataka o korisnicima.


[![Dijagram toka podataka - administriranje zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20toka%20podataka%20-%20prijava%20admin.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20toka%20podataka%20-%20prijava%20admin.png)

*Slika 6. Dijagram toka podataka - administriranje zaposlenika*


### 4.2.1 Unos korisnika
Klikom na unos korisnika otvara mu se obrazac za unos novih korisnika te administrator tada unosi podatke novog korisnika i sprema ga u bazu podataka. Prije nego što se podaci spreme u bazu podataka, sustav provjerava jesu li podaci ispravno uneseni, odnosno jesu li ispravno i potpuno uneseni. Ako su podaci nepotpuni ili neispravno uneseni, tada sustav izbacuje poruku o pogrešci i vraća administratora na obrazac za unos. To se događa tako dugo dokle god administrator ne unese potpuno ispravne i potpune podatke. Proces je jasnije opisan na slici 7 gdje možemo vidjeti dijagram aktivnosti i na slici 8 gdje je prikazan dijagram slijeda. 


[![Dijagram aktivnosti - dodavanje zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20dodavanje%20korisnika.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20dodavanje%20korisnika.jpg)

*Slika 7. Dijagram aktivnosti - dodavanje korisnika*


[![Dijagram slijeda - unos korisnika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20unos%20zaposlenika.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20unos%20zaposlenika.jpg)

*Slika 8. Dijagram slijeda - unos korisnika*


### 4.2.2 Brisanje i izmjena podataka korisnika
Ako administrator želi izbrisati korisnika iz baze podataka, otvara mu se sučelje za odabir korisnika te potom administrator prema nekom atributu ili ručno pronalazi korisnika te briše njegove podatke iz baze podataka. Pritom se javlja poruka da je brisanje korisnika uspješno. Ako administrator želi promijeniti neke od podataka korisnika, tada se klikom na pripadajući gumb otvara obrazac za mijenjanje podataka. Prilikom unosa novih podataka sustav provjerava ispravnost i potpunost podataka te javlja grešku ako dođe dopogrešnog unosa koja se javlja dokle god unos nije potpun i ispravan. Ova dva procesa možemo detaljnije vidjeti na slici 9 gdje je prikazan dijagram aktivnosti te na slici 10 gdje je prikazan dijagram slijeda za aktivnosti brisanja korisnika iz baze podataka te mijenjanju podataka o postojećem korisniku. 


[![Dijagram aktivnosti - izmjena korisnika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20izmjena%20korisnika.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20aktivnosti%20-%20izmjena%20korisnika.jpg)

*Slika 9. Dijagram aktivnosti - izmjena korisnika*


[![Dijagram slijeda - izmjena zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20izmjena%20zaposlenika.jpg)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slijeda%20-%20izmjena%20zaposlenika.jpg)

*Slika 10. Dijagram slijeda - izmjena zaposlenika*


## 4.3 Slučajevi korištenja
Analizom slučajeva korištenja koji su prikazani na slici 11 možemo zaključiti da je Prijava u sustav zajednička objema ulogama, dakle i korisniku zaposleniku i administratoru. Administrator uz to ima mogućnost unosa novog korisnika odnosno registracije korisnika, brisanja korisnika te izmjene podataka o korisniku. 


[![Dijagram slučajeva korištenja - sve](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja%20-%20sve.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja%20-%20sve.png)

*Slika 11. Dijagram slučajeva korištenja - sve*


Analizom slučajeva korištenja koji su detaljnije prikazani na slici 12 možemo vidjeti mogućnosti koje ima administrator: dodavanje novih, izmjena postojećih i brisanje korisnika. Tako dakle kada administrator odluči dodati novog zaposlenika, u bazi podataka se ažurira tablica zaposlenika i baza tada potvrđuje spremanje zaposlenika te sustav šalje poruku o uspješnom spremanju. Kada administrator želi izmijeniti postojećeg zaposlenika, isto tako se ažurira tablica te potvrđuje spremanje novih podataka. Kada administrator briše zaposlenika, tada se tablica isto tako ažurira te se brisanje potvrđuje. Možemo zaključiti da je svim aktivnostima zajednička aktivnost ažuriranje tablice s unesenim promjenama u bazi podataka. Ovisno o aktivnosti, sustav obavještava korisnika o povratnom rezultatu. 


[![Dijagram slučajeva korištenja za administratora](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja%20-%20administrator.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja%20-%20administrator.png)

*Slika 12. Dijagram slučajeva korištenja za administratora*