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

**Recenzije **-Korisnik daje ocjenu ovisno o zadovoljstvu s pruženom uslugom

## 1.2.3 Karakteristike korisnika 

Aplikacija je predviđena za 4. grupe korisnika. To su : vlasnik , administrator, zaposlenik , korisnik( osoba koja koristi usluge koje nudi kafić). 

**Vlasnik**- ima najveće ovlasti , ima pristup svim dijelovima aplikacije .Mijenja cijenu , upravlja narudžbama i ostalim dijelovima aplikacije. 

**Administrator** - zadužen je za funkcionalnost aplikacije , ima pristup svim dijelovima aplikacije ali nema sve ovlasti (  ne može mijenjati cijenu proizvoda , ne može promijeniti  narudžbe) 

**Zaposlenik** - može naručivati proizvode od dobavljača , planirati radno vrijeme , pregledati sva pića u ponudi , čitati recenzije i potvrditi kada je neka narudžba izvršena

**Korisnik**- ima mogućnost kreiranja recenzija , pregleda pića u ponudi i naručivanja pića

## 1.2.4 Ograničenja
Kao i svugdje u životu moramo poštovati određene zakone koji bi bili ograničenja na našu aplikaciju. Neki od tih zakona su GDPR odredbe koja regulira obradu osobnih podataka i slobodno kretanje takvih podataka. Moramo osigurati kako bi na pravilan način zaštitili pojedinca, informirati ga u vezi obrade njihovih podataka, biti transparetni u našem korištenju njihovih podataka.
Također je tu i zakon o fiskalizaciji koji nam govri kako mora izgledati postupak fisksalizacije u prometu gotovinom, ko su sve obvezni fislalizacije, sam sadržaj računa za provedu fiskalizacjie, vođenje evidencije, provedbom postupka fiskalizacije, plaćanja između obeveznika fiskalizacije.
Ti zakoni uz ostale zakone u samom prometovanju kafića predstavlaju neka ograničenja prema kojima moramo daljne modelirati našu aplikaciju.

# 1.3. Funkcionalni zahtjevi
Oznaka | Naziv | Kratki opis |
------ | ----- | ----------- |
F01 | Registracija| Za pristup aplikaciji potrebna je autentifikacija korisnika .Da bi se mogao prijaviti prvo mora izraditi korisnički račun . Registracija je nužna kako bi mogao pristupiti aplikaciji. | Marko Vresk
F02 | Login  | Nakon što se registrira korisnik se prijavljuje u aplikaciju korištenjem korisničkog imena i lozinke koju je definirao kod registracije. | Marko Vresk
F03 | Cjenik-pregled pića u ponudi |forma u kojoj imamo pregled svih pića u ponudi i nekih osnovnih informacija o tom piću , mogućnost ažuriranja cijena i opisa proizvoda. Zatim možemo pregledati narudžbe za određeni proizvod od strane kupaca i dobavljača. Neke od tih funkcionalnosti će biti ograničene ovisno o ulozi kojom se prijavimo. | Marko Vresk
F04 | Pregled Narudžbi |Prikaz svih narudžbi zaprimljenih od korisnika i prikaz svih narudžbi od dobavljača koje kafić mora obraditi i koje su već obrađene. | David Krhač
F05 | Dobavljači | Prikaz i mogućnost pretraživanja dobavljača po različitim kriterijjima.| David Krhač
F06 | Recenzije i prijedlozi |Obavijesti i prijedlozi koje bi aplikacija primala od ljudi.| David Krha
F07 | Mogućnost naručivanja (Naruči) |Korisniku se omogućuje naručivanje pića , pri tome korisnik mora odabrati količinu i koje piće želi.| Karlo Ipša
F08 | Statistika |Prikaz količine prodanih proizvoda u nekom razdoblju .| Karlo Ipša
F09 | Raspored rada |Obavijesti i mogućnost kreiranja rasporeda rada.| Karlo Ipša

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


