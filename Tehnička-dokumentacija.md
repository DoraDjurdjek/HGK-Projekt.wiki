# Funkcionalnosti aplikacije
1. Prijava administratora i zaposlenika - Administrator i zaposlenici se mogu prijaviti u sustav. Administrator ima pravo dodavanja novih zaposlenika.
2. Unos osoba - Administrator i zaposlenici imaju mogućnost unosa novih osoba, kao i izmjenu ili brisanje postojećih osoba.
3. Unos poslovnih subjekata - Administrator i zaposlenici imaju mogućnost unosa novih poslovnih subjekata, kao i izmjenu i brisanje postojećih poslovnih subjekata.
4. Dodjela agenta poslovnom subjektu - Administrator i zaposlenici imaju mogućnost dodjeljivanja agenta poslovnom subjektu. Ugovor između njih je isto tako moguće raskinuti.
5. Statistika - Administrator i zaposlenici imaju opciju pregleda statistike koja nudi pregled agenata prema županijama, kao i njihovim stručnim spremama.
6. Dodaj zaposlenika - Administrator ima pravo unosa novih zaposlenika, ali i novih administratora u sustav.
7. Unos vrste poslovnog subjekta - Administrator ima pravo unosa novih vrsta poslovnih subjekata, kao i izmjenu i brisanje postojećih.
8. Unos stručne spreme - Administrator ima pravo unosa novih vrsta stručnih sprema, kao i izmjenu i brisanje postojećih.
9. Unos županija - Administrator ima pravo unosa i izmjena postojećih kao i brisanje županija.
10. Unos naselja - Administrator ima pravo unosa i izmjena postojećih kao i brisanje naselja.
11. Odjava - Odjava iz sustava.

# Uloge korisnika
Aplikacija Agent Tracker razlikuje 2 različite uloge korisnika:
1. Administrator - Administrator ima pristup svim funkcionalnostima aplikacije. Samo administrator može unositi nove zaposlenike ili administratore, unositi ili izmjenjivati županije, naselja, stručne spreme i vrste poslovnih subjekata.
2. Zaposlenik - Zaposlenik ima pristup unosu osoba i poslovnih subjekata te ima mogućnost zapošljavanja agenata kod poslovnih subjekata kao i raskida ugovora među njima.

# Ograničenja aplikacije
Aplikacija za svoj rad zahtjeva instaliran .NET framework 4.7.2. u kojemu je aplikacija napravljena.

# Dijagram slučajeva korištenja
<a href="https://ibb.co/VqT2H8q"><img src="https://i.ibb.co/QKMr8GK/Untitled-Diagram-1.jpg" alt="Untitled-Diagram-1" border="0"></a>
<br>
Dijagram slučajeva korištenja prikazuje funkcionalnosti i način rada aplikacije Agent Tracker. Aplikacija razlikuje 2 uloge korisnika - Administrator i Zaposlenik. Oba korisnika se mogu prijaviti u sustav, unositi osobe, poslovne subjekte, pregledavati statistiku i odjaviti se. Administrator uz navedene opcije također ima mogućnost dodavanja zaposlenika odnosno administratora, unosa vrste poslovnog subjekta, stručne spreme, županije i naselja.

# ERA model
<a href="https://ibb.co/5hWTpp8"><img src="https://i.ibb.co/9H9nKKT/Era-model-HGK-zavrsni.png" alt="Era-model-HGK-zavrsni" border="0"></a>
<br>
Slika 1 - ERA model

Aplikacija Agent Tracker za svoj rad koristi vanjsku bazu podataka na koju se potrebno spojiti kako bi se podaci iz nje čitali i u nju spremali. Slika prikazuje ERA model baze podataka koju će aplikacija koristiti, a sastoji se od 10 tablica i njihovih pripadajućih veza. Sljedeća lista ukratko opisuje sve tablice i njihove atribute:
* Tip_korisnika_table - tablica sadrži popis uloga i opis korisnika
* Korisnik_table - tablica sadrži skup podataka o korisnicima i njihovim ulogama
* Zapis_osobe_table - tablica sadrži skup podataka o osobi, zajedno s korisnikom koji je tu osobu unio, naselje u kojem je osoba prijavljena, stručnu spremu koju osoba posjeduje te je povezana s tablicom Agenata ukoliko je osoba položila ispit za agenta.
* Strucna_sprema_table - tablica sadrži popis stručnih sprema s njihovim kraticama, odnosno oznakom.
* Naselje_table - tablica sadrži popis naselja koja se nalaze u svakoj županiji.
* Zupanija_table - tablica sadrži popis svih županija.
* Agent_table - tablica sadrži podatke o agentima.
* Agent_posrednika_table - ova tablica služi kao tablica posrednik između agenta i poslovnog subjekta.
* Zapis_poslovnog_subjekta_table - tablica sadrži skup podataka o poslovnom subjektu, zajedno s naseljem u kojem je prijavljen subjekt, te kojoj vrsti poslovni subjekt pripada.
* Vrsta_poslovnog_subjekta_table - tablica sadrži popis vrsta poslovnih subjekata.

# Dijagram klasa
<a href="https://ibb.co/vkMM3RM"><img src="https://i.ibb.co/CQSSbDS/image-2021-09-06-224007.png" alt="image-2021-09-06-224007" border="0"></a>
<br>

# 1. Prijava u sustav
Početni zaslon prijave nudi korisniku opciju prijave u aplikaciju ukoliko unese ispravno korisničko ime i pripadajuću lozinku.
## Wireframe
<a href="https://ibb.co/bXqN4HJ"><img src="https://i.ibb.co/zZjP38J/image-2021-09-13-204746.png" alt="image-2021-09-13-204746" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/mc7xrRx"><img src="https://i.ibb.co/rwJWKQW/Login.jpg" alt="Login" border="0"></a>

# 2. Glavni izbornik
U glavnom izborniku su za administratora ponuđene sve opcije, a za zaposlenika samo opcije lijevo od ikone.
## Wireframe
<a href="https://ibb.co/d6K4d2d"><img src="https://i.ibb.co/5vchN8N/Glavni-izbornik.jpg" alt="Glavni-izbornik" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/j5rrxh8"><img src="https://i.ibb.co/sPVVDjg/Glavni-izbornik-administrator.jpg" alt="Glavni-izbornik-administrator" border="0"></a>

# 3. Unos osoba
Potrebno je unijeti podatke o osobi, a niže u tablici ih je moguće izmijeniti te unijeti podatke o položenom ispitu ukoliko ga je osoba položila.
## Wireframe
<a href="https://ibb.co/Zd0FS31"><img src="https://i.ibb.co/Jn9GqNF/Unos-osoba.jpg" alt="Unos-osoba" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/vLbdfqw"><img src="https://i.ibb.co/GCXMGpx/Unos-osoba.jpg" alt="Unos-osoba" border="0"></a>

# 4. Izmjena osobe
Pritiskom na tipku Izmijeni iz prošle forme, otvara se nova forma u kojoj je moguće izmijeniti podatke o osobi.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/qYJr8F5/Izmijeni-zapis-osobe.jpg" alt="Izmijeni-zapis-osobe" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/mRhVB0Y"><img src="https://i.ibb.co/x2ztsYc/Izmijeni-osobu.jpg" alt="Izmijeni-osobu" border="0"></a>

# 5. Polaganje ispita
Pritiskom na tipku Polaganje ispita otvara se nova forma u kojoj je moguće popuniti podaci o položenom ispitu osobe.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/bgghC0h/Polaganje-ispita.jpg" alt="Polaganje-ispita" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/qrwMp6P"><img src="https://i.ibb.co/ZMC6x9k/Polaganje-ispita.jpg" alt="Polaganje-ispita" border="0"></a>

# 6. Unos poslovnog subjekta
Odabirom Unosa poslovnog subjekta u Glavnom izborniku, otvara se obrazac za ispunjavanje podataka o poslovnom subjektu.
## Wireframe
<a href="https://ibb.co/gTYKz0Q"><img src="https://i.ibb.co/7Whm23B/image-2021-09-13-204903.png" alt="image-2021-09-13-204903" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/3MSTTxL"><img src="https://i.ibb.co/rc5QQB1/Unos-poslovnog-subjekta.jpg" alt="Unos-poslovnog-subjekta" border="0"></a>

# 7. Izmjena poslovnog subjekta
Odabirom na tipku Izmijeni u prošloj formi otvara se novi obrazac u kojem je moguće izmijeniti podatke poslovnog subjekta.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/JknXZfh/Izmjena-poslovnog-subjekta.jpg" alt="Izmjena-poslovnog-subjekta" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/q92W5cc"><img src="https://i.ibb.co/S0ZdrMM/Izmjena-poslovnog-subjekta.jpg" alt="Izmjena-poslovnog-subjekta" border="0"></a>

# 8. Dodijeli agenta poslovnom subjektu
Odabirom Dodijeli agenta poslovnom subjektu u Glavnom izborniku, otvara se obrazac u kojem je moguće odabrati agenta i poslovni subjekt iz padajućih lista i pritisnuti tipku Dodaj. Pritiskom na Dodaj, dodaje se novi ugovor u tablici niže.
## Wireframe
<a href="https://ibb.co/xDSRrqm"><img src="https://i.ibb.co/ZV6kbzH/image-2021-09-13-204954.png" alt="image-2021-09-13-204954" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/564r9sQ"><img src="https://i.ibb.co/37dpsSx/Dodijeli-agenta-poslovnom-subjektu.jpg" alt="Dodijeli-agenta-poslovnom-subjektu" border="0"></a>

# 9. Deaktivacija ugovora
Odabrani ugovor iz prošle forme moguće je deaktivirati. Pritiskom na tipku Deaktiviraj ugovor otvara se forma Deaktivacija ugovora. Ova forma nudi popis svih ugovora koje je moguće filtrirati radi lakšeg pretraživanja. Nakon što zaposlenik ili administrator pronađe traženi ugovor i označi ga, potrebno je odabrati datum i stisnuti na tipku Deaktiviraj.
## Wireframe
<a href="https://ibb.co/1JNyVjx"><img src="https://i.ibb.co/n8yd2tS/image-2021-09-13-205032.png" alt="image-2021-09-13-205032" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/bzB3FdX"><img src="https://i.ibb.co/r46t3yH/Deaktiviraj-ugovor.jpg" alt="Deaktiviraj-ugovor" border="0"></a>

# 10. Statistika
Odabirom Statistike u Glavnom izborniku otvara se forma u kojoj je moguće dobiti pregled broja agenata prema županijama i prema stručnim spremama.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/xMgv2JN/Statistika.jpg" alt="Statistika" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/WF518Jd"><img src="https://i.ibb.co/HY4Qw8M/image-2021-09-02-020810.png" alt="image-2021-09-02-020810" border="0"></a>

# 11. Unos zaposlenika
Unos zaposlenika je opcija u Glavnom izborniku kojoj pristup ima samo Administrator sustava. Ta opcija otvara novi obrazac u kojega je moguće unositi podatke o novim zaposlenicima ili administratorima.
## Wireframe
<a href="https://ibb.co/85wZKS3"><img src="https://i.ibb.co/wWqm0xH/Unos-zaposlenika.jpg" alt="Unos-zaposlenika" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/Yp7BRHn"><img src="https://i.ibb.co/pJvj0YV/Unos-zaposlenika.jpg" alt="Unos-zaposlenika" border="0"></a>

# 12. Izmjena zaposlenika
Odabirom na tipku Izmijeni iz prošle forme, otvara se nova forma u kojoj je moguće izmijeniti podatke o zaposleniku. Također, odabirom na jednog zaposlenika u tablici i pritiskom na tipku Odaberi, u formi desno se popunjavaju podaci iz tablice.
## Wireframe
<a href="https://ibb.co/30B4tmr"><img src="https://i.ibb.co/ZhWGyzL/Izmjena-zaposlenika.jpg" alt="Izmjena-zaposlenika" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/k6nbVt9"><img src="https://i.ibb.co/rfP8KVc/Izmjeni-zaposlenika.jpg" alt="Izmjeni-zaposlenika" border="0"></a>

# 13. Unos vrste poslovnog subjekta
Unos vrste poslovnog subjekta je opcija u Glavnom izborniku kojoj pristup ima samo Administrator sustava. Ta opcija otvara novi obrazac u kojega je moguće unositi podatke o novom poslovnom subjektu.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/PtjPcTk/Unos-Vrste-Poslovnog-Subjekta.jpg" alt="Unos-Vrste-Poslovnog-Subjekta" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/WzRHLdf"><img src="https://i.ibb.co/1X40kpT/Unos-vrste-poslovnog-subjekta.jpg" alt="Unos-vrste-poslovnog-subjekta" border="0"></a>

# 14. Izmjena vrste poslovnog subjekta
Pritiskom na tipku Izmijeni u prošloj formi, otvara se novi obrazac u kojem je moguće izmijeniti podatke o vrstama poslovnih subjekata.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/882Sm6w/Izmijeni-Vrstu-Poslovnog-Subjekta.jpg" alt="Izmijeni-Vrstu-Poslovnog-Subjekta" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/VwzVrKx"><img src="https://i.ibb.co/BnQLd1G/Izmjeni-vrstu-poslovnog-subjekta.jpg" alt="Izmjeni-vrstu-poslovnog-subjekta" border="0"></a>

# 15. Unos stručne spreme
Unos stručne spreme je opcija u Glavnom izborniku kojoj pristup ima samo Administrator sustava. Ta opcija otvara novi obrazac u kojega je moguće unositi podatke o stručnim spremama.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/1mRf6WH/Unos-Stru-ne-Spreme.jpg" alt="Unos-Stru-ne-Spreme" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/cN2p7Yf"><img src="https://i.ibb.co/64DpfX9/Unos-stru-ne-spreme.jpg" alt="Unos-stru-ne-spreme" border="0"></a>

# 16. Izmjena stručne spreme
Pritiskom na tipku Izmijeni u prošloj formi, otvara se novi obrazac u kojem je moguće izmijeniti podatke o stručnim spremama.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/870vBnM/Izmijena-Strucne-Spreme.jpg" alt="Izmijena-Strucne-Spreme" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/j3NpCXC"><img src="https://i.ibb.co/1RgSCWC/Izmjena-stru-ne-spreme.jpg" alt="Izmjena-stru-ne-spreme" border="0"></a>

# 17. Unos županija
Unos županija je opcija u Glavnom izborniku kojoj pristup ima samo Administrator sustava. Ta opcija otvara novi obrazac u kojega je moguće unositi podatke o županijama. U istoj formi je također moguće izmijeniti naziv županije.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/sqyksgy/Unos-Zupanija.jpg" alt="Unos-Zupanija" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/hCkCBhF"><img src="https://i.ibb.co/Fn9n5N4/Unos-upanija.jpg" alt="Unos-upanija" border="0"></a>

# 18. Unos naselja
Unos naselja je opcija u Glavnom izborniku kojoj pristup ima samo Administrator sustava. Ta opcija otvara novi obrazac u kojega je moguće unositi podatke o naseljima.
## Wireframe
<a href="https://imgbb.com/"><img src="https://i.ibb.co/8PzbhCB/Unos-Naselja.jpg" alt="Unos-Naselja" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/xDLyXBZ"><img src="https://i.ibb.co/drMSjVZ/image-2021-09-02-020856.png" alt="image-2021-09-02-020856" border="0"></a>

# 19. Izmjena naselja
Pritiskom na tipku Izmijeni u prošloj formi, otvara se novi obrazac u kojem je moguće izmijeniti podatke o naseljima.
## Wireframe
<a href="https://ibb.co/7kP7bMR"><img src="https://i.ibb.co/QDLsXSC/image-2021-09-02-013210.png" alt="image-2021-09-02-013210" border="0"></a>
<br>
## Dijagram aktivnosti
<a href="https://ibb.co/Vw4hJvP"><img src="https://i.ibb.co/Y0sKPtq/image-2021-09-02-021224.png" alt="image-2021-09-02-021224" border="0"></a>