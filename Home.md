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

