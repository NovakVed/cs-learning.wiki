<!---
SADRŽAJ
-->
# Povijest promjena

| Ime | Prezime | Razlog promjene | Verzija |
|  ------------- | ------------- | ------------- | ------------- |
| Marko | Črepinko | Inicijalna izrada | 1.0 |
| Luka | Padežanin | Dodvanje sadržaja nakon sastanka | 1.1 |
| Vedran | Novak | Dodvanje sadržaja nakon sastanka | 1.2 |

# Sadržaj
1. [Uvod](#1-uvod)  
1.1 [Korisnički zahtjevi](#11-korisni%C4%8Dki-zahtjevi)  
1.2 [Arhitektura sustava](#12-arhitektura-sustava)  
1.3 [Svrha](#13-svrha)  
1.4 [Namijenjeni čitatelji](#14-namijenjeni-%C4%8Ditatelji)  
1.5 [Reference](#15-reference)  
1.6 [Pregled specifikacija](#16-pregled-specifikacija)  
1.7 [Pregled definicija ključnih riječi i akronima](#17-pregled-definicija-klju%C4%8Dnih-rije%C4%8Di-i-akronima)
2. [Opis sustava E-learning](#2-opis-sustava-e-learning)  
2.1 [Definicija sustava](#21-definicija-sustava)    
2.2 [Vrste uloga korisnika sustava](#22-vrste-uloga-korisnika-sustava)  
2.3 [Ciljevi](#23-ciljevi)    
2.4 [Primjena](#24-primjena)   
2.5 [Opis sučelja sustava](#25-opis-su%C4%8Delja-sustava)   
3. [Funkcionalni i nefunkcionalnih zahtjevi](#3-funkcionalni-i-nefunkcionalnih-zahtjevi)   
3.1 [Zajednička funkcionalnost](#31-zajedni%C4%8Dka-funkcionalnost)   
3.2 [Uloga Profesor](#32-uloga-profesor)  
3.3 [Uloga Student](#33-uloga-student)    
4. [Podatkovni zahtjevi](#4-podatkovni-zahtjevi)    
4.1 [Ulazni i izlazni skup podataka](#41-ulazni-i-izlazni-skup-podataka)  
4.2 [ERA model podataka](#42-era-model-podataka)  
5. [Dodatci](#5-dodatci)  
5.1 [Dodatak A - 1.1](#51-dodatak-a-11---wireframe)

<!---
POGLAVLJA
-->

<!---
Uvod
-->
# 1. Uvod


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cilj ovog projekta je izraditi "E-learning" sustav koji će omogućiti obrazovanje pojedinaca i grupa te testiranje usvojenog znanja. Također, ovaj projekt treba omogućiti obrazovnoj instituciji (ili osobi koja organizira obrazovanje) analitičke alate, kako bi bilo moguće pratiti napredak korisnika i njihovu uspješnost u usvajanju znanja. Ti analitički alati će pokazati i moguća poboljšanja u samim edukacijama i testovima.
Ovakvim softverom je moguće provesti obrazovanje na većem broju ljudi, uz relativno male troškove. E-learningom može upravljati i samo jedna osoba, dok broj polaznika nije ograničen. Također, nisu potrebni dedicirani prostori za obrazovanje, već edukacijama i testovima polaznici mogu pristupati i iz svojeg doma, sa radnog mjesta ili bilo koje druge lokacije.


## 1.1 Korisnički zahtjevi


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Djelatnicima obrazovne institucije, odnosno osobama zaduženima za obrazovanje drugih, stolnom administracijskom aplikacijom se omogućuje stvaranje edukacija i kontrolnih ispita. S druge strane, krajnji korisnici putem komplementarne stolne aplikacije mogu prolaziti edukacije koje su im dodijeljene, te rješavati testove kojima potvrđuju usvojeno znanje.

Administracijski dio aplikacije ima sljedeće funkcionalnosti:

* Tim 1: Prijava u aplikaciju - sigurnosni mehanizam kako bi samo ovlaštene osobe mogle uređivati edukacije.
* Tim 3: Unos tematskih cjelina (primjerice biologija, matematika, kemija).
* Tim 1: Unos pojedinih edukacija (primjerice za cjelinu biologija - sistematika biljaka, sistematika životinja, bilogija čovjeka, ljudski živčani sustav itd.).  
* Tim 2: Unos ispita vezanih uz pojedinu edukaciju (npr. ispit nakon pružene edukacije "ljudski živčani sustav"), ispit nakon cjeline biologija ili neovisni ispit.
* Tim 3: Pregled izvještaja - rezultati ispita po cjelini ili edukaciji, završene edukacije po cjelini ili po korisniku, pregled rezultata testova prema raznim kriterijima. 

Korisnički dio aplikacije ima sljedeće funkcionalnosti:

* Tim 1: Prijava u aplikaciju - sigurnosni mehanizam za potvrdu identiteta osobe koja prolazi edukaciju ili rješava testove.
* Tim 1: Prolaženje edukacija - čitanje tekstova, pregled slika i video sadržaja.
* Tim 2: Rješavanje ispita kojima korisnik potvrđuje usvojeno znanje.
* Tim 3: Ispis certifikata, tj. potvrde o završenoj edukaciji ili o usvojenoj tematskoj cjelini.


## 1.2 Arhitektura sustava


Arhitektura ovog informacijskog sustava se sastoji od administratorske stolne aplikacije, korisničke stolne aplikacije, web servisa i baze podataka koja pohranjuje sve podatke sustava.

![arhitektura sustava](https://user-images.githubusercontent.com/48280988/60755590-39ac3580-9ff2-11e9-927e-c24235eda0d4.png)

_Slika 1.- Arhitektura sustava_

Administratorska aplikacija (na slici - a) služi upravljanju cijelim informacijskim sustavom. Putem nje administratori unose elemente edukacija i ispita, dodjeljuju iste korisnicima te analiziraju rezultate obrazovanja svojih korisnika.
Korisnički dio aplikacije (b) služi pristupu edukacijama i ispitima. I krajnjim korisnicima su dostupni analitički alati, međutim samo za vlastite rezultate edukacija.
I administratorski i korisnički dijelovi aplikacije ovise o podacima koje dobivaju preko dijeljenog web servisa (c). Web servis podatke sprema u i dohvaća iz sigurne baze podataka. Takva arhitektura omogućava dijeljenu upotrebu istog informacijskog sustava s proizvoljnih lokacija, u bilo koje vrijeme.

## 1.3 Svrha


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovaj dokument predstavlja specifikaciju korisničkih zahtjeva _**E-learning**_ sustava za provođenje elektroničkog učenja. Cilj dokumenta je upoznati njegove čitatelje s definicijom, primjenom, ograničenjima, ciljevima i   zahtjevima sustava – posebno naglašavajući njegove funkcionalne, nefunkcionalne i podatkovne zahtjeve. 


## 1.4 Namijenjeni čitatelji


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovaj dokument namijenjen je sljedećim grupama čitatelja:  
* **Zaposlenici tvrtke CS Computer Systems d.o.o.**     
   - mentor na projektu Boris Babić
* **Nastavnici kolegija Programsko inženjerstvo Fakulteta organizacije i informatike**     
   - mentor na projektu Doc. dr. sc. Zlatko Stapić

* **Studenti kolegija _Programsko inženjerstvo_ Fakulteta organizacije i informatike**     
   - studenti Fakulteta koji sudjeluju u izradi programskog rješenja i pripadajuće dokumentacije 

* **Korisnici E-learning sustava za provođenje elektroničkog učenja** 
   - _profesori_, tj. edukatori koji unose obrazovni sadržaj u sustav, te koriste sustav za pružanje tog sadržaja studentima i provođenje provjera usvojenog znanja studenata
   - _studenti_, koji koriste sustav za pristupanje obrazovnom sadržaju te provjeru usvojenosti vlastitog  znanja stečenog iz obrazovnog sadržaja

## 1.5 Reference


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sadržaj ovog dokumenta usklađen je sa sljedećim izvorima:

* **Prijedlog izgleda grafičkog korisničkog sučelja programskog rješenja**
     - **[1] Wireframe**, predočava vizualni dizajn korisničkog sučelja programskog rješenja te opisuje funkcionalnosti sučelja – dostupan na poveznici https://github.com/foivz/r190CS/files/3239022/Wireframe.pdf (24.06.2019.) te kao dodatak A - 1.1

* **Prijedlog izgleda grafičkog korisničkog sučelja programskog rješenja**
     - **[2] Sustav E-learning**, dokument priložen od strane mentora Borisa Babića i profesora Zlatka Stapića, koji opisuje funkcionalnosti koje sustav Elearning mora ispunjavati te podjelu zadataka studentima koji sudjeluju u izradi sustava – dostupan na poveznici https://github.com/foivz/r190CS/files/3321549/Sustav.Elearning.docx (24.06.2019.)

## 1.6 Pregled specifikacija

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sadržaj ovog dokumenta organiziran je u sljedeća poglavlja:

* **Uvod** – uvodi čitatelja u opis i sadržaj ovog dokumenta 

* **Opis sustav E-learning** – čitatelju predstavlja sustav E-learning kroz njegovu definiciju, definiciju vrsta uloga korisnika sustava, ciljeve i primjenu 

* **Funkcionalni  i nefunkcionalnih zahtjevi** – specificira popis i definiciju funkcijskih i nefunkcijskih zahtjeva sustava, podijeljenih prema dvjema glavnim vrstama korisnika sustava, pomoću opisa slučajeva korištenja 

* **Podatkovni zahtjevi** – specificira podatkovne zahtjeve sustava putem ERA modela podataka i njegovog opisa

* **Dodatci** – dokumenti priloženi kao dodatan izvor informacija za specifikaciju korisničkih zahtjeva

## 1.7 Pregled definicija ključnih riječi i akronima

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovo potpoglavlje donosi pregled definicija ključnih riječi i akronima korištenih u ovom dokumentu.


**_E-learning sustav_** – sustav na kojeg se odnosi ovaj dokument. Sinonimi u tekstu: _sustav, aplikacija_.

**_Programsko rješenje_** – odnosi se na konačni programski proizvod koji predstavlja implementaciju sustava. Obuhvaća cjelovitu stolnu aplikaciju, čije se funkcionalnosti dijele na stolnu administracijsku i korisničku aplikaciju, čijim različitim funkcionalnostima korisnici pristupaju prijavom u sustav putem različitih uloga _profesor_, odnosno _student_


**_Stolna administracijska aplikacija_** – odnosi se na dio programskog rješenja sustava putem kojeg su dostupne funkcionalnosti karakteristične za korisničku ulogu _profesor_


**_Stolna korisnička aplikacija_** – odnosi se na dio programskog rješenja sustava putem kojeg su dostupne funkcionalnosti karakteristične za korisničku ulogu _student_


**_Korisnik profesor_** – pojam se odnosi na pojedince i obrazovne institucije koji stvaraju obrazovni sadržaj pomoću sustava, tj. na korisnike koji se u sustav prijavljuju s ulogom _profesora_. Sinonimi u tekstu: _profesor, korisnik s profesorskom ulogom, edukator / i, nastavnik, administrator_.


**_Korisnik student_** – pojam se odnosi na pojedince i grupe korisnika koji koriste sustav za obrazovanje, tj. na korisnike koji se u sustav prijavljuju s ulogom _studenta_. Sinonimi u tekstu: _student / i, korisnik sa studentskom ulogom_.


**_SUBP_** – akronim za _Sustav za upravljanje bazom podataka_


**_Wireframe_** – odnosi se na skicu izgleda grafičkog korisničkog sučelja (_GUI_) aplikacije


**_GUI_** – akronim za _Graphical User Interface_, odnosno za grafičko korisničko sučelje



<!---
Opis sustav E-learning
-->
# 2. Opis sustava E-learning

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovo poglavlje čitatelju predstavlja definiciju, definiciju vrsta uloga korisnika sustava, ciljeve i primjenu E-learning sustava, te sučelja pomoću kojih sustav komunicira sa svojom okolinom.

## 2.1 Definicija sustava

**_E-learning_** je informacijski sustav za provođenje elektroničkog učenja putem stolne aplikacije, čije se funkcionalnosti dijele na stolnu administracijsku aplikaciju i stolnu korisničku  aplikaciju. 

## 2.2 Vrste uloga korisnika sustava

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sustav će koristiti dvije vrste korisnika podijeljene prema ulogama _Profesor_ i _Student_:


**_Uloga Profesor_**  
   - korisnici koji se u sustav prijavljuju putem ove uloge, pristupaju funkcionalnostima _stolne administracijske aplikacije_ – koje su opisane u poglavlju 3.2.  
   - uloga se odnosi na sve korisnike koji predstavljaju samostalne pojedince ili pojedince obrazovnih institucija, koji organiziraju obrazovanje putem sustava

**_Uloga Student_**    
   - korisnici koji se u sustav prijavljuju putem ove uloge, pristupaju funkcionalnostima _stolne korisničke aplikacije_ – koje su opisane u poglavlju 3.3.  
   - uloga se odnosi na sve korisnike koji predstavljaju pojedince koji koriste sustav za vlastito obrazovanje, tj. koji koriste obrazovni materijal koji im je pružen pomoću sustava  

## 2.3 Ciljevi

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ciljevi sustava su sljedeći:
* Omogućiti obrazovnoj instituciji, ili pojedincu, sustav za stvaranje i pružanje obrazovnog materijala pomoću stolne administracijske aplikacije   

* Omogućiti obrazovnoj instituciji, ili pojedincu, koja/i organizira obrazovanje analitičke alate za praćenje napretka korisnika obrazovanja i testiranje usvojenog znanja korisnika pomoću stolne administracijske aplikacije  

* Omogućiti obrazovanje pojedinaca, ili grupa korisnika, putem sustava za elektroničko učenje pomoću stolne korisničke aplikacije  

* Omogućiti provjeru znanja pojedinaca, ili grupa korisnika, iz obrazovnog materijala pruženog putem sustava za elektroničko učenje pomoću stolne korisničke aplikacije  

* Omogućiti praćenje napretka pojedinaca, ili grupe korisnika, u njihovom obrazovanju pomoću stolne korisničke aplikacije  

## 2.4 Primjena

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primjena sustava proizlazi neposredno iz njegovih ciljeva. Korisnici će koristiti sustav za provođenje elektroničkog učenja putem stolne aplikacije. Profesori, tj. pojedinci, ili obrazovne institucije, koji pružaju obrazovni sadržaj, koristit će sustav za unos sadržaja u sustav, njegovo uređivanje i prezentaciju u obliku edukacija. Također, moći će provoditi ispite znanja nad studentima, tj. korisnicima njihovog obrazovnog sadržaja – sustav im omogućuje izradu ispita te praćenje rezultata studenata na kreiranim i provedenim ispitima. Sustav podupire praćenje napretka studenata prema nekoliko kriterija koji su opisani u specifikaciji funkcionalnih zahtjeva. 


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Studenti će sustav koristiti za pristup i praćenje obrazovnog sadržaja, polaganje ispita iz pojedinih područja gradiva te za praćenje vlastitog napretka kroz obrazovanje. Također, moći će ispisati potvrdu o položenim dijelovima gradiva u obliku certifikata. Sve će mogućnosti sustava korisnicima biti dostupne kroz korisničko sučelje stolne aplikacije. 

### 2.4.1 Pogodnosti korisnika _profesora_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Uporabom E-learning sustava, korisnici koji stvaraju obrazovni sadržaj moći će:

* Imati potpunu kontrolu nad upravljanjem i uređivanjem obrazovnog sadržaja kojeg pružaju putem sustava 
 
* Koristiti brojne mogućnosti korisničkog sučelja _stolne administracijske aplikacije_ za uređivanje obrazovnog sadržaja – prvenstveno njegove strukture i prezentacije  

* Pregledavati sav sadržaj kojeg su stvorili  

* Imati potpunu kontrolu nad provođenjem ispita znanja  

* Koristiti brojne mogućnosti korisničkog sučelja _stolne administracijske aplikacije_ za uređivanje sadržaja, strukture i prezentacije ispita znanja  

* Pratiti napredak studenata putem analitičkih alata i koristiti te podatke za unaprjeđenje obrazovnog materijala

### 2.4.2 Pogodnosti korisnika _studenta_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Uporabom E-learning sustava, korisnici obrazovnog sadržaja moći će:

* Ostvariti pristup brojnim obrazovnim sadržajima, razvrstanima na razumljiv način  

* Imati potpunu kontrolu nad tokom svog obrazovanja   

* Na fleksibilan način pregledavati obrazovni sadržaj koji im je pružen putem sustava – fleksibilnost se očitava u tome što će korisnik moći pristupati sadržaju kada i kako njemu odgovara, dokle god ima pristup sustavu  

* Provjeravati svoje znanje putem ispita znanja i pratiti svoj napredak na ispitima  

* Koristiti službene potvrde dostupne putem sustava u obliku certifikata kao potvrde usvojenog znanja  

## 2.5 Opis sučelja sustava 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U ovom su potpoglavlju nabrojena i opisana sučelja kojima sustav ostvaruje komunikaciju sa svojom okolinom radi ispunjenja zahtijevanih funkcionalnosti.

### 2.5.1 Korisnička sučelja 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Izgled i opis korisničkih sučelja dostupni su u dodatku [**_A - 1.1_**](https://github.com/foivz/r190CS/wiki/Dokumentacija-sustava-eLearning#51-dodatak-a-11---wireframe), stoga ovdje neće biti ponovno navedeni.

### 2.5.2 Sklopovska sučelja

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sustav će kroz svoj rad biti u interakciji sa sljedećim vanjskim sklopovljem putem programskih sučelja operacijskog sustava na kojem će biti instalirano programsko rješenje sustava:

* **_Računalo profesora_**  - osobno računalo profesora ili računalo obrazovne institucije koji koriste sustav za pružanje obrazovnog sadržaja. Sustav će na tom računalu biti dostupan putem administratorske stolne aplikacije   

* **_Računalo studenta_** - osobno računalo pojedinca koji pristupa obrazovnom sadržaju dostupnog putem sustava u cilju vlastite naobrazbe. Sustav će na tom računalu biti dostupan putem korisničke stolne aplikacije  

* **_Internet_** – putem kojeg je omogućeno dohvaćanje podataka iz udaljene centralizirane baze podataka u svrhu dohvata obrazovnog sadržaja ili pohrane istog u bazu podataka  

* **_Web servis_** – predstavlja serversko računalo na kojem je instalirana udaljena centralizirana baza podataka

### 2.5.3 Programska sučelja

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sustav će kroz svoj rad biti u interakciji sa sljedećim vanjskim softverom:

* **_Operacijski sustav MS Windows_** – sustav će biti implementiran u **_MS .Net_** razvojnom okruženju koje izvorno podržava programska sučelja prema operacijskom sustavu. U implementaciji programskog rješenja koristiti će se aktualna verzija navedenog razvojnog okruženja, tj. verzija **_4.8_**. Službena dokumentacija razvojnog okruženja dostupna je na poveznici  https://docs.microsoft.com/en-us/dotnet/ (24.06.2019.)  

* **_SUBP_** – sustav će za dohvaćanje podataka iz te spremanje podataka u bazu podataka biti u interakciji s njezinim sustavom za upravljanje. Tu komunikaciju ostvaruje putem **_MS .Net Entity Framework_** okvira i pripadajućih sučelja za rad s bazom podataka. U implementaciji programskog rješenja koristiti će se aktualna verzija navedenog okvira, tj. verzija **_6_**. Službena dokumentacija razvojnog okruženja dostupna je na poveznici  https://docs.microsoft.com/en-us/ef/ (24.06.2019.)  


<!---
Funkcionalni i nefunkcionalnih zahtjevi
-->
# 3. Funkcionalni i nefunkcionalnih zahtjevi

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U ovom su poglavlju definirani i opisani funkcionalni i nefunkcionalni zahtjevi sustava. Funkcionalni su zahtjevi, odnosno funkcionalnosti sustava, podijeljeni u dvije velike skupine, prema dvjema vrstama uloga korisnika sustava - uz dodatak funkcionalnosti Prijave u sustav koja je zajednička za obje vrste uloga. U opisu svake funkcionalnosti, nalazi se i opis nefunkcionalnih zahtjeva koji su vezani uz pojedinu funkcionalnost. Na kraju ovog poglavlja nalazi se i popis svih ulaznih i izlaznih podataka koje sustav koristi, odnosno stvara. Radi preglednosti ovog dokumenta, funkcionalnosti sustava opisane su svaka na posebnoj stranici pa su ovdje samo priložene poveznice do tih stranica

## 3.1 Zajednička funkcionalnost

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost opisana u ovom potpoglavlju odnosi se na obje vrste uloga korisnika sustava.

### [3.1.1 Prijava u aplikaciju](https://github.com/foivz/r190CS/wiki/3.1.1-Prijava-u-aplikaciju)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost prijave služi za autentikaciju korisnika aplikacije. Mogući rezultati ove funkcionalnosti su ili uspješna prijava ili promjena korisničkih podataka korisniku koji je zaboravio svoju kombinaciju korisničkog imena i lozinke.

<hr>

## 3.2 Uloga Profesor

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U ovom su potpoglavlju opisani funkcionalni i nefunkcionalni zahtjevi karakteristični za vrstu uloge korisnika sustava **_Profesor_**. Također, kao što je i ranije rečeno u opisu uloge, ove se funkcionalnosti također odnose na _stolnu administratorsku aplikaciju_.

### [3.2.1 Unos tematskih cjelina](https://github.com/foivz/r190CS/wiki/3.2.1-Unos-tematskih-cjelina)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Profesor se prijavljuje u sustav. Nakon prijave odabire unos tematskih cjelina gdje mu se omogućuje unos nove tematske cjeline. Profesor unosi naziv nove tematske cjeline ili izmjenjuje postojeću te potom sprema promjene. Ukoliko tematska cjelina s tim nazivom već postoji korisniku se ispisuje poruka o neuspjehu, u protivnom mu se ispisuje poruka o uspješnom stvaranju nove tematske cjeline.

### [3.2.2 Unos pojedinih edukacija](https://github.com/foivz/r190CS/wiki/3.2.2-Unos-pojedinih-edukacija)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovom se funkcionalnošću ostvaruje stvaranje novih edukacija i njihovog sadržaja, ili uređivanje postojećih edukacija i njihovih sadržaja. Nove se edukacije stvaraju u sklopu postojećih tematskih cjelina, a sve su mogućnosti dodavanja i uređivanja edukacija korisniku dostupne kroz grafičko sučelje.

### [3.2.3 Unos ispita](https://github.com/foivz/r190CS/wiki/3.2.3-Unos-ispita)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ova funkcionalnost omogućuje da korisnik sa dovoljno ovlasti (profesor) kreira ispit. Korisnik odabire tip ispita koji želi kreirati te nakon njegove kreacije se on automatski sprema u bazu podataka. Korisnik potom dobiva povratnu informaciju koja sadrži poruku kreacije.

<!---
PREGLED IZVJEŠTAJA
-->
### [3.2.4 Pregled izvještaja](https://github.com/foivz/r190CS/wiki/3.2.4-Pregled-izvje%C5%A1taja)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovom se funkcionalnošću korisniku s ulogom Profesor omogućuje uvid u napredak studenata u njihovom obrazovanju kroz sustav u obliku izvještaja. Korisniku sustav omogućuje uvid u rezultate ispita te pregled popisa edukacija koje su studenti uspješno položili. Nadalje, korisnik isključivo smije pristupiti podacima o napretku studenata i rezultatima ispita samo u vidu edukacija i ispita kojih je on vlasnik, tj. koje je on stvorio, ili ako mu je drugačije dopušteno.

<hr>

## 3.3 Uloga Student 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U ovom su potpoglavlju opisani funkcionalni i nefunkcionalni zahtjevi karakteristični za vrstu uloge korisnika sustava **_Student_**. Također, kao što je i ranije rečeno, ove se funkcionalnosti također odnose na _stolnu korisničku aplikaciju_.

### [3.3.1 Prolaženje edukacija](https://github.com/foivz/r190CS/wiki/3.3.1-Prola%C5%BEenje-edukacija)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ova funkcionalnost omogućuje pregled već stvorenih edukacija i njihovog sadržaja. Pregled sadržaja edukacija uključuje čitanje tekstualnog sadržaja te pregled slikovnih i video materijala. Pristup edukacijama služi korisniku kao priprema za polaganje ispita za određene edukacije.

### [3.3.2 Rješavanje ispita](https://github.com/foivz/r190CS/wiki/3.3.2-Rje%C5%A1avanje-ispita)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ova funkcionalnost omogućuje da korisnik provjeri svoje znanje rješavanjem ispita. Korisnik odabire ispit koji želi riješiti te nakon njegove predaje, on se automatski sprema u bazu podataka. Nakon čega korisnik dobiva povratnu informaciju koja sadrži rezultate predanog ispita.

### [3.3.3 Ispis certifikata](https://github.com/foivz/r190CS/wiki/3.3.3-Ispis-certifikata)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ova funkcionalnost omogućuje pregled i ispis certifikata za određenu tematsku cjelinu ili edukaciju. Ispis certifikata uključuje odabir određene tematske cjeline ili edukacije, a potom čitanje sadržaja iz baze podataka relevantnog za certifikat. Ispis certifikata za korisnika znači ispis službene potvrde o položenim ispitima za određenu tematsku cjelinu ili edukaciju.

<!---
Podatkovni zahtjevi
-->
# 4. Podatkovni zahtjevi

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U ovom su poglavlju definirani i opisani ulazni i izlazni podaci sustava te ERA model podataka sustava.

## 4.1 Ulazni i izlazni skup podataka

| Ime | Prezime | Razlog promjene | Verzija |
|  ------------- | ------------- | ------------- | ------------- |
| Krešimir | Ćurić | Inicijalno stvaranje | 1.0. |

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ulazni i izlazni skupovi podataka predstavljaju one podatke koje sustav razmijenjuje s okolinom pomoću svojih sučelja. Sučelja sustava pobrojana su i opisana u poglavlju 2.5, stoga će ovdje biti predstavljeni konkretni skupovi podataka koje sustav razmijenjuje pomoću tih sučelja - sa svojim korisnicima i bazom podataka. Ulazni i zlazni skupovi podataka podijeljeni su prema funkcionalnostima sustava opisanima u 3. poglavlju.

## 4.1.1 Ulazni skup podataka sustava

### Registracija
| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Podaci za registraciju|Email, korisničko ime i lozinka|Standardni ulaz korisnika|Forma za registraciju|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu registracije|

#### Format podataka
Email adekvatnog formata, korisničko ime smije imati najviše 12 znakova, a najmanje 2. Lozinka mora sadržavati najmanje 6 znakova od kojih su barem 2 znaka broj. Lozinka smije sadržavati najviše 20 znakova od kojih su najmanje dva znaka broj.

<hr>

### Prijava

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Podaci za prijavu|Email ili korisničko ime te pripadajuća lozinka|Standardni ulaz korisnika|Forma za prijavu|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu prijave|

#### Format podataka
Analogno podacima unesenim prilikom registracije.

<hr>

### Unos pojedinih edukacija

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Podaci o edukaciji|Pripadajući podaci o pojedinoj edukaciji. Primjerice: naslov, opis i sl..|Standardni ulaz korisnika|Forma za unos ili uređivanje edukacija|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu unosa ili promjene edukacije|
|Slike|Pripadujće slike pojedine edukacije|Standardni ulaz korisnika|Forma za unos ili uređivanje edukacija|Slikovne datoteke|MB|Kratka povratna poruka o ishodu unosa ili promjene edukacije|
|Video|Pripadujći videozapisi pojedine edukacije|Standardni ulaz korisnika|Forma za unos ili uređivanje videozapisa pojedine edukacije|Video datoteke|MB|Kratka povratna poruka o ishodu stvaranja ispita|

#### Format podataka
Naslovi smiju sadržavati maksimalno 50 znakova, a minimalno jedan znak. Opis edukacije smije sadržavati maksimalno 500 znakova, a najmanje jedan znak. Tekstovi edukacije smiju sadržavati maksimalno 20 000 znakova - primarno zbog ograničenja baze podataka. Maksimalna veličina slikovne datoteke je 1 MB. Dozvoljeni formati slikovne datoteke su: _.jpg_ te _.png_. Maksimalna veličina videozapisa jest 50MB. Dozvoljeni formati video datoteke su: .mp4.

<hr>

### Unos ispita

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Pitanje|Tekst pitanja na ispitu|Standardni ulaz korisnika|Forma za unos pitanja|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja ispita|
|Odgovor|Odgovor na pitanje ispita|Standardni ulaz korisnika|Forma za unos odgovora|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja ispita|
|Slike|Pripadujće slike pojedinog pitanja ispita|Standardni ulaz korisnika|Forma za unos ili uređivanje slika ispita|Slikovne datoteke|MB|Kratka povratna poruka o ishodu stvaranja ispita|
|Ostalo|Ostali pomoćni elementi poput strukturnih elemenata (naslova, graničnika i sl.)|Standardni ulaz korisnika|Forma za unos elementa|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja ispita|

#### Format podataka
Tekst pitanja smije sadržavati maksimalno 500 znakova. Odgovor na pitanje smije sadržavati maksimalno 20 000 znakova - gornja granica je visoka jer se uzima u obzir mogućnost esejskih odgovora. Format ostalih elemenata bit će specificiran prilikom njihovog dodavanja - još nisu poznati svi potrebni elementi. Maksimalna veličina slikovne datoteke je 1 MB. Dozvoljeni formati slikovne datoteke su: _.jpg_ te _.png_.

<hr>

## 4.1.2 Izlazni skup podataka sustava

### Pregled izvještaja

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Izvještaj|Pregled rezultata provjera znanja|Poslužitelj|Standardni izlaz korisnika koji nosi ulogu profesora|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o neuspješnosti ukoliko se ne mogu dohvatiti podaci. U regularnom slučaju ne ispisuje se nikakva završna poruka.|

#### Format podataka
Podaci su uglavnom u numeričkom obliku reprezentirajući broj bodova koje je pojedini korisnik ostvario na pojedinom ispitu. Gornja i donja ograničenja ovdje nije potrebno pobrojavati s obzirom da su definirana prilikom unosa istih.

<hr>

### Prolaženje edukacija

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Podaci edukacije|Tekstualni sadržaj edukacije. Razni edukativni članci i sl..|Poslužitelj|Standardni izlaz korisnika|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o neuspješnosti ukoliko se ne mogu dohvatiti podaci. U regularnom slučaju ne ispisuje se nikakva završna poruka.|
|Multimedijski sadržaji|Razni multimedijski sadržaji poput slika te video zapisa koji su tematski vezani za datu edukaciju.|Poslužitelj|Standardni izlaz korisnika|Multimedijalni zapisi|MB|Kratka povratna poruka o neuspješnosti ukoliko se ne može dohvatiti sadržaj. U regularnom slučaju ne ispisuje se nikakva završna poruka.|

#### Format podataka
Format podataka određen je granicama definiranim prilikom unosa istih (_Unos edukacija_).

<hr>

### Rješavanje ispita

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Pitanje|Tekst pitanja na ispitu|Poslužitelj|Standardni izlaz korisnika|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja ispita|
|Slike|Pripadujće slike pojedinog pitanja ispita|Poslužitelj|Standardni izlaz korisnika|Slikovne datoteke|MB|Kratka povratna poruka o ishodu stvaranja ispita|
|Ostalo|Ostali pomoćni elementi poput strukturnih elemenata (naslova, graničnika i sl.)|Poslužitelj|Standardni izlaz korisnika|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja ispita|

#### Format podataka
Format podataka određen je granicama definiranim prilikom unosa istih (_Unos ispita_).


<hr>

### Ispis certifikata

| Naziv | Opis | Izvor | Odredište | Domena | Mjerna jedinica | Završna poruka |
| ----- | ---- | ----- | --------- | ------ | ----------------| -------------- |
|Certifikat|PDF dokument koji služi kao potvrda o uspješnom polaganju tematske cjeline|Poslužitelj|Standardni izlaz korisnika|Svi alfanumerički znakovi|Broj znakova|Kratka povratna poruka o ishodu stvaranja certifikata|


#### Format podataka
Certifikat na sebi nosi naziv položene tematske cjeline, korisničko ime korisnika koji je uspješno položio tematsku cjelinu, datum te kratka poruka čestitka. Format svega pobrojenog definiran je prilikom unosa istih izuzev datuma koji je prikazan u formatu: DD.M.GGGG. (Dan, Mjesec, Godina) i kratke poruke čestitke koja se sastoji od alfanumeričkih znakova - poruka smije imati maksimalno 150 znakova.

<hr>

## 4.2 ERA model podataka

| Ime | Prezime | Razlog promjene | Verzija |
|  ------------- | ------------- | ------------- | ------------- |
| Marko| Črepinko | Inicijalno stvaranje | 1.0. |
| Marko| Črepinko | Nadopuna atributa u tablicama _Ispit_ i _KorisnikoviRezultatiIspita_. | 1.1. |

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pri izradi modela podataka, glavni nam je izazov predstavljao način na koji ćemo pohranjivati strukturu (izgled) i sadržaj pitanja, odgovora na pitanja, ispita te korisnikovih rezultate (odgovora na pitanja ispita) u bazu podataka. Odlučili smo se za opciju pohranjivanja serijaliziranih objekata u obliku kompresiranih XML dokumenata izravno u bazu. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Kao ključne entitete o kojima ćemo bilježiti podatke u bazi prepoznali smo: korisnike, ispite, ispitna pitanja, odgovore, edukacije i tematske cjeline kojima edukacije pripadaju, a njihova specifikacija proizlazi iz ulaza u i izlaza iz sustava opisanih u poglavlju 4.1.
Prikaz ERA dijagrama nalazi se na slici ispod, a njegovo objašnjenje sljedi u nastavku.  

![ERA_07 07_bez_komentara (korisnik)](https://user-images.githubusercontent.com/40691468/60772466-2df66700-a0f7-11e9-93e1-66e23b0e6764.png)
*_Slika 1 - ERA dijagram modela podataka_*

### 4.2.1 Opis entiteta ERA modela podataka
  
**_Kod opisa pojedinog entiteta opisani su samo najznačajniji atributi!_**
  
### Korisnik 
> **O korisnicima bilježimo osnovne podatke, a tipove korisnika razlikujemo prema njihovoj ulozi.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _id_  | Jedinstveni identifikacijski broj korisnika.  |
| _ulogaID_| Predstavlja vanjski ključ na tablicu _Uloga_, tj. jedinstveni identifikacijski broj uloge koja je pridružena korisniku. |

***

### Uloga
> **Sadrži opis prava pristupa podacima i ponašanja u sustavu koja su vezana uz pojedinu ulogu.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj uloge. |
| _opis_ |  Opis prava koja pripadaju pojedinoj ulozi. |

***

### TematskaCjelina
> **Sadrži podatke o tematskoj cjelini iz koje korisnik može polaziti edukacije te u konačnici polagati ispit znanja iz pojedine tematske cjeline.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj tematske cjelina. |
| _cijena_ | Predstavlja cijenu koju korisnik mora platiti kako bi mogao pristupiti svim edukacijama koje pripadaju nekoj tematskoj cjelini. |

***

### Edukacija
> **Sadrži podatke o edukaciji koju korisnik može polaziti te u konačnici polagati ispit znanja iz pojedine edukacije.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj edukacije. |
| _tematskaCjelinaID_ | Vanjski ključ na tablicu _TematskaCjelina_. Predstavlja identifikacijski broj tematske cjeline na koju se odnosi edukacija. |
| _xmlStrukturaEdukacijeComp_ | Serijalizirani objekt (pohranjen u obliku kompresiranog XML dokumenta) koji opisuje strukturu i sadržaj edukacije. |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika koji je stvorio (kreirao) edukaciju. |

***

### PracenjeTematskeCjeline
> **Sadrži podatke o korisnikovom napretku kroz gradivo obuhvaćeno nekom tematskom cjelinom.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _tematskaCjelinaID_ | Vanjski ključ na tablicu _TematskaCjelina_. Predstavlja identifikacijski broj tematske cjeline o kojoj se bilježi korisnikov napredak. |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika čiji se napredak kroz tematsku cjelinu _tematskaCjelinaID_ prati. |
| _datumKupljeno_ | Predstavlja datum kada je korisnik kupio sadržaj (edukacije) tematske cjeline. |
| _polozeno_ | Atribut koji može poprimiti vrijednost iz skupa {0, 1}: vrijednost 1 označava da je korisnik položio ispit koji se odnosi na tematsku jelinu, dok vrijednost 0 označava da korisnik još uvijek nije položio ispit iz tematske cjeline. |

***

### PracenjeEdukacije
> **Sadrži podatke o korisnikovom napretku kroz gradivo obuhvaćeno nekom edukacijom.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _edukacijaID_ | Vanjski ključ na tablicu _Edukacija_. Predstavlja identifikacijski broj edukacije o kojoj se bilježi korisnikov napredak. |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika čiji se napredak kroz edukaciju _edukacijaID_ prati. |
| _datumZapoceto_ | Predstavlja datum kada je korisnik po prvi put pristupio sadržaju edukacije. |
| _polozeno_ | Atribut koji može poprimiti vrijednost iz skupa {0, 1}: vrijednost 1 označava da je korisnik položio ispit koji se odnosi na edukaciju, dok vrijednost 0 označava da korisnik još uvijek nije položio ispit iz te edukacije. |

***

### Ispit
> **Sadrži podatke o pojedinom ispitu.**

| Atribut  | Objašnjenje |
|  ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj ispita. |
| _xmlStrukturaIspitaComp_ | Serijalizirani objekt (pohranjen u obliku kompresiranog XML dokumenta) koji opisuje strukturu i sadržaj ispita. Ispit se sastoji od teksta naslova, datumskih obilježja, potom od više pitanja od kojih za svako može biti ponuđeno više odgovora, itd. |
| _datumStvaranja_ | Datum kada je instanca ispita stvorena. |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika koji je stvorio (kreirao) ispit. |
| _tematskaCjelinaID_ | Vanjski ključ na tablicu _TematskaCjelina_. Predstavlja identifikacijski broj tematske cjeline na koju se ispit odnosi. Ispit iz tematske cjeline obuhvaća gradivo iz više edukacija koje pripadaju tematskoj cjelini _tematskaCjelinaID_, tj. prirodno je da korisnik ovakav ispit polaže nakon što je položio ispite svih edukacija koje pripadaju toj tematskoj cjelini. Ovaj atribut može poprimiti vrijednost null ako i samo ako se ispit odnosi na gradivo jedne i samo jedne edukacije, tj. ako se tim ispitom detaljnije provjerava korisnikovo znanje iz samo jedne edukacije.  |
| _edukacijaID_ | Vanjski ključ na tablicu _Edukacija_. Predstavlja identifikacijski broj edukacije na koju se ispit odnosi. Ispitom iz edukacije edukacijaID detaljnije se provjerava korisnikovo znanje iz jedne i samo jedne edukacije. Ovaj atribut može poprimiti vrijednost null ako i samo ako se ispit odnosi na gradivo svih edukacija koje pripadaju tematskoj cjelini _tematskaCjelinaID_. |
| _maxBrojBodova_ | Atribut koji sadrži podatak o ukupnom broju bodova koji se može ostvariti na nekom ispitu. |
| _brojPitanja_ | Atribut koji sadrži podatak o ukupnom broju pitanja od kojih se ispit sastoji. |
| _minUvjet_ | Predstavlja najmanji broj bodova koje korisnik mora sakupiti na ispitu kako bi ga položio. |
| _vrsta_| Predstavlja vrstu ispita. Atribut može poprimiti vrijednost iz skupa **_("T", "E", "N")_**. Pri tome: vrijednost **_"T"_** označava da se ispit odnosi na tematsku cjelinu,  **_"F"_** označava da se ispit odnosi na edukaciju, a **_"N"_** označava neovisan ispit koji se ne odnosi ni na tematsku cjelinu, ni na eduakciju. |

***

### Pitanje
> **Sadrži podatke o pojedinom pitanju koje se može iskoristiti na ispitu.** 

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj pitanja. |
| _edukacijaID_ | Vanjski ključ na tablicu _Edukacija_. Predstavlja identifikacijski broj edukacije koja je domena pitanja. |
| _xmlStrukturaPitanjaComp_ | Serijalizirani objekt (pohranjen u obliku kompresiranog XML dokumenta) koji opisuje strukturu i sadržaj pitanja. Pitanje se može sastojati od tekstualnog sadržaja, slike, videa, itd. |
| _brojBodova_ | Predstavlja broj bodova koji se može ostvariti odabirom točnog odgovora na pitanje. |

***

### Odgovor
> **Sadrži podatke o pojedinom odgovoru na pitanje. Na jedno se pitanje može odnositi više odgovora, od kojih više
može biti točno.**  

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj odgovora. |
| _xmlStrukturaOdgvoraComp_ | Serijalizirani objekt (pohranjen u obliku kompresiranog XML dokumenta) koji opisuje strukturu i sadržaj odgovora. Odgovori mogu biti različitih tipova, npr. na odabir, nadopunjavanje, itd. |
| _tocanOdgovor_ | Atribut koji može poprimiti vrijednost iz skupa {0, 1}: vrijednost 1 označava da je odgovor točan, dok vrijednost 0 označava da je odgovor netočan. |
| _pitanjeID_ | Vanjski ključ na tablicu _Pitanje_. Predstavlja identifikacijski broj pitanja na koje se odnosi odgovor. |

***

### PitanjaIspita
> **Predstavlja popis svih pitanja koja se nalaze na nekoj instanci ispita.**

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _pitanjeID_ | Vanjski ključ na tablicu _Pitanje_. Predstavlja identifikacijski broj pitanja koje se nalazi na instanci ispita _ispitID_. |
| _ispitID_ | Vanjski ključ na tablicu _Ispit_. Predstavlja identifikacijski broj ispita na kojem se nalazi pojedino pitanje _pitanjeID_. |

***

### KorisnikoviRezultatiIspita
> **Sadrži podatke o korisnikovom polaganju pojedinog ispita, a najvažnije o njegovim odgovorima i uspjehu koje je ostvario tim polaganjem ispita.**

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _id_ | Jedinstveni identifikacijski broj pojedinog korisnikovog polaganja nekog ispita. |
| _datumPolaganja_ | Predstavlja datum kada je korisnik polagao neki ispit. |
| _xmlRjesenjeIspitaComp_ | Serijalizirani objekt (pohranjen u obliku kompresiranog XML dokumenta) koji sadrži korisnikove odgovore na pitanja ispita kojeg je polagao. |
| _brojOstvarenihBodova_ | Predstavlja broj bodova koje je korisnik ostvario polaganjem ispita. |
| _polozenIspit_ | Atribut koji može poprimiti vrijednost iz skupa {0, 1}: vrijednost 1 označava da je korsinik položio ispit, dok vrijednost 0 označava da korisnik nije položio ispit. |
| _ispitID_ | Vanjski ključ na tablicu _Ispit_. Predstavlja identifikacijski broj ispita kojeg je korisnik polagao. |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika koji je polagao ispit _ispitID_. |

***

### ModeratoriIspita
> **Predstavlja popis korisnika koji mogu pristupati i uređivati ispit te pristupati rezultatima koje su korisnici ostvarili na ispitu.**

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika koji je moderator ispita _ispitID_. |
| _datumZadnjegPogleda_ | Predstavlja datum kada je korisnik koji je moderator ispita zadnji put pristupao sadržaju ispita. |

***

### ModeratoriTematskihCjelina
> **Predstavlja popis korisnika koji mogu uređivati sav sadržaj koji se tiče neke tematske cjeline, uključujući sadržaje edukacija koje priapdaju pojedinoj tematskoj cjelini.**

| Atribut  | Objašnjenje |
| ---: | ------------- |
| _korisnikID_ | Vanjski ključ na tablicu _Korisnik_. Predstavlja identifikacijski broj korisnika koji je moderator tematske cjeline _tematskaCjelinaID_. |
| _datumZadnjegPogleda_ | Predstavlja datum kada je korisnik koji je moderator tematske cjeline zadnji put pristupao sadržaju te tematske cjeline. |




<!---
DODATCI
-->
# 5. Dodatci
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U ovom se poglavlju nalaze dodatci koji su poslužili kao dodatan izvor informacija potrebnih za izradu ovog dokumenta.

## 5.1 Dodatak A-1.1 - **Wireframe**

| Ime | Prezime | Razlog promjene | Verzija |
|  ------------- | ------------- | ------------- | ------------- |
| Antonio| Ćorluka | Inicijalna izrada | 1.0 |
| Luka | Padežanin | Inicijalna izrada | 1.0 |

## Sadržaj
1. [Prijava - prikaz funkcionalnosti](#Prijava)
2. [Profesor - prikaz funkcionalnosti](#Profesor)
3. [Student - prikaz funkcionalnosti](#Student)
#### Download Wireframe PDF: [Wireframe.pdf](https://github.com/foivz/r190CS/files/3239022/Wireframe.pdf)
## Prijava
![Export_Wireframe_ZA_GIT_Page_01](https://user-images.githubusercontent.com/29998991/58670079-2bf1f900-833e-11e9-9db2-a8b9194544c6.jpg)
## Profesor
![Export_Wireframe_ZA_GIT_Page_02](https://user-images.githubusercontent.com/29998991/58670083-2d232600-833e-11e9-9f38-123aa70e2103.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_03](https://user-images.githubusercontent.com/29998991/58670084-2e545300-833e-11e9-8627-7eea31f62b6f.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_04](https://user-images.githubusercontent.com/29998991/58670085-2eece980-833e-11e9-9a1c-b4df7c573818.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_05](https://user-images.githubusercontent.com/29998991/58670086-301e1680-833e-11e9-9ff9-2326c4a70c90.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_06](https://user-images.githubusercontent.com/29998991/58670087-314f4380-833e-11e9-952b-9b8d06ded23f.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_07](https://user-images.githubusercontent.com/29998991/58670092-31e7da00-833e-11e9-8e6c-5cfd670a19c2.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_08](https://user-images.githubusercontent.com/29998991/58670093-33190700-833e-11e9-89ba-4fa42ceaeb25.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_09](https://user-images.githubusercontent.com/29998991/58670096-344a3400-833e-11e9-9b3e-588ebaf6c6b4.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_10](https://user-images.githubusercontent.com/29998991/58670097-357b6100-833e-11e9-8dd5-7b2863922b03.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_11](https://user-images.githubusercontent.com/29998991/58670100-3613f780-833e-11e9-9edc-2485003406ab.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_12](https://user-images.githubusercontent.com/29998991/58670103-38765180-833e-11e9-8e56-c4328c5877bf.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_13](https://user-images.githubusercontent.com/29998991/58670107-3a401500-833e-11e9-91d8-f4c5b8d379f6.jpg)

## Student

![Export_Wireframe_ZA_GIT_Page_14](https://user-images.githubusercontent.com/29998991/58670111-3b714200-833e-11e9-88ea-cc3dc505f4c9.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_15](https://user-images.githubusercontent.com/29998991/58670113-3dd39c00-833e-11e9-9b54-be6a533dd83d.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_16](https://user-images.githubusercontent.com/29998991/58670115-3f04c900-833e-11e9-8f17-d69be76563d6.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_17](https://user-images.githubusercontent.com/29998991/58670116-4035f600-833e-11e9-935d-3ec884b2b4e1.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_18](https://user-images.githubusercontent.com/29998991/58670118-41672300-833e-11e9-8708-8c8cb8ce3666.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_19](https://user-images.githubusercontent.com/29998991/58670119-42985000-833e-11e9-9ca0-32486e91c7e5.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_20](https://user-images.githubusercontent.com/29998991/58670122-43c97d00-833e-11e9-99cb-9c1cde81dc6b.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_21](https://user-images.githubusercontent.com/29998991/58670123-44621380-833e-11e9-8d95-9fa8cedfe5c9.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_22](https://user-images.githubusercontent.com/29998991/58670125-45934080-833e-11e9-93bb-0467e5cb95d2.jpg)
\
\
\
![Export_Wireframe_ZA_GIT_Page_23](https://user-images.githubusercontent.com/29998991/58670128-462bd700-833e-11e9-88a7-4d020f3a3b52.jpg)

