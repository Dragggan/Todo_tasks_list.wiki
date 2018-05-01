# # General Programming
**- Opisati standardnu arhitekturu racunara.**

Pod arhitekturom računara podrazumevamo opštu konfigraciju njegovih
osnovnih komponenti, njihovih bitnih karakteristika i uzajamnih veza.
 -Memorija
Memorija je predvidjena za čuvanje podataka i naredbi programa koje se izvršavaju u
procesoru.
Postoje dva tipa memorija:
Operativna i spoljna.
Razlikuju se dva tipa operativne  memorije: RAM-memorija i ROM-memorija.

RAM (Random Access Memory) memorija sa proizvoljnim pristupom. To znači da svaki
bajt memorije ima adresu i da se korišćenjem adrese njegov sadržaj može pročitati, ali i
izmeniti upisom drugog podatka. RAM se često naziva operativna memorija jer se u njoj
nalazi program čije je izvršavanje u toku, kao i podaci koji su neophodni za njegovo
izvršvanje. Prestankom napajanja električnom energijom njen sadržaj gubi.
aplikacije se u tokuizvršavanja moraju nalaziti u RAM memoriji.


ROM je (Read-Only-Memory,memorija samo za čitanje). Ova memorija se razlikuje od
RAM memorije po tome što se upis informacija u ROM vrši samo jedanput i to od strane
proizvonača. Nakon toga sadržaj ove memorije se može samo čitati. Osim toga, sadržaj
ROM memorije se ne gubi prestankom električnog napajanja. Upis sadržaja u ROM je
onemogućen da bi se sprečilo slučajno ili namerno oštećenje njegovog sadržaja. Naime, u
njemu se nalaze važni i često korišćeni servisni programi koji pri uključivanju računara
obavljaju testiranje raznih komponenti. U ROM-u se nalazi i kompleks programa koji
obrazuje bazni ulazno-izlazni sistem, ili skraćeno BIOS (Base Input Output System). On
obavlja često korišćene operacije razmene podataka izmenu tastature, monitora i
operativne memorije. U ROM-u se nalazi i program čiji je zadatak početno punjenje
operativnog sistema iz spoljašnje memorije.


-Procesor
Procesor je najvažniji uredjaj računara koji dešifruje naredbe programa i zadaje akcije koje
Obezbedjuju  njihovo izvršavanje, tako što iz memorije preuzima podatake koji se obranuju,
nad njima realizuje aritmetičko-logičke operacije i rezultat smešta na zadatu memorijsku
adresu. Procesor se sastoji iz četiri osnovne komponente:

  - upravljačkog organa u kome se vrši dekodirannje (dešifrovanje) i izvršavanje tekuće
naredbe, i formiranje adrese sledeće naredbe;
  - aritmetičko-logičke jedinice (ALU), u kojoj se obavljaju aritmetičko-logičke operacije;
  -radnih registara, u kojima se čuvaju rezultati u toku izvodjenja aritmetičko-logičkih
operacija;
- keš-memorije, koja povećava brzinu procesora tako što pamti podatke (odabrane po
posebnom algoritmu) koji su najverovatniji kandidati za obradu u najskorije vreme. Može se
reći da se podaci koji su u keš-memoriji procesoru nalaze "na dohvat ruke", za razliku od
podataka koji se preuzimaju iz "udaljene" RAM memorije (što usporava izvršavanje
programa). 
   Keš memorija može biti interna – kada se nalazi u procesoru i eksterna – kada
   se nalazi neposredno uz procesor.
Osnovne karakteristike procesora su frekvenca, brzina procesora, dužina procesorske reči,
keš memorija.

-Magistrala
U toku izvršavanja programa procesor se neprekidno obraća operativnoj memoriji (RAM-u). Iz nje
uzima naredbe programa, podatke koje obradjuje i u operativnu memoriju smešta rezultate
obrade. Radi prenosa informacija procesor i operativna memorija su povezani snopom
provodnika. Svaki od njih prenosi jedan bit informacije. Ovakav snop provodnika koji
omogućava prenos informacija izmenu procesora i ostalih urenaja računara naziva se
magistrala (šina, linija, kanal, bus).
Kroz računar šalju se tri vrste signala podaci, adrese i upravljački (kontrolni) signali.

** Navesti tipove memorija koje su u upotrebi pri radu racunara.**

Postoje dva tipa memorija:
Operativna i spoljna
  Gore navedeno u prethodnom pitanju, RAM,ROM i KEŠ (operativne memorije):
Keš može biti:  
   -interna  kada se nalazi u procesoru
   -eksterna  kada se nalazi neposredno uz procesor.
 -spoljna:
     Procesor, nema neposredan pristup ka spoljnoj memoriji. Zbog toga se program, dok se
nalazi u spoljnoj memoriji, ne može izvršavati. Iz istih razloga se podaci, koji su u spoljnoj
memoriji, ne mogu obradjivati. U tome je osnovna razlika spoljne od operativne memorije.
Programi i podaci se u spoljnoj memoriji čuvaju u "neradnom stanju", a u operativnoj
memoriji se čuvaju samo u vreme izvršavanja programa. Da bi se program izvršavao mora
se doneti iz spoljne memorije u operativnu. Analogno, podaci, koji se fizički nalaze u
spoljnoj memoriji, da bi se mogli obranivati izvršavanjem programa, moraju se preneti u
operativnu memoriju. Spoljna memorija je elektronezavisna, jer se informacija, koja se
na njoj nalazi, neće izgubiti sa prestankom napajanja računara. U porenenju sa operativnom
memorijom spoljna memorija je značajno večeg kapaciteta. Ali, brzina razmene podataka sa
spoljnom memorijom je neuporedivo manja. Najčešće spoljne memorije su hard disk,
optički diskovi i fleš memorija.

** Opisati ciklus izvrsavanja instrukcija u procesoru.**

prvo komponenta Control unit u procesoru prima iz RAM-a instrukcije, koje razvrstava ka drugim komponentama.
Salje podatke, tj te instrukcije ka 
-ALU (aritmeticko logicka jedinica).ALU je odgovorna za sve matematicke operacije, oduzimanje, sabiranje i poredjenje npr.ALU ima dva inputa i jedan output koje je podeljen u 8 malih magistrala, i sve te magistrale vode ka registru.
-Registar je jednostavna komponenta koja ima zadatak da privremeno brojeve koje je dobio iz ALU-a,sacuva. (ovo je kao RAM, samo sto se nalazi u samom procesoru, samim tim je dosta brzi)
Iz registra podatcu se salju na
- CPU BUS. CPU BUS je povezana s ostalim registrima i mi po potrebi te brojeve saljemo u druge registre itd itd a to sve kontrolise Control Unit preko nekih „set“ i „enable“ magistrala.
Takodje postoji jos brod registara, temporery registar,memory adress,instruction adress itd itd , ali na kraju iz ovih magistrala , CPU-BUS-a , podatci se ponovo vracaju u RAM.



**- Sta se desava kada se na kucistu racunara pritisne "power" dugme?**

Ovako, kod modernih racunara,  sistem nije 100% ugasen,  i kada je iskljucen iz struje na maticnoj ploci se nalazi baterija koja odrzava vreme i datum.
Dalje, ciklus počinje kada se uključi napajanje sistema,tj pritisne power  dugme.Tada se signal salje napajanju da upali sve komponente, ne samo ovaj „sleep“ sistem.
tada kompijuter prolazi kroz nekoliko procesa,( boot proces).Taj boot proces je kontrolisan od strane BIOS-a,
Koji se nalazi u ROM memoriji na samoj maticnoj ploci.
Tu se kontrolise npr: da li ima hardverskih problema, da li fali neka komponenta itd.
Na monitru vidimo brzinu procesora, kapacitet RAM memroije, proizvodjaca maticne ploce itd.
Zatim se pristupa hard disku, i to delu hard diska koji se zove boot loader (on je svega nekoliko kilobajta, tu imamo podatke o operativnom sistemu, te podatke kopiramo u RAM memoriju, i pokrece se operativni sistem).
U tom trenutku BIOS prestaje s radom, njegovu ulogu preuzima taj boot loader,a kada se „podigne sistem“,
onda operativni sistem preuzima svu kontrolu nad racunarom.

**- Sta se desava kada se pritisne tipka na tastaturi?**

Mikroprocesor tastature , u odredjenim ciklusima (oko 900ms) vrsi proveru da li je neki taster pritisnut,
tako sto proverava u kojoj koloni i u kom redu matrice je uspostavljen elektricni kontakt.
Uvek kada se taster pritisne ili otpusti, generise se kod koji definise taster i zove se kod skeniranja.Kod skeniranja je skup binarnih brojeva koji se poredi  sa mapom karaktera u RAMmemoriji.Tek nakon ove provere kod skeniranja dobija svoje znacenje,tj konkretni karakter.


** Sta je to `virtuelna memorija`?**

Virtualna memorija je rezervisan deo na hard disku gde se kopiraju podaci iz fizičke memorije (RAM). 
To se radi sa ciljem oslobađanja prostora u RAM memoriji koja nikad ne sme biti popunjena do kraja jer bi se tada računar jednostavno zamrznuo tj zabagovao.
 Znači kad pokrenete neki program on se nalazi u RAM memoriji  i tamo obavlja sve potrebne radnje, ali kada pokrenete još jedan program, a da pre toga niste izašli iz onog prethodnog, ovaj prvi se automatski kopira u virtualnu memoriju tako da bi oslobodio prostor za novi program koji ste pokrenuli.
Ili najčešće korišćeni fajlovi ( ili adrese, kako ih vidi procesor) idu u virtuelnu memoriju (u hard disk) da bi se deo RAM-a oslobodio.

**- Opisati razliku izmedju **process**-a i **thread**-a.**

-Proces je pokrenut program ili , instanca pokrenutog programa (preciznije).
Dakle kada pokrenemo neku aplikaciju (program) , stvara se proces.Proces mora da ima minimum jedan tred.
Taj proces ima sve informacije o tom programu,stanje,deo memorije, PID (proces ID)
I takodje taj proces ima svoje stanje (state) koje mozeda bude :created,waiting,runing,terminated...
***mozemo procese da vidimo kada odemo na task manager pa na details*

-Thread (nit) je manji  i sitrniji od procesa, nalazi se u procesu.
Thread je najmanja jedinica programa kojoj operativni sistem moze da dodeli resurse.
Tredovi su relativno nezavisni jedni od drugih, ali ne mogu da rade bez procesa.
proces moze da se sastoji od jednog ili vise tredova (niti).To je multitreding.



**- Koja je razlika izmedju **multiprocessing**-a i **multithreading**-a?**

-Multithreading je kada jedan proces ima vise tredova ili niti, koji se izvrsavaju istovremeno.
Radi se da bi smo ubrzali izvrsavanje neke aplikacije.
PRIMER: otvorimo dokument u wordu: 
-jedan tred gleda sta smo uneli s tastature,
-drugi gleda gramaticke greske, 
-treci tred pravi bekap dokumenta itd...
-Multiprocessing je kada imamo dve ili vise  CPU jedinice u jednom racunaru, tj dva procesora,
To je ono kada pise dualCore,quadCore itd...
Svi procesori dele resurse i mogu da rade paralelno da ubrzaju izvrsavanje aplikacije.

**- Sta je to **spooling**?**

Postoje razlike u brzini u racunarskim komponentama, recimo da je hard disk sporiji od procesera ali brzi od stampaca.
Sto znaci da procesor posalje neke informacije hard disku, a ovaj ne moze da ih iz izvrsi jer izvrsva prethodne npr.
E onda nastaje spooling.To je proces kada se podatci posalju negde u memoriju i tu se drze sve dok ih hard disk ne zatrazi.Za to vreme procesor radi neke druge stvari.
Dakle spooling je tehnologija kada su podatci  „zadrzani“ od samog izvrsavanja, sve dok komponenta ili operativni sistem ne zatrazi.
Najcesce se koristi kod stampaca ovaj sistem

**- Opisati razliku izmedju **TCP/IP** i **UDP** protokola.**

Transmission Control Protocol  i Internet Protocol  ,koriste racunari da komuniciraju izmedju sebe putem interneta i lokalno kada su u lokalnoj mrezi.Ovaj prvi protokol dozvoljava aplikacijama da prime/posalju informacije i podatke preko interneta, ili lokalno preko mreze.
E sad: Joca je pricao o onom „handshake-u“, tj rukovanju.Preko TCP/IP 
-racunar A posalje racunaru B: SYN signal
-racunar B vrati racunaru A: SYN ACK signal, SYN Acknowledgment, sto je potvrda da je B promio signal od A
- i na kraju opet racunar A salje B-u ACK RECIVED da je sada A primio signal od B.
to je valjda ono sto je Joca pricao 3 way handshake....
Tek tada moze da pocne prenos podataka.
I jos bitna stvar da ova protkol garantuje kompletan prenos podataka i da ce podatci da budu po redu.
Ako se ispostavi da neki podatci nisu stigli salju se opet.

 The User Datagram Protocol (UDP)
Ovde nema tog rukovanja , nego kompijuter A salje podatke, ali ne trazi da B vrati informaciju da je poslao podatke, samim tim ovaj protokol  ne garantuje da ce svi podatci stici na zadato mesto.
A samim tim, sto nema tih provera, UDP  je brzi od ovog prvog.

** Koja je razlika izmedju **IP4** i **IP6** protokola?**

IPv4 ima 32 bita tj. 2^32 IP adresa. To je ukupno 4.29 milijardi adresa
svih 4.29 milijardi adresa već je dodijeljeno raznim institucijama
IPv6 koristi 128-bitne Internet adrese
2^128 Internet adresa, a to je 340,282,366,920,938,000,000,000,000,000,000,000,000 adresa
E sad Pisanje 128-bitnih IP-adresa u dotted-decimal-notaciji postaje prilično nezgrapno, na primjer
105.220.136.100.255.255.255.255.0.0.18.128.140.10.255.255.
Tako da je uveden heksadecimalni zapis , pa  jedna klasicna ip6 adresa izgleda 
 2001:0db8::1428:57ab  
P.S. Jos uvek se nije u potpunosti preslo na IP6 sistem, taj proces traje od 1999 god.

**- Sta je to **DNS**?**

Domain name servers je, u osnovi, sistem koji pretvara imena računara (hostnames) u IP adrese.
Informacije o domenu su uskladištene na DNS serverima na Internetu.
Sto znaci da ako ukucamo ime web sajta, DNS pronadje to sto smo ukucali i pronadje odgovarajucu IP adresu tog racunara i na taj nacin mi pristupamo web sajtu koji je hostovan na nekom od servera.
To se radi da ne bu kucali brojeve (ip adrese) , vec je mnogo lakse kucati reci...


**- Sta se desava kada se u _Web browser_-u u _address bar_ unese https://www.google.rs/search?q=example i pritisne `ENTER`?**

Potpuno isto kao da smo u samom adres baru gugla ukucali samo „example.“.
To se verovatno desava zbog  :   ?Q posle searcha-a, ali moram da pogledam detaljnije...

** Sta je to **ephemeral port**?**

- Sta je to **HTTPS**?
- Sta je to "kriptografija"?
- Navesti osnovne elemente web security-ja.
- Koji su glavni problemi _networking_-a?
- Sta je to **Garbage Collector**?
- Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?
- Koja je razlika izmedju interpretera i kompajlera?
- SOLID
- DRY
- KISS
- programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno programiranje, deklerativno programiranje)


---------------------------------------------------------------------------------------------
**abstract class vs interface**
abstraktna klasa ima za svrhu da bude nasledjena,dakle ona mora da bude roditelj. Jedna od vaznih osobina abstrakten klase je da ne moze da se instancira objekat abstraktne klase. Ona mora da ima bar jedan virtuelni metod
(u JavaScript-u nemamo nacin da definisemo virtuelni metod pa samim tim ni abstraktnu klasu)
- jedna od vaznih osobina abstrakten klase je da ne moze da se instancira objekat abstraktne klase
- objekat instanciramo (kreiramo) pomocu kljucne reci `new`: `obj = new SomeClass()`
- dakle, ukoliko je klasa abstraktna ne mozemo da uradimo sledece: `obj = new SomeAbstractClass()` (mozemo da napisemo ali ce se prilikom izvrsavanja dogoditi neki Exception, interpreter ce prekinuti izvrsavanje i prijaviti gresku)
------------------------------------------------------------------------
class AC {
	doSomething(){
		throw 'Not imlemented!'
	}
}
-----------------------------------------------------------------------------
- prethodnim "trikom" smo prakticno definisali  abstraktnu klasu

- u JavaScript-u nemamo kljucnu rec `interface`
- interfejs ima sve metode samo deklarisane,dakle ni jedan metod ne moze da ima telo.
-ne moze da sadrzi konstruktor
Ne moze dase napravi objekat, instanca interfejsa
Ako ga nasledimo, tj extendujemo, moramo da pozovemo sve metode iz njega.
U OVO  POSLEDNJE NISAM BAS SIGURAN,MORAO BIH DA PITAM JOCU


**virtual method**
virtuelni metod neke klase je metod koji nije implementiran, vec je samo deklarisan, takle nema telo.

**- static method vs instance method**
instance metod je metod koji zahteva da napravimo objekat koji je intanca neke klase.Preko tog objekta pozivamo instace metod.
primer: 
Var arrayInstace = new Array();
(napravili smo objekat , arrayInstace, koje je instanca klase Array)
arrayInstace.isArray(„nesto“); instance metod smo pozvali.

Static metod pozivamo direktno , dakle ne moramo da pravimo objekat klase, nego Klasa.staticMetod();
Array.isArrray(„nesto“); -staticni metod smo pozvali




** method overload vs override**
Metod  overload se vezuje za OOP programiranje.
To je koncept kada unutar iste klase imamo vise metoda s istim imenom, ali sa razlicitim parametrima.(razlicit broj parametara ili razlicit tip parametra).
Koristimo ga da ne bi izmisljani nova imena metoda, nego vise metoda s istim imenom, a po parametrima odlucujemo koji cemo metod da pozovemo.
Overriding  je kada imamo roditelj klasu i u njoj neki metod, zatim roditelj klasa se nasledi na dete klasu, tj dete klasa extenduje roditelj klasu, a mi u dete klasi imamo isti metod (mora da bude isto ime, isti parametri i isti return type).
U tom slucaju je mozemo da biramo koji metod cemo da pozovemo , da li iz roditelj ili dete klase.
To radimo tako sto pravimo instancu objekta s reci new.

**design patterns (singleton, factory, decorator)**
30. Design Patterns (Singleton, Factory, Decorator)
Design Patterni predstavljaju rešenja za određene probleme koji se često javljaju prilikom razvoja softvera. Oni ne predstavljaju gotova rešenja, već daju niz koraka i uputstava kako da se do rešenja dođe. Design paterni se mogu shvatiti kao iskustvom dokazana najbolja praksa za realizovanja rešenja određenog softverskog probelma.
Neki od design patterna su sledeći:
-Singleton-Design pattern koji se koristi kada je potrebno da se instancira samo jedan objekat neke klase i da se obezbedi pristup tom objektu. Iako deluje prilicno jednostavno, singleton design pattern mora da obezbedi dosta stvari:kako da se obezbedi da klasa ima samo jednu instancu, kako da se toj jednoj instanci lako pristupi, kako da klasa kontroliše, tj spreči dalje instanciranje.
Kad se koristi singleton? State objekti su često singleton. $ iz JQuery-ja je možda singleton, Document iz Document Object modela. Sve Manager klase-npr DataBase manager: ukoliko nam je potrebna neka klasa koja komunicira sa bazom, želimo samo jednom da je instanciramo, jer nam je potrebno da samo kroz jedan portal pristupamo bazi.
-Decorator-Design pattern koji omogućava da se jednoj instanci neke klase doda neko ponašanje, ali tako da se ne promeni sama klasa i njene druge instance. U nekim slučajevima dekorator se može shvatiti kao zamena za pravljenje podklase klase. Dekorator se još zove i wrapper. Dekorator može biti withrouter() funkcija koju smo koristili u react-u, ona je omogućavala nekoj komponenti koja nije obuhvaćena <Router> tagovima da takođe ima pristup rutama.
-Factory Pattern-pattern za implementaciju metode koja rešava problem instanciranja objekta ali tako da ne mora unapred da zna o kojoj se klasi radi. Ovaj pattern omogućava da se definiše metod koji instancira objekte klase, ali da tek podklasa overriduje taj metod gde će definisati koja se klasa zapravo instancira.
-MVC-Model View Controller-Design pattern koji koristi Loose coupling princip- To je pattern koji deli aplikaciju u tri međusobno povezana dela. Model predstavlja deo koji poseduje neke podatke i logiku po kojoj se ti podaci menjaju. View predstavlja vizualizaciju podataka koje model ima. Model i View su povezani samo preko Controllera i nikako drugačije i on definiše način nak koji su Model i View povezani. Ovaj pattern omogućava da se proizvodi univerzalniji kod koji je moguće ponovo upotrebiti kao i da se omogući nezavisan paralelan razvoj model i view dela.


** Sta je to `unit testing`?**
Unit testing je proces testiranja kada nasu aplikaciju razbijemo na delove, zatim svaki deo odvojeno testiramo. 
Poenta je da napisemo testove koji se izvrsavaju kada bilo sta od koda promenimo.Na taj nacin lakse pronadjemo bug.

# - Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?
Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?
Continuous Integration predstavlja moderan princip rada prilikom razvijanja softvera. Sastoji se od toga da se zadaci podele unutar tima na najmanje moguće celine. Od svakog člana tima se očekuje da u određenom roku svoj zadatak ispuni i da ga odmah integriše u globalni projekat. Ovakav način rada je ispraćen alatima i servisima koji omogućavaju što lakšu integraciju:
-scm-source controle manager (npr git) omugućava da članovi unutar tima rade na istom projektu, svako na svom delu projekta, brzo i lako svoj deo rada spajaju sa globalnim projektom. Kod gita ovo znači razvijanje dela koda na spostvenoj grani i merge-ovanje sa glavnom granom.
-unit testing: automatski testovi koji se prave za pojedinačne parčiće koda koji omogućavaju da se automatski testira da li kod u svakom trenutku ima svu zahtevanu funkcionalnost.
Continuous Delivery je dodatak Continuous Integration principu. On podrazumeva mogućnost da u svakom trenutku kada su pojedinačni delovi koda integrisani, postoji globalni kod koji je validan za produkciju. Pored svih testova koji se prolaze prilokom integracije delova koda, potrebno je da sve dodatne radnje koje su potrebne da bi se dobio kod za produkciju, takođe budu automatizovane. Za naš nivo znanja ovo se može shvatiti da buildovanje (bundleovanje) projekta se u svakom trenutku može izvršiti pokretanjem jedne komande.

