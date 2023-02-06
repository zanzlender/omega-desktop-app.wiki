U ovome dokumentu prikazana je **Korisnička dokumentacija** za aplikaciju *OmegaBook*.

# Sadržaj
* [1. Opis poduzeća](#1-opis-poduzeća)
  * [1.1 Cilj aplikacije](#11-cilj-aplikacije)
  * [1.2 Specifikacija aplikacije](12-specifikacija-aplikacije)
  * [1.3 Tehnologija korištena za izradu aplikacije](#13-tehnologija-korištena-za-izradu-aplikacije)

* [2. Upute za korištenje](#2-upute-za-korištenje)
  * [2.1 Početni zaslon](#21-početni-zaslon)
  * [2.2 Obrazac za prijavu](#22-obrazac-za-prijavu)
  * [2.3 Baza zaposlenika](#23-baza-zaposlenika)
    * [2.3.1 Brisanje korisnika iz Baze zaposlenika](#231-brisanje-korisnika-iz-baze-zaposlenika)
    * [2.3.2 Dodavanje novog korisnika u Bazu zaposlenika](#232-dodavanje-novog-korisnika-u-bazu-zaposlenika)
    * [2.3.3 Izmjena korisnika u Bazi zaposlenika](#233-izmjena-korisnika-u-bazi-zaposlenika)


# 1. Opis poduzeća
Omega software je poduzeće koje se bavi razvojem i integracijom cjelovitih ICT rješenja koje se temelje na vlastitim inovativnim razvojnim platformama. Naš portfolio rješenja, proizvoda i usluga obuhvaća razvoj, implementaciju te integraciju kompleksnih ICT rješenja koja pokrivaju mnoga područja djelatnosti, a primjenjiva su za državnu upravu, lokalnu upravu, javna poduzeća, privatni i uslužni sektor te energetiku.

Više o našem poduzeću možete doznati na web stranici: https://www.omega-software.hr

## 1.1 Cilj aplikacije
Poslovni cilj cijeloga projekta je napraviti nacrt i arhitekturu buduće interne aplikacije za interno korištenje zaposlenika Omega software koja bi pomogla zaposlenicima u snalaženju u tvrtki i informiranju, te provedbi administrativnih radnji koje moraju obavljati u svome svakodnevnom radu. Zaposlenici bi također u ovoj aplikaciji mogli dobiti upute o snalaženju u radnim prostorima tvrtke, kao i drugim aktivnostima koji su vezani za rad tvrtke. Aplikacija omogućuje strukturirano upravljanje administrativnim zahtjevima zaposlenika i kroz jedan komunikacijski kanal razmjenu potrebnih informacija sa zaposlenicima.

## 1.2 Specifikacija aplikacije
U ovoj aplikaciji integrirane su sljedeće funkcionalnosti:
* Administriranje zaposlenika (unos/izmjena uloga zaposlenih i slično)
* Informacije i obavijesti
* Zahtjevi za putnim nalozima
* Zahtjevi za rezervacijom službenih vozila
* Zahtjevi za godišnjim odmorima
* Prijava inovacija
* Prijava poteškoća u radu
* Upute za rad
* Prijedlog kolega za rad u Omegi
* Tržnica
* Dolasci i odlasci zaposlenika
* Upute o snalaženju po radnim prostorima
* Dodatne aktivnosti tvrtke

## 1.3 Tehnologija korištena za izradu aplikacije
Glavno okruženje u kojem je aplikacija izrađena je Microsoft Visual Studio 2019 na Windows 10 operacijskom sustavu. Za izradu baze podataka koristili smo MySQL Workbench. Verzioniranje koda izvršili smo preko GitHub-a, a dokumentaciju preko GitHub Wiki-ja. Za slike /dijagrame koristili smo web aplikaciju draw.io, a za komunikaciju između timova Trello.

# 2. Upute za korištenje

## 2.1 Početni zaslon
Kod otvaranje aplikacije pojaviti će se sljedeći zaslon: (Slika 1.)

[![Slika 1: Početni zaslon aplikacije](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD1%20-%20Loading.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD1%20-%20Loading.png)

*Slika 1: Početni zaslon aplikacije*

Tijekom trajanja ovog zaslona aplikacija provjera dostupnost baze podataka, odnosno aplikacija  omogućuje spajanje s bazom podataka. Ukoliko spoj baze podataka i aplikacije nije moguć pojaviti će se greška. Pomoću ove greške aplikacija korisniku daje do znanja da baza podataka nije spojena. Korisnik treba provjeriti internetsku vezu svojega računala.

Ako je spoj između baze podataka i aplikacije uspješan, aplikacija otvara obrazac za prijavu (Slika 2.)

[![Slika 2. Obrazac za prijavu](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Login%20zaslon.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/Login%20zaslon.png)

*Slika 2. Obrazac za prijavu*

## 2.2 Obrazac za prijavu
Ako je spoj između baze podataka i aplikacije uspješan, otvara nam se obrazac za prijavu. U obrazac za prijavu zaposlenici odnosno korisnici aplikacije unose svoje korisničke podatke.

[![Slika 3. Prijava - objašnjeno](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD3%20-%20Prijava%20obja%C5%A1njeno.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD3%20-%20Prijava%20obja%C5%A1njeno.png)

*Slika 3. Prijava - objašnjeno*


[![Slika 4 - Prikaži lozinku](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD4%20-%20Prikaz%20lozinke.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD4%20-%20Prikaz%20lozinke.png)

*Slika 4. Prikaži lozinku*

Pritiskom na tipku „Exit“ korisniku se javlja upit. Upit provjera je li korisnik siguran ili je slučajno pritisnuo tipku za izlaz. Kod provjere korisniku se javljaju dvije mogućnosti:
1. Korisnik pritiskom na tipku „Yes“ potvrđuje zahtjev za izalzom iz programa i gasi aplikaciju.
2. Korisnik pritiskom na tipku „No“ odbija zahtjev za izlazom iz programa i vraća se na obrazac za prijavu.

Detaljan prikaz upita prikazan je na sljedećoj slici: (Slika 5.)

[![Slika 5. Upit za izlaz iz programa](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD5%20-%20Prijava%20izlaz.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD5%20-%20Prijava%20izlaz.png)

*Slika 5. Upit za izlaz iz programa*



Pritiskom na tipku „Log In“ aplikacija provjera korisnikov unos. Ako je korisnik unio krive podatke, odnsno ako je unio podatke koje se ne nalaze u bazi podataka, aplikacija će javiti grešku „Neuspješna prijava.“ (Slika 6.).

[![Slika 6. Neuspješna prijava](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD6%20-%20Neuspje%C5%A1na%20prijav.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD6%20-%20Neuspje%C5%A1na%20prijav.png)

*Slika 6. Neuspješna prijava*



Ako je korisnik unio podatke koje se nalaze u bazi podataka, onda mu se otvara glavni ili početni prozor aplikacije (Slika 7.).

Izgled glavnog prozora ovisi o ulozi korisnika i izgleda kao na slici 7.

[![Slika 7. Izgled glavnog prozora](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD7%20-%20Po%C4%8Detni%20zaslon.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD7%20-%20Po%C4%8Detni%20zaslon.png)

*Slika 7. Izgled glavnog prozora*


* Kod isprobavanja aplikacije možete unijeti sljedeće podatke:
  * **Za prijavu kao admin:** Korisnicko ime: admin, Lozinka: admin
  * **Za prijavu kao korisnik:** Korisnicko ime: korisnik, Lozinka: korisnik


## 2.3 Baza zaposlenika
Jedino korisnici koji u bazi podataka imaju ulogu admina mogu pristupiti opciji „Baza zaposlenika“. U toj opciji se nalazi sve što je potrebno administratoru za rad s korisnicima koji su registrirani u aplikaciji i oni koji će tek biti registrirani. U opciji „Baza zaposlenika“ korisnik može vidjeti sve korisnike koji su registrirani, može dodati nove korisnike, može obrisati korisike te može izmjeniti unaprijed krive napisane korisnike. 

[![Klik na bazu zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD8%20-%20Klikn%20na%20Baza%20zaposlenika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD8%20-%20Klikn%20na%20Baza%20zaposlenika.png)

*Slika 8. Klik na bazu zaposlenika*


[![Baza zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD8%20-%20Klikn%20na%20Baza%20zaposlenika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD8%20-%20Klikn%20na%20Baza%20zaposlenika.png)

*Slika 9. Baza zaposlenika*


### 2.3.1 Brisanje korisnika iz Baze zaposlenika
Odabirom retka u tablici zaposlenika, administrator može odabrati korisnika kojeg želi obrisati iz baze.

[![Tablica zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD10%20-%20Baza%20zaposlenika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD10%20-%20Baza%20zaposlenika.png)

*Slika 10. Tablica zaposlenika*

Klikom na IDKorisnika ili bilo gdje drugdje odabiremo redak koji želimo izbrisati iz baze. Kliknimo na drugi redak IDKorisnika(2), što znači da želimo izbrisati Korisnik Korisnik iz baze podataka. Klikom na gumb „Obrisi Zaposlenika“ koji se nalazi na desnoj strani aplikacije odabiremo opciju kojom ćemo maknuti korisnika iz baze podataka.  Pritiskom na tipku, javlja nam se upit sigurnosti. Klikom na „Da“ brišemo korisnika i dobivamo povratnu informaciju da smo ga izbrisali, pritiskom na „Ne“ odustajemo od namjere brisanja korisnika.

[![Upit sigurnosti](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD11%20-%20Upit%20sigurnosti.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD11%20-%20Upit%20sigurnosti.png)

*Slika 11. Upit sigurnosti*


[![Povratna informacija brisanja](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD12%20-%20Poruka%20o%20brisanju%20korisnika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD12%20-%20Poruka%20o%20brisanju%20korisnika.png)

*Slika 12. Povratna informacija brisanja*


Nakon što smo korisnika obrisali, tablica se sama ažurira. U nekim slučajevima ćemo trebati kliknuti na „Osvjezi listu“ kako bi ažurirali podatke u tablici.


[![Prikaz tablice nakon brisanja](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD13%20-%20Osvje%C5%BEavanje%20liste.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD13%20-%20Osvje%C5%BEavanje%20liste.png)

*Slika 13. Prikaz tablice nakon brisanja*


### 2.3.2 Dodavanje novog korisnika u Bazu zaposlenika
Klikom na gumbić „Dodaj zaposlenika“ koji se nalazi na desnoj strani aplikacije. Otvara nam se skočni obrazac koji nam služi za dodavanje novog zaposlenika u bazi.


[![Obrazac za dodavanje zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD14%20-%20Forma%20za%20dodavanje%20korisnika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD14%20-%20Forma%20za%20dodavanje%20korisnika.png)

*Slika 14. Obrazac za dodavanje zaposlenika*

Ovdje je potrebno unijeti sve podatke vezanog za zaposlenika. Nakon što ste unijeli sve podatke, pritiskom na generiraj podatke će se za sljedeć korisnika generirati njegov ID, korisnicko ime i lozinka. 


[![Generiraj podatke](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD15%20-%20Generiranje%20podataka.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD15%20-%20Generiranje%20podataka.png)

*Slika 15. Generiraj podatke*


Nakon što ste generirali podatke za zaposlenika, otvara vam se opcija dodaj zaposlenika kojom dodajete novog zaposlenika u bazu podataka. Nakon što se vratiti na pregled baze, OBAVEZNO osvjezite tablicu pritiskom na gumb „Osvježi“.


[![Prikaz tablice nakon dodavanja zaposlenika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD16%20-%20Prikaz%20tablice%20nakon%20dodavanja%20zaposlenika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD16%20-%20Prikaz%20tablice%20nakon%20dodavanja%20zaposlenika.png)

*Slika 16. Prikaz tablice nakon dodavanja zaposlenika*


### 2.3.3 Izmjena korisnika u Bazi zaposlenika
Odabirom korisnika u tablici i pritiskom na gumb „Izmjeni zaposlenika“ koji se nalazi na desnoj strani otvaramo novi skočni obrazac u kojem možemo promjeniti podatke vezane za odabranog korisnika. 


[![Obrazac za izmjenu korisnika](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD17%20-%20Izmjena%20podatak%20zaposlenika.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD17%20-%20Izmjena%20podatak%20zaposlenika.png)

*Slika 17. Obrazac za izmjenu korisnika*


U ovom prozoru možemo promjeniti podatke vezane za odabranog korisnika. Klikom na spremi promjene pohranjujemo izmjene, klikom na odustani, odustajemo od izmjena koje smo unijeli.


[![Promijenjen korisnik](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD18%20-%20Izmijenjen%20korisnik.png)](https://github.com/foivz/r20--hpotocki-akunstek-zzlender/blob/master/Documentation/TD18%20-%20Izmijenjen%20korisnik.png)

*Slika 18. Promijenjen korisnik*


OBAVEZNO nakon što se vratite na prikaz tablice zaposlenika osvjezite popis. Popis možete osvježiti pritiskom na gumb sa desne strane „Osvjezi“.