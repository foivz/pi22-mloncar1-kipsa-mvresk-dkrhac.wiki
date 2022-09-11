 ### VIK
***

## Informacije o projektu

VIK je projekt kojem je cilj objediniti sve funkcionalnosti koje su potrebne nekom kafiću kako bi maksimalno povećao kvalitetu usluge i profit vlasnika. Omogućuje interakciju između više ljudi ovisno o ulozi kojom se prijave u aplikaciju.

 ###  Članovi tima:

 * Karlo Ipša
 * David Krhač
 * Marko Vresk


***

## Opis aplikacijske domene

 Ovaj projekt je orijentiran na izradu aplikacije koja će obuhvatiti osnovne funkcionalnosti koje su potrebne nekom kafiću za uspješno poslovanje. Funkcionalnosti ove aplikacije će ovisiti o ovlastima koje ima neka osoba. Ovlasti koje će biti moguće su : vlasnik , administrator, zaposlenik , korisnik. Ovisno o tim ovlastima određeni dijelovi aplikacije će biti dostupni različitim korisnicima. Nakon što se prijavimo kao vlasnik imat ćemo mogućnost pregleda osnovnih informacija o pićima koja su u ponudi i ažuriranje cijena ili informacija o proizvodu. Zatim ćemo moći pregledati statistiku (npr. broj proizvoda prodanih u nekom određenom razdoblju), kreirati raspored rada ili promijeniti raspored rada, pregled narudžbi od kupaca i dobavljača , pregled recenzija , mogućnost dodavanja novih dobavljača, njihovog brisanja ili ažuriranja. . Kad se prijavimo kao  zaposlenik imat ćemo mogućnost pregleda ponude pića i mogućnost narudžbe nekog pića od dobavljača , imat ćemo mogućnost pregleda svih trenutnih narudžbi kupaca i naših trenutnih narudžbi prema dobavljačima, kreiranje i pregled rasporeda rada , pregled recenzija i mogućnost potvrde da je narudžba isporučena i izdavanje računa za tu narudžbu koji se onda šalje na mail od kupca. Kad se prijavimo kao kupac moći ćemo pregledati ponudu pića , moći ćemo naručiti neko piće i imat ćemo mogućnost pisanja recenzija i prijedloga. Kad se prijavimo kao administrator sve mogućnosti aplikacije su nam dostupne. Kad je neka narudžba odobrena informacije se šalju na mail kupca. 

***

## Članovi tima i njihove funkcionalnosti

Oznaka | Naziv | Kratki opis |
------ | ----- | ----------- |
F01 | Registracija| Za pristup aplikacija potrebna je registracija kako bi se korisnik aplikacije autentificirao. Kod registracije potrebno je navesti ime , prezime, e-mail adresu, adresu , kontakt broj ,korisničko ime i lozinku. Sljedeći korak nakon registracije je prijava. | Marko Vresk
F02 | Login  | Nakon što se registrira korisnik se prijavljuje u aplikaciju korištenjem korisničkog imena i lozinke koju je definirao kod registracije. Ukoliko je korisnik zaboravio lozinku , klikom na zaboravljena lozinka dobiva novu lozinku na mail kojeg je naveo kod registracije. | Marko Vresk
F03 | Početna stranica |Nakon prijave ovo je početna stranica koja predstavlja izbornik.  S početne stranice možemo ići (klikom na odgovarajući naziv iz izbornika) na pregled pića, naruči, pregled narudžbi i dobavljača, raspored rada, recenzije i statistike. Neke od tih opcija će biti onemogućene ovisno o pravima koje ima prijavljeni korisnik.  | Marko Vresk
F04 | Pregled pića u ponudi |Ovdje možemo saznati neke osnovne informacije o piću i njegovom izgledu. Možemo pretraživati bazu pića prema određenim kriterijima. Prijavom kao administrator možemo dodavati nova pića u ponudu, izbaciti pića iz ponude ili ažurirati informacije o pićima. | Marko Vresk
F05 | Pregled Narudžbi |Mogućnost odabira dobavljača i pića iz baze podataka. Na temelju tog odabira prikazuju se sve narudžbe koje su izvršene i čije izvođenje je u tijeku pri tome se te narudžbe prikazuju odvojeno za dobavljače i narudžbe koje su naručili korisnici. Te narudžbe se mogu sortirati prema datumu. Ovdje također postoji mogućnost naručivanja pića od dobavljača klikom na gumb naruči gdje se onda otvara nova forma gdje se specificiraju  informacije o količini i vrsti proizvoda. Također zaposlenici nakon što obave dostavu imaju mogućnost izdavanja računa i prebacivanja narudžbe iz faze u tijeku u izvršene narudžbe. Ona pića kojih nema dovoljno označena su drugom bojom i to je znak da ih je potrebno naručiti od dobavljača. | David Krhač
F06 | Dobavljači | Mogućnost pretraživanja dobavljača po različitim kriterijima. Prikaz svih dobavljača i osnovnih informacija o tim dobavljačima zajedno s slikom. Također imamo mogućnost za prikaz baze podataka sa svim pićima koje nude ti dobavljači i baze podataka za sve narudžbe koje su u izvedbi s tim dobavljačima. Ova mogućnost je namijenjena za zaposlenike i vlasnike. | David Krhač
F07 | Recenzije i prijedlozi |Mogućnost kreiranja , brisanja ili ažuriranja recenzije. Svaki korisnik će imati mogućnost pregleda svojih recenzija i davanje ocijene za neku izvršenu uslugu u skali od 1 do 5 ovisno o tome koliko je zadovoljan pruženom uslugom. Recenzije će biti vidljive na početnoj stranici aplikacije.| David Krha
F08 | Mogućnost naručivanja (Naruči) |Korisniku se omogućuje naručivanje pića .Korisnik ima mogućnost odabira vrste pića količine, načina plaćanja.Treba navesti adresu dostave ,e-mail ili kontakt .Nakon što unese sve potrebne podatke ima mogućnost klika na gumb naruči, pri tome mu se račun šalje na e-mail. Klikom na dodaj narudžba se stavlja u bazu podataka i korisnik ima mogućnost naručivanja druge vrste pića.| Karlo Ipša
F09 | Statistika |Mogućnost odabira određenog pića iz baze podataka i grafički prikaz prodaje tog proizvoda kroz dane u tjednu. Mogućnost prikaza godišnje prodaje kroz mjesece. Prikaza prodaje određene vrste pića kroz različita vremenska razdoblja. Ovaj dio je namijenjen samo za vlasnike kafića.| Karlo Ipša
F10 | Raspored rada |Mogućnost kreiranja rasporeda rada. Baza podataka sa svim zaposlenim i njihovim rasporedom rada. Ukoliko raspored rada ne odgovara nekom od zaposlenih imaju mogućnost slanja maila nadređenoj osobi za raspored. Nadređene osobe (vlasnici) imaju mogućnost ažuriranja, brsianja i kreiranja rasporeda rada, dok zaposlenici imaju mogućnost pregleda rada i slanja maila ukoliko im ne odgovara.| Karlo Ipša
***

## Tehnologije i oprema
Microsoft Visual Studio za izradu same aplikacije i povezivanje s bazom podataka.
Microsoft SQL Server Managment Studio - za izradu potrebnih baza podataka
Visual Paradigm -za izradu potrebnih dijagrama
Microsoft Word - za pisanje dokumentacije

## Sadržaj

[1.Projektna dokumentacija](https://github.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/wiki/Projektna-dokumentacija)

[2.Tehnička dokumentacija](https://github.com/foivz/pi22-mloncar1-kipsa-mvresk-dkrhac/wiki/Tehni%C4%8Dka-dokumentacija)

