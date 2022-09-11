# 1.1 Uvod

## 1.1.1 Svrha 

Ovaj dokument je namijenjen za članove projektnog tima koji su zaduženi za izradu aplikacije i provjeru njezina funkcioniranja. Osim za članove ova dokumentacija je namijenjena za kupce aplikacije. Ovaj dokument će sadržati sve bitne informacije koje su neophodne za korištenje i razumijevanje same aplikacije. Bit će objašnjeni svi funkcionalni i nefunkcionalni zahtjevi , detaljnije će biti specificirana i prikazana svaka funkcionalnost.  

## 1.1.2 Opseg 

Softver će prvenstveno biti namijenjen za kafiće . Osnovne funkcionalnosti koje će obuhvaćati bit će pregled pića u ponudi , naručivanje pića od strane kupaca i zaposlenika od dobavljača  , imat će mogućnost pregleda svih narudžbi i dobavljača , pregled  recenzija koje pišu posjetitelji kafića te pregled statistike , kreiranje i pregled rasporeda rada. Naziv softvera će biti  VIK. VIK će zapravo biti novi softver kojim ćemo pokušati objediniti sve osnovne funkcionalnosti koje su potrebne nekom kafiću kako bi mogao normalno funkcionirati. Osnovna ideja je da se poveća zarada kafića i rješenje nekih problema s kojima  posjetitelji kafića nisu zadovoljni. Vlasnici kafića mogu provjeravati statistiku prodaje određenog pića i prema toj statistici mogu naruči određeni proizvod. Recenzije korisnika i njihovi prijedlozi mogu dovesti do otklanjanja nekih nedostataka i time dovesti do povećanja prometa. Osim toga naručivanje proizvoda bi se vršilo preko aplikacije što bi dovelo do uštede vremena , a znamo da je vrijeme novac. 

 

## 1.1.3 Definicije , akronimi ,skraćenice 

VIK – naziv softvera (aplikacije) 

DBMS- sustav za upravljanje bazom podataka 

## 1.1.4 Struktura dokumenta 

Nakon uvodnog dijela koji je obrađen do ovog dijela slijedi općeniti opis proizvoda .Koji će biti obuhvaćen od točke 1.2 pa do točke 1.3. Od točke 1.3 pa do točke 1.4  bit će obuhvaćeni detaljni prikaz funkcionalnih zahtjeva , a nakon toga u sljedećem poglavlju ćemo obraditi nefunkcionalne zahtjeve . Kad završimo s nefunkcionalnim zahtjevima krećemo na dizajn sustava. U tom dijelu ćemo detaljno obraditi svaku funkcionalnost korištenjem dinamičkih i statičkih dijagrama. Prikazati ćemo ERA model i dati primjer testnih podataka. Na kraju ćemo objasniti kako podesiti okolinu i pripremiti softver za rad. 

***

# 1.2  Općeniti opis

## 1.2.1 Perspektiva proizvoda 

Softver je osmišljen da radi neovisno o drugim sustavima. Osnovna ideja prilikom osmišljavanja sustava je bila njegova neovisnost o drugim sustavima kako bi krajnji troškovi za kupca bili čim manji i kako bi sve potrebne funkcionalnosti bile objedinjene unutar jednog mjesta. Koristi samo jedan vanjski sustav. Taj sustav je DBMS. U njemu su sadržani svi podaci vezani uz proizvode (opis, naziv , izgled ,cijena..) 

## 1.2.2 Funkcije proizvoda 
**Registracija**-Korisnik izrađuje korisnički račun kako bi mogao pristupiti aplikaciji

**Prijava**-Nakon izrade računa korisnik se prijavljuje pomoću korisničkog imena i lozinke koju je izradio kod registracije

**Pregled pića**-Korisnik ima dostupni popis svih pića, njihovog izgleda i kratkog opisa

**Naruči**-Omogućuje korisnicima aplikacije naručivanje pića. Nakon što se popune sva polja i klikne na naruči, izvršava se narudžba

**Pregled narudžbi**-Omogućuje zaposlenicima pregled svih narudžbi (onih koje su još u tijeku i onih koje su izvršene).Osim toga neka narudžba se može staviti u izvršene

**Pregled dobavljača**-Zaposlenici imaju prikaz svih dobavljača i ponudu proizvoda dobavljača te prema potrebi mogu naručiti neki proizvod od tih dobavljača

**Raspored rad**-Zaposlenici imaju pristup rasporedu rada te prema potrebi mogu poslati zahtjev da se on promijeni

**Statistika**-Zaposlenicima prikazuje neke statističke podatke o prodaji nekog pića u određenom danu u tjednu , koje se piće prodavalo najviše nekom razdoblju i koje je piće najisplativije ovisno o njegovoj cijeni i prodaji

**Recenzije**-Korisnik daje ocjenu ovisno o zadovoljstvu s pruženom uslugom

## 1.2.3 Karakteristike korisnika 

Aplikacija je predviđena za 4. grupe korisnika. To su : vlasnik , administrator, zaposlenik , korisnik( osoba koja koristi usluge koje nudi kafić). 

**Vlasnik**- ima najveće ovlasti , ima pristup svim dijelovima aplikacije .Mijenja cijenu , upravlja narudžbama i ostalim dijelovima aplikacije. 

**Administrator** - zadužen je za funkcionalnost aplikacije , ima pristup svim dijelovima aplikacije osim statistici.

**Zaposlenik** - može naručivati proizvode od dobavljača , planirati radno vrijeme , pregledati sva pića u ponudi , čitati recenzije i potvrditi kada je neka narudžba izvršena

**Korisnik**- ima mogućnost kreiranja recenzija , pregleda pića u ponudi i naručivanja pića

## 1.2.4 Ograničenja

Aplikacija radi u skladu s GDPR odredbama kojima se regulira obrada osobnih podatka i njihova dostupnost. Aplikacija štiti podatke o pojedincima i njihova obrada se vodi na transparentni način. Aplikacija ne dopušta pristup podacima korisnika neovlaštenim osobama i na taj način sprečava mogućnost krađe podataka. Drugi važan zakon na koji treba obratiti pažnju je onaj o fiskalizaciji. Sve transakcije koje izvodi neko poduzeće koje koristi aplikaciju mora biti u skladu s zakonom o fiskalizaciji i za svaku transakciju se obavezno izdaje račun koji se šalje na mail .
# 1.3. Funkcionalni zahtjevi
Oznaka | Naziv | Kratki opis |
------ | ----- | ----------- |
F01 | Registracija| Za pristup aplikacija potrebna je registracija kako bi se korisnik aplikacije autentificirao. Kod registracije potrebno je navesti ime , prezime, e-mail adresu, adresu , kontakt broj ,korisničko ime i lozinku. Sljedeći korak nakon registracije je prijava. | Marko Vresk
F02 | Login  | Nakon što se registrira korisnik se prijavljuje u aplikaciju korištenjem korisničkog imena i lozinke koju je definirao kod registracije. Ukoliko je korisnik zaboravio lozinku , klikom na zaboravljena lozinka dobiva novu lozinku na mail kojeg je naveo kod registracije. | Marko Vresk
F03 | Početna stranica |Nakon prijave ovo je početna stranica koja predstavlja izbornik. Osim izbornika sadrži zadnjih nekoliko recenzija i gumb za odjavu. S početne stranice možemo ići (klikom na odgovarajući naziv iz izbornika) na pregled pića, naruči, pregled narudžbi i dobavljača, raspored rada, recenzije i statistike. Neke od tih opcija će biti onemogućene ovisno o pravima koje ima prijavljeni korisnik.  | Marko Vresk
F04 | Pregled pića u ponudi |Ovdje možemo saznati neke osnovne informacije o piću i njegovom izgledu. Možemo pretraživati bazu pića prema određenim kriterijima. Prijavom kao administrator možemo dodavati nova pića u ponudu, izbaciti pića iz ponude ili ažurirati informacije o pićima. | Marko Vresk
F05 | Pregled Narudžbi |Mogućnost odabira dobavljača i pića iz baze podataka. Na temelju tog odabira prikazuju se sve narudžbe koje su izvršene i čije izvođenje je u tijeku pri tome se te narudžbe prikazuju odvojeno za dobavljače i narudžbe koje su naručili korisnici. Te narudžbe se mogu sortirati prema datumu. Ovdje također postoji mogućnost naručivanja pića od dobavljača klikom na gumb naruči gdje se onda otvara nova forma gdje se specificiraju  informacije o količini i vrsti proizvoda. Također zaposlenici nakon što obave dostavu imaju mogućnost izdavanja računa i prebacivanja narudžbe iz faze u tijeku u izvršene narudžbe. Ona pića kojih nema dovoljno označena su drugom bojom i to je znak da ih je potrebno naručiti od dobavljača. | David Krhač
F06 | Dobavljači | Mogućnost pretraživanja dobavljača po različitim kriterijima. Prikaz svih dobavljača i osnovnih informacija o tim dobavljačima zajedno s slikom. Također imamo mogućnost za prikaz baze podataka sa svim pićima koje nude ti dobavljači i baze podataka za sve narudžbe koje su u izvedbi s tim dobavljačima. Ova mogućnost je namijenjena za zaposlenike i vlasnike. | David Krhač
F07 | Recenzije i prijedlozi |Mogućnost kreiranja , brisanja ili ažuriranja recenzije. Svaki korisnik će imati mogućnost pregleda svojih recenzija i davanje ocijene za neku izvršenu uslugu u skali od 1 do 5 ovisno o tome koliko je zadovoljan pruženom uslugom. Recenzije će biti vidljive na početnoj stranici aplikacije.| David Krha
F08 | Mogućnost naručivanja (Naruči) |Korisniku se omogućuje naručivanje pića .Korisnik ima mogućnost odabira vrste pića količine, načina plaćanja.Treba navesti adresu dostave ,e-mail ili kontakt .Nakon što unese sve potrebne podatke ima mogućnost klika na gumb naruči, pri tome mu se račun šalje na e-mail. Klikom na dodaj narudžba se stavlja u bazu podataka i korisnik ima mogućnost naručivanja druge vrste pića.| Karlo Ipša
F09 | Statistika |Mogućnost odabira određenog pića iz baze podataka i grafički prikaz prodaje tog proizvoda kroz dane u tjednu. Mogućnost prikaza godišnje prodaje kroz mjesece. Prikaza prodaje određene vrste pića kroz različita vremenska razdoblja. Ovaj dio je namijenjen samo za vlasnike kafića.| Karlo Ipša
F10 | Raspored rada |Mogućnost kreiranja rasporeda rada. Baza podataka sa svim zaposlenim i njihovim rasporedom rada. Ukoliko raspored rada ne odgovara nekom od zaposlenih imaju mogućnost slanja maila nadređenoj osobi za raspored. Nadređene osobe (vlasnici) imaju mogućnost ažuriranja, brsianja i kreiranja rasporeda rada, dok zaposlenici imaju mogućnost pregleda rada i slanja maila ukoliko im ne odgovara.| Karlo Ipša

# 1.4 Nefunkcionalni zahtjevi
**Performanse**- aplikacija mora brzo reagirati / odgovoriti na zahtjeve svojih korisnika pod radnim opterećenjem
procesuiranje podataka velikom brzinom tokom same obrade

**Skalabilnost**- mora zadovoljiti performanse i ispunjavati zahtjeve izvedbe tokom samog radnog opterećenja, pa i u slučaju kod povećanja broja korisnika

**Dostupnost**- usluge same aplikacije će biti dostupne svojim korisnicima 0-24h, 7 dana u tjednu.
Održavanje - prilikom kvara ili pronalaženja greške u aplikaciji, isporučitelj se obvezuje popraviti komponentu koja je pokvarena u najkraćem mogućem roku. Također, neke komponente će se dodatno popravljati radi povećanja performansi i drugih kvaliteta, pa čak se i prilagoditi svojim korisnicima.

**Sigurnost**- podaci unutar softvera bit će zaštićeni od zlonamjernog softvera i neovlaštenog pristupa. 
ulazak u samu aplikaciju bit će zaštićen autentifikacijom, to jest, samim korisničkim imenom i lozinkom
Lokalizacija - aplikacija će biti prilagođena hrvatskom jeziku, hrvatskom zakonu i pravilniku o porezu na dodatnu vrijednost te hrvatskoj valuti (kuna).

**Robusnost**- u slučaju nepredviđenih uvjeta, uzrokovanih vanjskim čimbenicima, sustav mora nastaviti i dalje normalno raditi. Prilikom testiranja će se provest testiranja cijelog sustava, pa i samih pojedinih dijelova unutar istog.

**Dizajn**- dizajn korisničkog sučelja mora biti user-friendly kako bi svojim korisnicima omogućio čim lakše snalaženje i učenje rada aplikacije.
također trebala bi se implementirati pomoć korisnicima u obliku dialoškog okvira koja bi sadržavala dodatne upute o formi na kojoj se korisnik trenutno nalazi.

# 2.Dizajn softverskog sustava

## 2.1.1 Korištenje aplikacije kao neregistrirani korisnik

Prikazati ćemo slučajeva korištenja aplikacije za neregistriranog korisnika. Neregistrirani korisnik nema pristup aplikaciji. Da bi mogao pristupiti aplikaciji treba se registrirati. Iz svega navedenog možemo zaključiti da neregistrirani korisnik ima dva slučaja korištenja ,a to su registracija ili izlazak iz aplikacije.

![Use case neregistrirani korisnik](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case-neregistrirani%20korisnik.jpg.png)

## 2.1.2 Korištenje aplikacije kao registrirani korisnik

Prikazati ćemo slučajeva korištenja aplikacije za registriranog korisnika. Registrirani korisnik ima 4 slučaja korištenja. Prvi slučaj korištenja je prijava. Kod prijave se vrši provjera ispravnosti unesenih podataka. Ukoliko su podaci ispravni korisniku se omogućava pristup aplikaciji. Sljedeći slučaj korištenja je pregled ponude pića. Korisnik može pronaći detaljne informacije o svakom piću i može pretraživati bazu podataka pića prema raznim kriterijima. Treći slučaj korištenja je naručivanje pića. Kod ovog slučaja moguća je kupnja pića i odabir načina plaćanja. Nakon kupnje se izdaje račun. Registrirani korisnik ima mogućnost pregleda narudžbi i brisanje nekih narudžbi koje nisu već konačne. Posljednji slučaj korištenja je pregled recenzija. Korisnik može kreirati recenzije i obrisati ili ažurirati svoje prethodne recenzije .

![Use case registrirani korisnik](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use-case%20registrirani%20korisnik.png)

## 2.1.3 Korištenje aplikacije kao zaposlenik

Prikazati ćemo slučajeva korištenja aplikacije za zaposlenika. Zaposlenik ima 7 slučaja korištenja. Zaposlenik se prvo treba prijaviti u aplikaciju, pri tome se vrši provjera ispravnosti unesenih podataka kod prijave. Ako provjera prođe uspješno ima pristup aplikaciji. Zaposlenik ima mogućnost provjere ponude pića , te pretraživanje pića prema raznim kriterijima. Također može saznati sve detalje o pićima . Ima mogućnost ažuriranja informacija o pićima koja su u ponudi. Sljedeći slučaj korištenja je naručivanje pića. Kod ovog slučaja ima sve mogućnosti koje ima i registrirani korisnik , a to su kupnja pića , primanje računa, pregled narudžbi te brisanje narudžbi. Četvrti slučaj korištenja je pregled dobavljača. Kod ove opcije može pretraživati bazu podataka o dobavljačima ,saznati detaljni opis o nekim dobavljačima te ima pristup bazi podataka pića koja su naručena od tih dobavljača. Zatim slijedi pregled narudžbi. Kod pregleda narudžbi ima pristup bazi podataka narudžbi koje se izvode i one koje su izvršena i podatke u toj bazi može sortirati prema raznim kriterijima. Također može naručiti neki proizvod od dobavljača. Kad se obavi narudžba ima mogućnost prebacivanja narudžbe iz faze u izvođenju u fazu izvršena. Pretposljednji slučaj korištenja je pregled rasporeda rada. Zaposlenik ima pristup rasporedu rada te može poslati mail administratoru ,ako mu taj raspored ne odgovara. Na kraju ima mogućnost kreiranja , pregleda , brisanja i ažuriranja recenzija.

![Use case zaposlenik](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case%20zaposlenik.png)

## 2.1.4 Korištenje aplikacije kao vlasnik

Prikazati ćemo slučajeva korištenja aplikacije za vlasnika. Vlasnik ima 8 mogućih slučajeva korištenja. Kao i prethodni korisnici ima prijavu kod koje se vrši ispravnost unesenih podataka. Ima mogućnost pregleda pića, pretraživanja pića prema određenim kriterijima i prikaz detaljnog opisa za pojedino piće. Treći slučaj korištenja je naručivanje pića. Kod naručivanja pića ima mogućnost preuzimanja računa, pregleda baze podataka naručenih pića, plaćanje karticom i  brisanje narudžbi. Zatim slijedi pregled dobavljača kod kojeg može saznati sve informacije o dobavljačima i  pretraživati ih prema određenim kriterijima. Također ima pristup bazi podataka pića koja su naručena od dobavljača. Kod pregleda narudžbi ima uvid u sve narudžbe koje su u tijeku i koje su obavljene te ih može sortirati. Također može naručiti pića od dobavljača . Kad je neka narudžba ispunjena može tu narudžbu prebaciti u bazu podataka izvršenih narudžbi. Može kreirati raspored rada , ima uvid u sve rasporede rada i ima mogućnost slanja maila administratoru ukoliko treba korigirati neki raspored rada. Kao i prethodni korisnici ima mogućnost pregleda recenzija , kreiranja , brisanja i ažuriranja svojih recenzija. Slučaj korištenja koji je namijenjen samo za njega je pregled statistike. Ovdje može pretraživati statistiku po raznim kriterijima i ima mogućnost grafičkog prikaza prodaje pića u tjednu , mjesecu ili prikaz prodaje grupe proizvoda u nekom razdoblju.

![Use case vlasnik](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Vlanik-use%20case%20diagram.png)

## 2.1.5 Korištenje aplikacije kao administrator

Prikazati ćemo slučajeva korištenja aplikacije za administratora. Administrator ima mogućnost kontrole i dodavanja ,brisanja ili ažuriranja dijelova aplikacije i ima 7 slučaja korištenja. Prvi slučaj korištenja je prijava . Kao i kod prethodnih slučajeva vrši se provjera ispravnosti unesenih podataka. zatim slijedi  pregled pića. Ovdje ima sve mogućnosti kao i ostali korisnici. Osim tih osnovnih funkcija ima mogućnost dodavanja novog pića , brisanja ili ažuriranja informacija o nekom piću. Naručivanje pića je jednako kao i kod prethodnih korisnika , odnosno može kupiti piće , pregledati svoje narudžbe , odabrati način plaćanja i pri tome mu se izdaje račun. Pregled dobavljača mu omogućuje pretraživanje svih dobavljača , detaljne informacije o dobavljačima ,ali i dodavanje, brisanje i ažuriranje baze podataka dobavljača. Pregled narudžbi mu omogućava uvid u sve narudžbe koje su u tijeku i koje su izvršene  te ima mogućnost dodavanja narudžbi u izvršene i naručivanje od dobavljača. Pretposljednji slučaj korištenja je pregled rasporeda rada. Može kreirati , obrisati li ažurirati raspored rada , odgovoriti na mail s zahtjevom za promjenu rasporeda rada. Također može pregledati recenzije , obrisati sve recenzije , kreirati recenzije ili ih ažurirati.
***

![Use case administrator](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case%20administrator.png
)

***
# 2.2 Detaljna specifikacija registracije (Marko Vresk)

U ovom dijelu biti će detaljno objašnjena registracija . Uz neke osnovne informacije registraciju ćemo prikazati pomoću dijagrama i modela podataka te ćemo detaljno objasniti scenarij korištenja sa svim  pravilima i iznimkama.

## 2.2.1 Naziv:

Registracija

## 2.2.2 Opis

Registraciju može aktivirati korisnik koji nema napravljeni korisnički račun. Nakon što korisnik napravi registraciju može se prijaviti u aplikaciju i omogućen mu je pristup dijelovima aplikacije ovisno o ulozi s kojom se prijavio.

## 2.2.3 Scenarij

1. Prilikom pokretanja aplikacije korisnik klikne na registriraj se
2. Klikom na registriraj se pokazuje se forma za registraciju
3. Korisnik popunjava tu formu
4. Nakon što je ispunio formu klikne na gumb registriraj se
5. Sustav vrši provjeru ispravnosti svih unesenih podataka
6. Sustav dodaje korisnika u listu registriranih korisnika ,ako je provjera uspješna , u suprotnom korisnik mora ponoviti prijavu

### 2.2.3.1 Iznimke

1.Ukoliko se ponovljena lozinka ne podudara s lozinkom. U tom slučaju korisnik dobiva poruku o ne podudaranju lozinki.
2. Ukoliko korisnik kod e-mail adrese ne stavi @ dobiva poruku upozorenja
3. Ukoliko korisnik ne unese nepostojeći grad i adresu dobiva poruku upozorenja

### 2.2.3.2 Dijagrami

Pomoću dijagrama slučajeva korištenja , aktivnost , slijeda i klasa prikazat ćemo kako se odvija komunikacija između korisnika i aplikacije , odnosno koje sve metode i svojstva mora imati aplikacija da  bi se prijava odvila bez pogrešaka.

### 2.2.3.2.1 Dijagram slučajeva korištenja


![Use case registracija](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case%20registracija.png)

### 2.2.3.2.2 Dijagram aktivnosti

![Dijagram aktivnosti](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Dijagram%20aktivnosti-registracija.png)

## 2.2.4 Model podataka

Model podataka za registraciju ima dvije relacije. To su korisnik i uloga. U relaciju korisnik se spremaju podaci koje je korisnik unio kod registracije (ako je uspješno izvršena). Korisniku se automatski dodjeljuje Uloga_Id=1 (Registrirani korisnik) , zbog toga nam je potrebna relacija uloga.

![Era model registracija](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Prijava%20era%20model.png)


## 2.2.5 Poslovna pravila i preduvjeti 

Korisnik nema izrađeni korisnički račun i nije prijavljen u sustav

Provjera unesenih podataka je uspješno provedena

## 2.2.6 Rezultirajuća stanja

Korisnik dobiva  korisnički račun i može pristupiti dijelovima aplikacije

Dodaje se u bazu podataka korisnika

## 2.2.7 Podatkovni skup

Atribut | Tip podataka | Obavezni podatak |
------ | ----- | ----------- |
Ime | string | da | 
Prezime | string | da | 
E-mail | string | da | 
Broj_Mobitela | string | da | 
Adresa | string | da | 
Spol | bool | da | 
Korisničko_Ime | string | da | 
Lozinka | string | da | 
Ponovljena_Lozinka | string | da | 



## 2.2.8 Poruke u aplikaciji

1. Ukoliko su unesena i ponovljena lozinka različite korisnik dobiva poruku " Lozinka i ponovljena lozinka nisu identične !".

2. Ukoliko korisnik zaboravi staviti @ u e-mail adresu dobiva poruku " Neispravni e-mail!"

3. Ukoliko korisnik unese nepostojeći grad dobiva poruku " Upisali ste nepostojeći grad!"

## 2.2.9 Ekrani
![Registracija slika ekrana](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Registracija.png
)

# 2.3 Detaljna specifikacija prijave (Marko Vresk)

## 2.3.1 Naziv:

Prijava

## 2.3.2 Opis

Ovaj slučaj korištenja je namijenjen za sve korisnike koji su izradili korisnički račun kod registracije. Nakon što se korisnik uspješno prijavi , ima pristup različitim dijelovima aplikacije ovisno o ulozi koja mu je dodijeljena.

## 2.3.3 Scenarij

1.Korisnik pristupa formi za prijavu
2.Korisnik unosi podatke u formu za prijavu (korisničko ime i lozinku)
3.Sustav provjerava ispravnost unesenih podataka
4.Sustav omogućuje pristup aplikaciji ukoliko je prethodna provjera uspješno obavljena

### 2.3.3.1 Iznimke

1.Ukoliko korisnik unese korisničko ime koje ne postoji u bazi podataka dobiva poruku pogreške
2.Ukoliko korisnik unese lozinku koja ne odgovara unesenom korisničkom imenu dobiva poruku pogreške.

### 2.3.3.2 Dijagrami

Pomoću dijagrama slučajeva korištenja , aktivnost , slijeda i klasa prikazat ćemo kako se odvija komunikacija između korisnika i aplikacije , odnosno koje sve metode i svojstva mora imati aplikacija da  bi se prijava odvila bez pogrešaka.

### 2.3.3.2.1 Dijagram slučajeva korištenja

![Use case prijava](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Use%20case%20prijava.png)

### 2.3.3.2.2 Dijagram aktivnosti

![Dijagram aktivnosti prijava](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Dijagram%20aktivnosti%20prijava.png)

## 2.3.4 Model podataka

Model podataka za prijavu sastoji se od dvije relacije. To su relacija korisnik i uloga. Da bi provjerili ispravnost unesenih podataka tijekom prijava potrebna nam je relacija korisnik koja sadrži potrebne podatke za validaciju (lozinku i korisničko ime).Relacija korisnik je povezana s relacijom uloga .Relacija uloga nam je važna jer na temelju te uloge se korisniku dodjeljuju prava pristupa ovisno o njegovoj ulozi.

![Era model prijava](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Prijava%20era%20model.png)


## 2.3.5 Poslovna pravila i Preduvjeti

Korisnik ima izrađen korisnički račun ( obavio je registraciju).

Korisnik nije prijavljen u sustav.

Korisnik je unio ispravno korisničko ime i lozinku kod prijave.

## 2.3.6 Rezultirajuća stanja

Nakon što se prijavi korisnik ima pristup dijelovima aplikacije ovisno o ulozi koja mu je dodijeljena.

## 2.3.7 Podatkovni skup

Atribut | Tip podataka | Obavezni podatak |
------ | ----- | ----------- |
Korisničko_Ime | string | da | 
Lozinka | string | da | 

## 2.3.8 Poruke u aplikaciji

1.Ukoliko korisnik unese nepostojeće korisničko ime dobiva poruku "Korisnik s unesenim korisničkim imenom ne postoji !"

2.Ukoliko korisnik unese lozinku koja ne odgovara korisničkom imenu dobiva poruku " Unesena lozinka ne odgovara korisničkom imenu"

## 2.3.9 Ekrani

Prijava

![Prijava](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Prijava1.png)

Zaboravljena lozinka

![Zaboravljena lozinka](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Zaboravljena%20lozinka.png)

Unos nove lozinke

![Unos nove lozinke](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Unos%20nove%20lozinke.png)



# 2.4 Detaljna specifikacija početne stranice (Marko Vresk)

## 2.4.1 Naziv:

Početna stranica

## 2.4.2 Opis

Početna stranica predstavlja izbornik iz kojeg možemo pristupiti određenim funkcionalnostima ovisno o ulozi s kojom smo prijavljeni u sustav. Početna stranica osim izbornika omogućava i pregled recenzija korisnika usluga.

## 2.4.3 Scenarij

1.Korisnik pristupa početnoj stranici

2.Korisnik odabire neku funkcionalnost iz izbornika ili čita recenzije

3.Ovisno o ulozi koja nam je dodijeljena aplikacija otvara zadanu stranicu za odabranu funkcionalnost

### 2.4.3.1 Iznimke

1.Ukoliko korisnik želi pristupiti nekom dijelu aplikacije za koji nema dozvolu dobiva poruku pogreške.

### 2.4.3.2 Dijagrami

Pomoću dijagrama slučajeva korištenja , aktivnost , slijeda i klasa prikazat ćemo kako se odvija komunikacija između korisnika i aplikacije , odnosno koje sve metode i svojstva mora imati aplikacija da  bi se prijava odvila bez pogrešaka.

### 2.4.3.2.1 Dijagram slučajeva korištenja

Crte koje idu iz korisnika prema slučajevima korištenja su jednake za sve korisnike , dok one crte koje idu zasebno od administratora, vlasnika i zaposlenika prema slučajevima korištenja vrijede samo za tu vrstu korisnika.

![Use case pocetna stranica](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case%20pocetna%20stranica.png)

### 2.4.3.2.2 Dijagram aktivnosti

![Dijagram aktivnosti pocetna stranica](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Diagram%20aktivnosti%20po%C4%8Detna%20stranica.png)

## 2.4.4 Model podataka

Model podataka za početnu stranicu sastoji se od svih 17 tablica jer početna stranica predstavlja čvorište operacija. Cijeli model podataka će biti objašnjen kasnije.

![Era model početna stranica](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Era%20model.png)


## 2.4.5 Poslovna pravila i Preduvjeti

Korisnik mora biti prijavljen u sustav.

Ovisno o ulozi s kojom je prijavljen ima pristup određenim dijelovima aplikacije.

## 2.4.6 Rezultirajuća stanja

Korisnik se preusmjerava na određenu funkcionalnost , ako za tu funkcionalnost ima pravo pristupa.

## 2.4.7 Poruke u aplikaciji

1.Ukoliko korisnik želi pristupiti nekom dijelu aplikacije za koji nema dozvolu dobiva poruku " Nemate pravo pristupa ovom dijelu aplikacije jer nemate odgovarajuću ulogu!"

## 2.4.8 Ekrani

![Početna stranica](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Po%C4%8Detna%20stranica.png)


# 2.5 Detaljna specifikacija pregleda pića (Marko Vresk)

## 2.5.1 Naziv:

Pregled pića u ponudi

## 2.5.2 Opis

Pregled pića o ponudi sadrži sve važne informacije o nekom piću koje je u ponudi. Omogućeno je pretraživanje pića prema određenim kriterijima. Svako piće ima detaljan opis i sliku. Ako se prijavimo kao administrator imamo mogućnost dodavanja , brisanja i ažuriranja pića. Ako se prijavimo kao vlasnik ili zaposlenik imamo mogućnost ažuriranja pića , dok obični ( registrirani) korisnik ima samo mogućnost pretraživanja i pregleda osnovnih informacija o piću.

## 2.5.3 Scenarij

### Registrirani korisnik

1.Korisnik pristupa pregledu pića

2.Korisnik odabire iz padajućeg izbornika kategoriju po kojoj želi prikazati podatke o piću

3.Sustav prikazuje sva pića koja zadovoljavaju kategoriju , njihov detaljan opis i sliku

4,Korisnik može pretraživati neki određen naziv ili kliknuti na sljedeće piće u bazi pića 

### Vlasnik ili zaposlenik

1.Korisnik pristupa pregledu pića

2.Korisnik odabire iz padajućeg izbornika kategoriju po kojoj želi prikazati podatke o piću

3.Sustav prikazuje sva pića koja zadovoljavaju kategoriju , njihov detaljan opis i sliku

4,Korisnik može pretraživati neki određen naziv ili kliknuti na sljedeće piće u bazi pića 

5.Korisnik odabire onaj redak u kojem se nalazi piće kojeg želi ažurirati

6.Korisnik klikom na gumb ažuriraj pokreće novu formu

7.Nova forma prikazuje sve informacije o piću koje se ažurira i korisnik ima mogućnost promijene informacija o tom piću

8.Klikom na spremi nove informacije o tom piću se spremaju i korisnik može vidjeti spremljene promijene

### Administrator

1.Korisnik pristupa pregledu pića

2.Korisnik odabire iz padajućeg izbornika kategoriju po kojoj želi prikazati podatke o piću

3.Sustav prikazuje sva pića koja zadovoljavaju kategoriju , njihov detaljan opis i sliku

4,Korisnik može pretraživati neki određen naziv ili kliknuti na sljedeće piće u bazi pića 

5.Korisnik odabire onaj redak u kojem se nalazi piće kojeg želi ažurirati

6.Korisnik klikom na gumb ažuriraj pokreće novu formu

7.Nova forma prikazuje sve informacije o piću koje se ažurira i korisnik ima mogućnost promijene informacija o tom piću

8.Klikom na gumb spremi izmijenjene informacije se spremaju, a klikom na gumb odustani promijene se ne spremaju

9.Korisnik klikom na gumb dodaj pokreće novu formu 

10.U novu formu korisnik  unosi sve potrebne informacije o nekom piću 

11.Klikom na gumb spremi izmijenjene informacije se spremaju, a klikom na gumb odustani promijene se ne spremaju

12.Korisnik odabire onaj redak u kojem se nalazi piće kojeg želi izbrisati

13.Klikom na gumb izbriši  pojavljuje se poruka " Je ste li sigurni da želite izbrisati zadano piće iz baze?" , klikom na da piće se briše iz baze. Klikom na ne postupak se poništava.

### 2.5.3.1 Iznimke

### Registrirani korisnik

1.Ukoliko korisnik klikne na ažuriraj, obriši ili dodaj dobiva odgovarajuću poruku.

2.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku upozorenja.

### Vlasnik ili zaposlenik

1.Ukoliko korisnik klikne na obriši ili dodaj dobiva odgovarajuću poruku.

2.Ukoliko korisnik kod ažuriranja podataka o piću ostavi neko obavezno polje prazno dobiva poruku upozorenja.

3.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku upozorenja.

4.Ukoliko korisnik ažurira  piće koje već postoji (promijeni u naziv koji već postoji) dobiva poruku upozorenja

### Administrator

1.Ukoliko korisnik kod ažuriranja¸ ili dodavanja podataka o piću ostavi neko obavezno polje prazno dobiva poruku upozorenja.

2.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku upozorenja.

3.Ukoliko korisnik unese ili ažurira piće koje već postoji dobiva poruku upozorenja.

### 2.5.3.2 Dijagrami

Pomoću dijagrama slučajeva korištenja , aktivnost , slijeda i klasa prikazat ćemo kako se odvija komunikacija između korisnika i aplikacije , odnosno koje sve metode i svojstva mora imati aplikacija da  bi se prijava odvila bez pogrešaka.

### 2.5.3.2.1 Dijagram slučajeva korištenja

Crte koje idu iz korisnika prema slučajevima korištenja su jednake za sve korisnike , dok one crte koje idu zasebno od administratora, vlasnika i zaposlenika prema slučajevima korištenja vrijede samo za tu vrstu korisnika.

![Use case pregled pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/use%20case%20pregled%20pi%C4%87a.png)

### 2.5.3.2.2 Dijagram aktivnosti

![Dijagram aktivnosti Pregled pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Dijagram%20aktivnosti%20Pregled%20pi%C4%87a.png)

## 2.5.4 Model podataka

Model podataka za pregled pića sastoji se od 8 relacija. Prva relacija je korisnik ona nam je potrebna za povezivanje s ulogom. Na temelju relacije uloga korisniku se omogućuje ili zabranjuje pristup operacijama dodavanja, brisanja i ažuriranja. Korisnik je povezan s relacijom pića preko relacija račun i narudžba kupca. Relacija pića nam je potrebna jer sadrži sve važne podatke o piću koji de prikazuju u formi. Ona je povezana s relacijom vrsta_pića koja sadrži naziv vrste pića, zatim je povezana s tablicom količina_pića koje predstavlja relaciju za vezu više prema više između tablica pića i količina(Jedno piće može dolaziti u više različitih količina(0.5l,1l,2l...) dok više različitih količina se može odnositi na više različitih pića).

![Era model pregled pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/DodavanjePi%C4%87a.png)


## 2.5.5 Poslovna pravila i Preduvjeti

Korisnik mora biti prijavljen kao administrator da bi mogao ažurirati, dodavati i brisati pića

Korisnik mora biti prijavljen kao vlasnik ili zaposlenik da bi mogao ažurirati pića

Korisnik ne može pretraživati piće koje ne postoji u bazi pića

Korisnik ne može ažurirati , niti dodati novo piće koje ima isti naziv i ostale podatke kao i piće koje se nalazi već u bazi 

## 2.5.6 Rezultirajuća stanja

Informiranje o piću , njegovom izgledu i cijeni

Mogućnost dodavanja novih pića , njihovog ažuriranja ili brisanja

Pretraživanje prema različitim kriterijima

## 2.5.7 Podatkovni skup

Atribut | Tip podataka | Obavezni podatak |
------ | ----- | ----------- |
Naziv | string | da | 
Količina | int | da | 
Postotak alkohola | int | da | 
Vrsta pića | enumeracija Vrsta | ne | 
Proizvođač | string | da | 
Opis | string | da | 
Slika| string | da | 


### Registrirani korisnik

1.Ukoliko korisnik klikne na ažuriraj, obriši ili dodaj dobiva poruku "Nemate ovlasti da izvršite ove operacije!.

2.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku "Ne postoji piće s navedenim karakteristikama ili nazivom!".

### Vlasnik ili zaposlenik

1.Ukoliko korisnik klikne na obriši ili dodaj dobiva  poruku "Nemate ovlasti da izvršite ove operacije!".

2.Ukoliko korisnik kod ažuriranja podataka o piću ostavi neko obavezno polje prazno dobiva poruku "Niste popunili sva obavezna polja!".

3.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku "Ne postoji piće s navedenim karakteristikama ili nazivom!".

4.Ukoliko korisnik ažurira  piće koje već postoji (promijeni u naziv koji već postoji) dobiva poruku upozorenja "Piće s ovim karakteristikama i nazivom već postoji!".

### Administrator

1.Ukoliko korisnik kod ažuriranja¸ ili dodavanja podataka o piću ostavi neko obavezno polje prazno dobiva poruku "Niste popunili sva obavezna polja!".

2.Ukoliko korisnik kod pretraživanja unese nepostojeći naziv dobiva poruku "Ne postoji piće s navedenim karakteristikama ili nazivom!".

3.Ukoliko korisnik unese ili ažurira piće koje već postoji dobiva poruku "Piće s ovim karakteristikama i nazivom već postoji!".


## 2.5.9 Ekrani

Pregled pića 

![Pregled pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Pregled%20pi%C4%87a.png)

Ažuriranje pića

![Ažuriranje pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/A%C5%BEuriraj%20pi%C4%87a.png)

Dodavanje pića

![Dodavanje pića](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Dodavanje%20pi%C4%87a.png)

# 2.6 Dijagram klasa 

![Dijagram klas](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/DijagramKlasa.png)

# 2.7 ERA model

ERA model aplikacije se sastoji od 17 relacija. Prva relacija je korisnik. Ona sadrži sve podatke koji su važni o korisniku i koji su potrebni za registraciju. Relacija korisnik je povezana s ulogom na temelju koje se određuju ovlasti koje ima korisnik. Osim s relacijom uloga korisnik je povezan i s relacijom recenzije koja sadrži sve potrebne informacije za recenziju, zatim s relacijom raspored_rada na temelju koje se određuje raspored rada i s relacijom račun koja sadrži sve informacije koje su potrebne za izdavanje računa. Zatim imamo relaciju piča koja sadrži sve informacije o pićima. Ona je povezana s relacijom proizvođač koji sadrži informacije o proizvođaču pića , zatim s tablicom količina_pića koja predstavlja relaciju za složenu vezu između relacija količina i pića . Osim navedenih tablica relacija pića je još povezana s relacijom vrsta pića i narudžba_dobavljača koja je opet relacija za vezu između dobavljača i pića. Narudžba_dobavljača je povezana s relacijom narudžba koja sadrži sve potrebne informacije za narudžbu. Narudžba je povezana s relacijom dobavljač koja sadrži sve važne informacije o dobavljaču . Obje relacije su povezane s relacijama grad i država koje sadrže gradove i države. Relacija narudžba je povezana s relacijom način_plačanja koji sadrži podatke o načinu plaćanja. Posljednja relacija je narudžba_kupca koja predstavlja relaciju za vezu više prema više za relaciju račun i pića-

![Era model](https://raw.githubusercontent.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/master/Documentation/Era%20model.png)

# 3 Produkcijska i razvojna okolina

## 3.1 Upute za instalaciju

Nakon preuzimanja projekta sa Githuba u mapi "Software\Release" treba pokrenuti "setup".Nakon uspješne instalacije na desktopu se kreira ikona i program je spreman za korištenje

## 3.2 Podaci za testiranje
Korisničko ime | Lozinka | Uloga| E-mail(za testiranje zaboravljene lozinke)|
------ | ----- | ----------- |-----------------------|
lukalukic | Programskoi | Registrirani korisnik | - |
ivanaivanic |registrirani korisnik | Registrirani korisnik | - |
karlokarlovic | zaposlenik |Zaposlenik | -|
majamajic | zaposlenik | Zaposlenik | -|
josipjosipovic | vlasnik | Vlasnik | -|
barbarabaric | administrator | Administrator | -|
lukalukic| Programskoin | Registrirani korisnik | lukalukic999333666@gmail.com (lozinka je Programskoin)