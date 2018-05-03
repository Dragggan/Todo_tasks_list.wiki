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

**- Opisati razliku izmedju TCP/IP i UDP protokola.**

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

** Koja je razlika izmedju IP4 i IP6 protokola?**

IPv4 ima 32 bita tj. 2^32 IP adresa. To je ukupno 4.29 milijardi adresa
svih 4.29 milijardi adresa već je dodijeljeno raznim institucijama
IPv6 koristi 128-bitne Internet adrese
2^128 Internet adresa, a to je 340,282,366,920,938,000,000,000,000,000,000,000,000 adresa
E sad Pisanje 128-bitnih IP-adresa u dotted-decimal-notaciji postaje prilično nezgrapno, na primjer
105.220.136.100.255.255.255.255.0.0.18.128.140.10.255.255.
Tako da je uveden heksadecimalni zapis , pa  jedna klasicna ip6 adresa izgleda 
 2001:0db8::1428:57ab  
P.S. Jos uvek se nije u potpunosti preslo na IP6 sistem, taj proces traje od 1999 god.

**- Sta je to DNS?**

Domain name servers je, u osnovi, sistem koji pretvara imena računara (hostnames) u IP adrese.
Informacije o domenu su uskladištene na DNS serverima na Internetu.
Sto znaci da ako ukucamo ime web sajta, DNS pronadje to sto smo ukucali i pronadje odgovarajucu IP adresu tog racunara i na taj nacin mi pristupamo web sajtu koji je hostovan na nekom od servera.
To se radi da ne bu kucali brojeve (ip adrese) , vec je mnogo lakse kucati reci...


**- Sta se desava kada se u _Web browser_-u u _address bar_ unese https://www.google.rs/search?q=example i pritisne `ENTER`?**

Potpuno isto kao da smo u samom adres baru gugla ukucali samo „example.“.
To se verovatno desava zbog  :   ?Q posle searcha-a, ali moram da pogledam detaljnije...

 **Sta je to ephemeral port**?

Dinamički ili privatni portovi od 49152 do 65535 – takođe poznati i kao „ephemeral ports“. Ovi brojevi porta se dinamički dodjeljuju korisničkim procesima ili aplikacijama koje iniciraju konekciju. Nije previše česta situacija da se klijent konektuje na uslugu koristeći dinamički ili privatni port, iako postoje neki peer-to-peer programi koji to rade.
To je port koji traje dok traje sesija na strani klijenta za IP komunikaciju. Automatski dodeljuje od strane IP stack softvera. 

Brojeve porta određuje Internet Assigned Numbers Authority (IANA). To je telo koje propisuje standare vezane za adresiranje portova.

**Sta je to HTTPS**?

HTTPS (engl. Hypertext Transfer Protocol Secure) je kombinacija Hypertext Transfer Protocol-a sa SSL/TSL protokolom da bi se obezbedila enkripcija i sigurna identifikacija servera. Koristi port 443. HTTPS konekcija se često koristi za novčane transakcije preko Interneta i za prenos osetljivih informacija. HTTPS ne treba mešati sa Secure HTTP (S-HTTP).
Glavna ideja HTTPS protokola je da se kreira bezbedni kanal preko nezaštićene mreže. Ovo obezbeđuje zaštitu od napada, pod uslovom da je sertifikat izdat od strane proverenog i poverljivog izdavača (Certificate Authority). Poverenje u HTTPS je zasnovano na velikim sertifikacionim telima (Certificate Authority) čiji sertifikati dolaze sa instalacijom veb brauzera. Zato HTTPS veza može biti pouzdana ako i samo ako su sve sledeće stavke istinite:
1.	da korisnik veruje da njihov brauzer tačno implementira HTTPS protokol sa ispravno pre-instaliranim sertifikacionim telima;
2.	da korisnik veruje da sertifikaciono telo garantuje samo za legitimne veb stranice, bez zabludnih imena;
3.	da veb-sajt pruža važeći sertifikat (neispravni sertifikat pokazuje upozorenje u većini pregledača), što znači da je sertifikat potpisan od strane pouzdanog sertifikacionog tela;
4.	da sertifikat tačno identifikuje veb-sajt (npr. posećivanjem https://primer i korišćenjem sertifikata koji je izdat na samo ,,Primer Inc.,,)
5.	da korisnik veruje da enkripcioni protokol (SSL ili TLS) je neraskidiv za prisluškivače (hakere)

**Sta je to "kriptografija"?**

Tajnost poruke je osnov kriptografije. Moderne tehnike enkripcije su algoritmi predstavljeni pomoću matematičkih transformacija koje tretiraju poruku kao niz brojeva (algebarskih elemenata). Razumljiva (smislena - cleartext) poruka biva transformisana u nerazumljivu (unintelligible - ciphertext) poruku ili šifrat. U nekim slučajevima, matematičke transformacije se ne vrše na smislenim porukama (smislena poruka može prethodno biti enkriptovana). U tom slučaju poruke se zovu plaintext. Dakle, algoritam koji vrši enkripciju ne mora operisati nad smislenim porukama. Transformacija enkripcije mora imati osobinu reverzibilnosti: enkriptovan tekst mora biti vraćen u formu originalne poruke (cleartext ili plaintext). Inverzna transformacija enkripcije je dekripcija, takođe predstavljena algoritmom baziranim na matematičkim transformacijama. Konvencionalni pristup podrazumeva da su postupci enkripcije i dekripcije parametrizovani kriptografskim ključem. Sa ove tačke gledišta kriptosistem obuhvata: algoritam enkripcije, algoritam dekripcije, opis formata poruke i ključ (ili više ključeva). 

Kriptografija mora da obezbedi sledeće:
 – Tajnost informacija (engl. Confidentiality) osigurava da je sadržaj informacije dostupan samo ovlašćenim osobama odnosno samo onim koji poseduju ključ. Postoje brojni načini zaštite tajnosti, počev od fizičke zaštite do matematičkih algoritama koji skrivaju podatke. 
– Integritet informacija ili verodostojnost informacija koje se šifruju (engl. Data integrity) se brine o tome da ne dođe do neovlašćene promene informacija, kao što su menjanje informacije, brisanje informacije i zamena informacije. Da bi se osigurala verodostojnost, mora postojati način provere da li je informacija promenjena od strane neovlašćene osobe. 
– Provera identiteta (engl. Authentication) omogućava identifikaciju pošiljaoca i primaoca tj. omogućava obema stranama proveru porekla poruke. 
– Neporečivost poruke (engl: Non-repudiation) je nemogućnost negiranja slanja poruke i izbegavanja odgovornosti. Ovo je vrlo važna stavka, pogotovo u novije vreme kada se veliki deo novčanih transakcija obavlja putem interneta.

**- Navesti osnovne elemente web security-ja.**
https://www.whitepapers.em360tech.com/wp-content/uploads/The-Six-Essential-Elements-of-Cost-Effective-Web-Application-Security.pdf

Essential Element #1 Active Sponsorship 
Essential Element #2 Development Discipline
Essential Element #3 Developer Training
Essential Element #4 Threat Modeling
Essential Element #5 Automated Testing
Essential Element #6 Attack Blocking

	**- Koji su glavni problemi _networking_-a?**

Računarske mreže imaju veliki značaj kako za kompanije, tako i za pojedince. Kompanijama mreže omogućuju:
- deljenje resursa (programa, opreme, podataka),
- visoku pouzdanost sistema (pouzdaniji je sistem sa više računara nego sa jednim),
- uštedu novca (bolji je odnos cena/performanse sistema sa više jeftinijih računara od sistema zasnovanog na superkompjuteru),
- skalabilnost (sistem se lakše proširuje dodavanjem jednog novog računara, nego zamenom superkompjutera),
- moćni komunikacioni medijum (udaljeni saradnici mogu zajedno obavljati neki posao) i
- elektronsko poslovanje.
Podela
Prema veličini, računarske mreže mogu se podeliti na:
- personalne mreže (eng. Personal Area Network - PAN),
- lokalne mreže (eng. Local Area Network - LAN),
- bežične lokalne mreže (eng. Wireless Local Area Network - WLAN)
- mreže širokog područja (eng. Wide Area Network - WAN) i
- globalne mreže.


**Sta je toGarbage Collector**?

Za uklanjanje “mrtvih” objekata iz memorije (odnosno oslobadjanje memorije koju su oni zauzimali) zaduzen je tzv. garbage collector.Garbage collection se vrsi automatski, ali to ne znaci da objekti momentalno nestaju iz memorije, sto u vecini slucajeva ne bi trebalo da predstavlja problem.Jedini slucajevi gde bi to moglo da bude od znacaja jesu kada su nasi objekti veoma veliki (milioni bajtova) ili kreiramo i oslobadjamo se veoma velikog broja objekata. Moguce je zvati metod System.gc(), kako bi se sugerisalo Java virtualnoj masini da treba da uradi garbage collection, ali to se ne preporucuje, jer nema garancije da ce memorija biti oslobodjena, a moze da dovede i do usporavanja ukoliko je Virtualna masina vec pocela da preduzima neke pripremne radnje po pitanju oslobadjanja memorije, jer ce efekti tih radnji biti ponisteni pozivom metoda. U slucaju da Virtualna masina ne moze da alocira objekat jer nema dovoljno memorije, a ni garbage collector ne moze da oslobodi njenu potrebnu kolicinu, izbacuje se izuzetak tipa OutOfMemoryError.
Neretko se desava da se cuvaju reference na objekte koji nam vise nisu potrebni (recimo u kolekcijama), a garbage collector nece unistiti te objekte zbog postojanja referenci na njih, ili se alocira mnogo novih objekata iako je moguce ponovo iskoristiti stare. Ako se ustanovi da su svi objekti opravdano alocirani, neophodno je povecati maksimalnu velicinu heap-a prilikom pokretanja programa: Run As, Run Configurations, Arguments, Vm Arguments, upisati npr. -Xmx1024m Time se velicina heap-a postavlja na 1GB (podrazumevano je 64MB). Ukoliko to ne pomogne, moguce je vrsiti kesiranje objekata na disku. Generalno, to bi trebalo da postane neophodno jedino u slucaju operisanja nad ogromnim kolicinama podataka (npr. bazom podataka ili prilikom vrsenja neke naucne analize). U nekim situacijama, moguce je koriscenjem Eclipse Memory Analyzer (http://www.eclipse.org/mat/ ) utvrditi da li postoji “curenje” memorije i u skladu sa tim smanjiti njenu potrosnju. Ponekad je smanjenje potrosnje memorije jednostavno, jer su mozda neke kolekcije i/ili baferi inicijalno bili nepotrebno veliki, pa ih je samo potrebno smanjiti. Ponekad je, medjutim, neophodno reimplementirati pojedine klase ili cak redizajnirati citavu aplikaciju.

**Koja je razlika izmedju "Pass by Value" i "Pass by Reference"**

Prlikom izvršavanja proceduralnih programa, prenos argumenata funkciji može se vršiti po vrednosti ili po referenci. Prenos po vrednosti znači da se funkciji prenosi trenutna vrednost promenljive ili rezultata računjanja nekog izraza, dok prenos po referenci znači da se funkciji prenosi samo refenca na vrednost odnosno informacija o njeno položaju. Kada je aktuelni argument promenljiva, prenos po reference omogućava funkciji da pristupi promenljivoj I promeni njenu vrednost, dok prenos po vrednosti funkciji prenosi samo kopiju trenutne vrednosti promenljive, koja je smeštena u sistemski stek poziva.

**Koja je razlika izmedju interpretera i kompajlera?**

Već je rečeno da računar neposredno razume samo mašinski jezik. Program, u ma kojem drugom programskom jeziku, za računar je obični tekst koji mu ne znači apsolutno ništa. Stoga se programi pisani u drugim programskim jezicima moraju prevesti u mašinski jezik uz pomoć posebnih programa prevodilaca koji se nazivaju komopajleri (jasno je da su prvi kompajleri morali biti napisani u mašinskom jeziku, s obzirom da je na početku on bio jedini jezik koji je na raspolaganju). Program napisan u nekom višem programskom jeziku (pre prevođenja) naziva se izvorni program (ili izvorni kod), dok se mašinski program nastao kao rezultat prevođenja naziva se objektni program (ili objektni kod). Prevodioci koji prevode asemblerski u mašinski jezik obično se nazivaju asembleri a ne kompajleri (što je donekle konfuzno, jer se i sam asemblerski jezik neretko naziva asembler). Nekada je programer bio mnogo svesniji postojanja kompajlera, jer su se programi prvo pisali u nekom od editora teksta, zatim snimali kao tekstualni dokument (odnosno tekstualna datoteka), nakon čega se kompajler pozivao kao poseban program sa ciljem formiranja objektnog programa koji se mogao izvršavati. Današnji kompajleri su najčešće tako dobro integrirani u razvojni sistem da programer najčešće nije ni svestan njihovog postojanja, nego stiče iluziju da računar neposredno izvršava program pisan u nekom višem programskom jeziku. Pored kompajlera, postoji i drugi tip programa prevodilaca: to su tzv. interpreteri. Za razliku od kompajlera, kod kojih se prvo čitav izvorni program prevodi u mašinski jezik pa tek tada započinje njegovo izvršavanje, interpreteri uzimaju jednu naredbu izvornog programa, prevode je, izvršavaju je,"zaboravljaju" njen prevod, uzimaju sledeću naredbu, prevode je, izvršavaju, itd. Stoga, interpreteri podsećaju na čoveka – prevodioca koji obavlja simultano prevođenje nekog govora sa jednog jezika na drugi, uporedo dok govornik govori. S druge strane, kompajleri podsećaju na čoveka – prevodioca koji dobije pisani tekst na jednom jeziku, a predaje kao rezultat svoga rada pisani tekst na drugom jeziku.Kompajlirani programi izvršavaju se mnogo brže u odnosu na interpretirane programe. Naime, u slučaju interpretera, naredbe koje se ponavljaju (recimo, u nekom ciklusu), prevode se svaki put ispočetka(nakon čega interpreter svaki put "zaboravlja" njihov prevod), što nesumnjivo troši vreme. Međutim, interpreteri imaju i svojih prednosti. Interpretirani program je lako prekinuti u bilo kojem trenutku, nakon čega možemo obaviti neke izmjene u programu i nastaviti izvođenje od mesta prekida, što nije lako izvodljivo (ponekad i nemoguće) u kompajliranim programima. Stoga su razvoj i ispravka interpretiranih programa znatno jednostavniji nego u slučaju kompajliranih programa. Dalje, neki od jezika po svojoj prirodi nisu pogodni za kompajliranje, nego samo za interpretiranje. Tu se prvenstveno misli na neproceduralne jezike, koji se uglavnom interpretiraju (kompajleri za neproceduralne jezike su prava retkost). Od proceduralnih jezika najčešće se interpretira BASIC (iako postoje i kompajleri za BASIC),dok se FORTRAN, Pascal i C isključivo kompajliraju. Međutim, današnji kompajleri za Pascal i C pružajugotovo sve pogodnosti koje pružaju interpreteri, tako da je danas rad sa ovim jezicima udoban kaonekad rad u BASIC-u. Napomenimo još da postoje i hibridni prevodioci (na primjer, tzv. P-kod kompajlerii run-time interpreteri) koji kombiniraju tehnike koje koriste kompajleri i interpreteri. Ovakvi prevodioci najčešće se koriste kod programskog jezika Java.

**SOLID**

S.O.L.I.D. dizajn principi predstavljaju kolekciju najbolje prakse za objektno-orjentisan dizajn. Svi dizajn paterni koje su zapisali Gang of Four odgovaraju u određenoj formi ovim principima. Naziv S.O.L.I.D. dolazi iz prvih slova svakog principa: 


• Single Responsibility Principle (SRP) 40
• Open-Close Principle (OCP)
• Liskov Substitution Principle (LSP) 
• Interface Segregation Principle (ISP) 
• Dependency Inversion Principle (DIP)

SINGLE RESPONSIBILITY PRINCIP Princip SRP (Single responsibility principle - princip o samo jednoj odgovornosti) je u bliskoj vezi sa SoC (Separation of Concerns - razdvajanje odgovornosti). On govori da svaki objekat treba da ima jedan fokus. Pridržavanjem ovog principa, izbegava se problem monolitnih klasa, što predstavlja softverski ekvivalent za švajcarski nož. Ako su objekti koncizni, povećava se čitljivost i omogućava lakše održavanje sistema
Princip OCP (Open-close principle - otvoren-zatvoren princip) govori da klasa treba da bude otvorena za proširenja a zatvorena za izmene. Drugim rečima, treba omogućiti dodavanje novih karakteristika i proširenje klase bez promene unutrašnjeg ponašanja postojećih metoda. Princip teži da se izbegne menjanje postojeće klase i drugih klasa koje od nje zavise, jer će to dovesti do pojavljivanja velikog broja grešaka u samoj aplikaciji.
Princip LSP (Liskov substitution principle - Liskov princip zamene) govori da bi trebalo omogućiti korišćenje bilo koje izvedene klase na mestu klase roditelja i da bi ta klasa trebala da se ponaša na isti način bez izmena. Ovaj princip je u skladu sa OCP principom jer osigurava da izvedena klasa ne utiče na ponašanje klase roditelja.
Cilj ovog principa je dodeljivanje novog interfejsa grupama metoda koje imaju isti fokus kako bi se izbeglo da klijent mora da implementira jedan veliki interfejs i veliki broj metoda koje mu nisu potrebne. Prednost ovog principa se ogleda u tome da klase koje žele da koriste iste interfejse, treba da implementiraju samo određen skup metoda.
Princip DIP se bazira na izolovanju klasa od konkretne implementacije kako bi zavisile od apstraktnih klasa i interfejsa. On promoviše kodiranje bazirano na interfejsima, a ne na implementaciji. Ovo pospešuje fleksibilnost u okviru sistemam, osiguravajući da kod nije čvrsto vezan za jednu implementaciju. DI predstavlja dobavljanje klase nižeg nivoa i zavisne klase kroz konstruktor, metodu ili properti. Zavisne klase se mogu zameniti interfejsima ili apstraktnim klasama koje će voditi ka slabo povezanim sistemima koji su vrlo dobri za testiranje i laki za izmenu. Dependency Inversion princip (DIP) pomaže u razdvajanju koda tako što osigurava da unutar koda imamo zavisnosti od apstrakcija, a ne od konkretnih implementacija. Ovaj princip je najvažniji u cilju razumevanja dizajn paterna. Dependency Injection (DI) predstavlja implementaciju DIP. Ovi termini se često prepliću a cilj im je da se postigne razdvajanje koda.

**DRY**

Postoji veliki broj uobičajenih dizajn principa koji, kao i dizajn paterni, predstavljaju najbolju praksu i omogućavaju osnovu na kojoj se mogu kreirati profesionalni softveri koji su laki za održavanje.

Don’t Repeat Yourselt (DRY) – ovaj princip nalaže da se izbegne bilo kakvo ponavljanje delova sistema. Ovo se postiže apstrakcijom onih delova koji su zajednički i njihovim smeštanjem na jednu lokaciju. Ovaj princip se ne bavi samo kodom, već bilo kojom logikom koja je duplirana u sistemu.

**KISS**

Keep It Simple Stupid (KISS) – veoma često softverska rešenja budu suviše komplikovana. Cilj KISS principa je da kod bude jednostavan i da se izbegne nepotrebna kompleksnost


**Programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno programiranje, deklerativno programiranje)**

Pre objektno orjentisanog pristupa, svaki program je predstavljao interakciju modula i podprograma. Programiranje je bilo proceduralno, što znači da je postojao glavni tok koda koji je određivao različite korake koje je trebalo izvršiti. Objektno orjentisani dizajn predstavlja prekretnicu u dizajniranju softvera. On omogućava da se program tretira kao skup objekata koji vrše interakciju pri čemu svaki od njih sadrži svoje sopstvene podatke i ponašanje. Opšte prihvaćena definicija OOD-a (Object Oriented Design) se može naći u knjizi "Design Patterns: Elements of Reusable Object-Oriented Software" čiji su autori Erich Gamma, Richard Helm, Ralph Johnson i John Vlissides. Celokupna suština OOD je sadržana u sledećoj rečenici: "Moraju se pronaći odgovarajući objekti koji će biti izdeljeni po odgovarajućoj granularnosti, definisati interfejsi klasa i hijerarhija nasleđivanja, i ustanoviti osnovne relacije između njih". U istoj knjizi se takođe navodi da "dizajn mora biti specifičan za dati problem ali u isto vreme i dovoljno opšt, da bi odgovorio na buduće probleme i zahteve". U objektno-orjentisanom programiranju, u sklopu opisa problema, potrebno je uočiti entitete (jedinice posmatranja) koji se nalaze u svetu (domen) u kojem se nalazi i problem koji se rešava. Potrebno je uočiti koji se entiteti nalaze u svetu, opisati njihove osobine i navesti operacije nad njima a kojima se problem rešava. U objektno-orjentisanoj terminologiji, entiteti su opisani klasama, osobine su atributi, a operacije su metode.

Funkcionalno programiranje

Kako softver biva kompleksniji postaje sve važnije struktuirati ga na pravi način. Dobro struktuiran softver je lakši za pisanje, za razumevanje i pronalaženje nedostataka, pruža kolekciju modula koji mogu biti ponovo korišćeni redukujući buduću cenu razvoja. Konvencionalni programski jezici koji naglašavaju proceduralno programiranje imaju očigledne limita sa stanovišta modularizacije, dok oni koji naglašavaju objektno orijentisan način programiranja struktuiranje rešenja nameću paradigmom.
U funkcionalnom programiranju alati koji pomažu u uspostavljanju modulariteta leže u drugačijim gradivnim (logičkim) konceptima u odnosu na objektno programiranje

Funkcionalno Funkcionalno programiranje programiranje - uvod • Razlike u odnosu na druge paradigme u programiranju – nepromenljivi (nemutabilni) parametri funkcija • funkcije služe za preslikavanje ulaznih podataka u izlazne – funkcije su "građani prvog reda" • postoje funkcijski literali, promenljive • funkcije mogu biti prenete kao parametri drugih funkcija • funkcije mogu da vrate funkcije kao svoje rezultate
U užem smislu:
– programiranje bez promenljivih, dodela ili kontrolnih struktura
• U širem smislu:
– programiranje sa akcentom na upotrebi funkcija
• Funkcije postaju vrednosti koje se
– proizvode
– konzumiraju
– sastavljaju
• Funkcionalan jezik pojednostavljuje ovakav pristup
– funkcije mogu biti definisane unutar drugih funkcija
– funkcije mogu biti parametri i rezultati drugih funkcija
– postoje osnovne operacije koje omogućavaju sastavljanje funkcija

Deklarativno programiranje 

Deklarativno programiranje se često definiše kao bilo koji stil programa koji nije imperativ. Izvestan broj drugih zajedničkih definicija postoji da pokuša da se taj termin osim jednostavnog kontrasta sa imperativnim programiranjem definiše. Na primer:
•	Program koji opisuje šta proračun treba izvoditi, a ne kako da ga izračuna
•	Bilo koji programski jezik koji nema nuspojava (ili preciznije, je referentno transparentna)
•	Jezik za korespondenciju sa stavom za matematičku logiku.[4]
Ove definicije se preklapaju značajno.
Deklarativno programiranje je u suprotnosti sa imperativom i procesnim programiranjem. Deklarativno programiranje je ne imperativ stila programiranja u kome programi opisuju svoje željene rezultate bez eksplicitnog listinga komandi ili koraka koji se moraju obavljati. Funkcionalni i logički programski jezici se odlikuju u stilu deklarativnog programiranja. U logičkim programskim jezicima, programi se sastoje od logičkih iskaza, a program izvršava tražeći dokaze o izjavama.
U čistom funkcionalnom jeziku, kao što je Haskell, sve funkcije su bez neželjenih efekata, i promene stanja su samo predstavljene kao funkcije koje transformišu državu, koja je eksplicitno predstavljena kao prva klasaobjekta u programu. Iako čisti funkcionalni jezici su ne imperativ, oni često daju objekat za opisivanje efekta funkcije kao niz koraka. Ostali funkcionalni jezici, kao što su Lisp, OCaml i Erlang, podržavaju mešavinu procesnog i funkcionalnog programiranja.
Neki logički programski jezici, kao što je Prolog, i jezici upita baze, kao što je SQL, dok je deklarativan u principu, takođe podržavaju proceduralni stil programiranja.
Deklarativne – opisujemo šta znamo o problemu i šta opisujemo šta znamo o problemu i šta želimo da dobijemo rešavajući ga, a sistem (interpreter) sam dolazi do postupka za rešavanje problema. Primeri deklarativnih jezika su Prolog i SQL.

Proceduralne – dajemo računaru kompletan skup dajemo računaru kompletan skup instrukcija kojim se rešava problem, tj. dajemo mu algoritam za rešavanje zadatka (pa se zovu i algoritamski). Tu spadaju: spadaju: Pascal, Cobol, C, Basic, Fortran, mašinski,... Pascal, Cobol, C, Basic, Fortran, mašinski,...

Metodologija programiranja se može podijeliti na proceduralno i neproceduralno komuniciranje sa računarom.
 Kod proceduralnog komuniciranja, neophodno je računaru opisati precizan postupak rešavanja nekog problema.
Kod neproceduralnog komuniciranja računaru treba da saopćimo šta želimo da uradimo, a ne kako to treba da se radi.


---------------------------------------------------------------------------------------------
**- abstract class vs interface**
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


**- virtual method**
virtuelni metod neke klase je metod koji nije implementiran, vec je samo deklarisan, takle nema telo.

**- static method vs instance method**
instance metod je metod koji zahteva da napravimo objekat koji je intanca neke klase.Preko tog objekta pozivamo instace metod.
primer: 
Var arrayInstace = new Array();
(napravili smo objekat , arrayInstace, koje je instanca klase Array)
arrayInstace.isArray(„nesto“); instance metod smo pozvali.

Static metod pozivamo direktno , dakle ne moramo da pravimo objekat klase, nego Klasa.staticMetod();
Array.isArrray(„nesto“); -staticni metod smo pozvali




**- method overload vs override**
Metod  overload se vezuje za OOP programiranje.
To je koncept kada unutar iste klase imamo vise metoda s istim imenom, ali sa razlicitim parametrima.(razlicit broj parametara ili razlicit tip parametra).
Koristimo ga da ne bi izmisljani nova imena metoda, nego vise metoda s istim imenom, a po parametrima odlucujemo koji cemo metod da pozovemo.
Overriding  je kada imamo roditelj klasu i u njoj neki metod, zatim roditelj klasa se nasledi na dete klasu, tj dete klasa extenduje roditelj klasu, a mi u dete klasi imamo isti metod (mora da bude isto ime, isti parametri i isti return type).
U tom slucaju je mozemo da biramo koji metod cemo da pozovemo , da li iz roditelj ili dete klase.
To radimo tako sto pravimo instancu objekta s reci new.

**- design patterns (singleton, factory, decorator)**
30. Design Patterns (Singleton, Factory, Decorator)
Design Patterni predstavljaju rešenja za određene probleme koji se često javljaju prilikom razvoja softvera. Oni ne predstavljaju gotova rešenja, već daju niz koraka i uputstava kako da se do rešenja dođe. Design paterni se mogu shvatiti kao iskustvom dokazana najbolja praksa za realizovanja rešenja određenog softverskog probelma.
Neki od design patterna su sledeći:
-Singleton-Design pattern koji se koristi kada je potrebno da se instancira samo jedan objekat neke klase i da se obezbedi pristup tom objektu. Iako deluje prilicno jednostavno, singleton design pattern mora da obezbedi dosta stvari:kako da se obezbedi da klasa ima samo jednu instancu, kako da se toj jednoj instanci lako pristupi, kako da klasa kontroliše, tj spreči dalje instanciranje.
Kad se koristi singleton? State objekti su često singleton. $ iz JQuery-ja je možda singleton, Document iz Document Object modela. Sve Manager klase-npr DataBase manager: ukoliko nam je potrebna neka klasa koja komunicira sa bazom, želimo samo jednom da je instanciramo, jer nam je potrebno da samo kroz jedan portal pristupamo bazi.
-Decorator-Design pattern koji omogućava da se jednoj instanci neke klase doda neko ponašanje, ali tako da se ne promeni sama klasa i njene druge instance. U nekim slučajevima dekorator se može shvatiti kao zamena za pravljenje podklase klase. Dekorator se još zove i wrapper. Dekorator može biti withrouter() funkcija koju smo koristili u react-u, ona je omogućavala nekoj komponenti koja nije obuhvaćena <Router> tagovima da takođe ima pristup rutama.
-Factory Pattern-pattern za implementaciju metode koja rešava problem instanciranja objekta ali tako da ne mora unapred da zna o kojoj se klasi radi. Ovaj pattern omogućava da se definiše metod koji instancira objekte klase, ali da tek podklasa overriduje taj metod gde će definisati koja se klasa zapravo instancira.
-MVC-Model View Controller-Design pattern koji koristi Loose coupling princip- To je pattern koji deli aplikaciju u tri međusobno povezana dela. Model predstavlja deo koji poseduje neke podatke i logiku po kojoj se ti podaci menjaju. View predstavlja vizualizaciju podataka koje model ima. Model i View su povezani samo preko Controllera i nikako drugačije i on definiše način nak koji su Model i View povezani. Ovaj pattern omogućava da se proizvodi univerzalniji kod koji je moguće ponovo upotrebiti kao i da se omogući nezavisan paralelan razvoj model i view dela.


**- Sta je to `unit testing`?**
Unit testing je proces testiranja kada nasu aplikaciju razbijemo na delove, zatim svaki deo odvojeno testiramo. 
Poenta je da napisemo testove koji se izvrsavaju kada bilo sta od koda promenimo.Na taj nacin lakse pronadjemo bug.

**- Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?**

Continuous Integration predstavlja moderan princip rada prilikom razvijanja softvera. Sastoji se od toga da se zadaci podele unutar tima na najmanje moguće celine. Od svakog člana tima se očekuje da u određenom roku svoj zadatak ispuni i da ga odmah integriše u globalni projekat. Ovakav način rada je ispraćen alatima i servisima koji omogućavaju što lakšu integraciju:
-scm-source controle manager (npr git) omugućava da članovi unutar tima rade na istom projektu, svako na svom delu projekta, brzo i lako svoj deo rada spajaju sa globalnim projektom. Kod gita ovo znači razvijanje dela koda na spostvenoj grani i merge-ovanje sa glavnom granom.
-unit testing: automatski testovi koji se prave za pojedinačne parčiće koda koji omogućavaju da se automatski testira da li kod u svakom trenutku ima svu zahtevanu funkcionalnost.
Continuous Delivery je dodatak Continuous Integration principu. On podrazumeva mogućnost da u svakom trenutku kada su pojedinačni delovi koda integrisani, postoji globalni kod koji je validan za produkciju. Pored svih testova koji se prolaze prilokom integracije delova koda, potrebno je da sve dodatne radnje koje su potrebne da bi se dobio kod za produkciju, takođe budu automatizovane. Za naš nivo znanja ovo se može shvatiti da buildovanje (bundleovanje) projekta se u svakom trenutku može izvršiti pokretanjem jedne komande.


- https://www.d.umn.edu/~gshute/softeng/principles.html
- https://en.wikipedia.org/wiki/Scrum_(software_development)
- https://try.github.io/levels/1/challenges/1

# Algorithms and Data Structures
- min/max of two numbers
- is positive/negative number
- sum of numbers array
- min/max of numbers array
- bubble sort
- min/max of numbers array using sort
- swap two numbers
- swap two numbers without using third variable
- string to integer conversion
- string reversal
- string reversal in place
- check if string is a palindrome
- check if string is an anagram
- binary search
- word counter (count number of words in a file)
- fizz-buzz
- custom implementation of linked list
- custom implementation of stack
- linked list vs array
- Euclidean algorithm
- Fibonacci numbers
- Sta je to algorithm complexity?

# HTML/CSS
- https://www.makeuseof.com/tag/simple-html-code-learn-minutes/
- https://jgthms.com/web-design-in-4-minutes/
- https://cvan.io/flexboxin5/
- http://book.mixu.net/css/5-tricks.html
- https://flukeout.github.io/
- https://getbootstrap.com/docs/4.0/getting-started/introduction/
- https://medium.freecodecamp.org/learn-bootstrap-4-in-5-minutes-da94728efe41

# JavaScript
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript
- http://eloquentjavascript.net/06_object.html
- http://es6-features.org
- https://medium.com/javascript-scene/the-two-pillars-of-javascript-ee6f3281e7f3
- https://medium.com/javascript-scene/the-two-pillars-of-javascript-pt-2-functional-programming-a63aa53a41a4

# JavaScript in Browser
- https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
- https://alligator.io/js/introduction-localstorage-sessionstorage/

# JQuery
- http://blog.webagesolutions.com/archives/138/comment-page-1

# React.js (React Router, Redux)
- https://reactjs.org/tutorial/tutorial.html
- https://www.robinwieruch.de/minimal-react-webpack-babel-setup/
- https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf
- https://github.com/facebook/flux/tree/master/examples/flux-concepts
- https://code-cartoons.com/a-cartoon-guide-to-flux-6157355ab207
- https://code-cartoons.com/a-cartoon-intro-to-redux-3afb775501a6
- https://redux.js.org/basics

# HTTP(S)
- https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works
- https://dev.opera.com/articles/http-basic-introduction/
- https://robertheaton.com/2014/03/27/how-does-https-actually-work/
- https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html
- http://blog.teamtreehouse.com/the-definitive-guide-to-get-vs-post

# AJAX (Promise, Fetch)
- https://spring.io/understanding/javascript-promises
- https://medium.com/front-end-hacking/ajax-async-callback-promise-e98f8074ebd7
- https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

# Python (Flask, RESTful API, SQLite, SQLAlchemy ORM)
- https://www.stavros.io/tutorials/python/
- https://automatetheboringstuff.com/chapter11/
- http://flask.pocoo.org/docs/0.12/quickstart/#a-minimal-application
- https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask
- https://tutorialzine.com/2016/01/learn-sql-in-20-minutes
- https://docs.python.org/2/library/sqlite3.html
- http://docs.sqlalchemy.org/en/latest/orm/tutorial.html#declare-a-mapping
- https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Website_security

# Technical Interview Questions
- https://www.toptal.com/html5/interview-questions  
- https://www.toptal.com/css/interview-questions  
- https://www.toptal.com/javascript/interview-questions  
- https://www.toptal.com/react/interview-questions  
- https://www.toptal.com/web/interview-questions  
- https://www.thesoftwareguild.com/faq/common-interview-questions-for-programmers/  

# Projects
- Pomodoro Timer (JQuery, Twitter Bootstrap)
- NY Times Archive Explorer (React.js)
- To Do web app (React.js, React Router, Redux, Flask, SQLite)




*Osnovi objektno orejentisanog programiranja*

- klasa je template na osnovu koga se kreiraju (instanciraju) objekti klase
- objekat je "instance" (instanca) klase
- klasa sadrzi ponasanja (metode) i podatke (atributi; kazemo i field-ovi a i property-ji)
- klasa zaokruzuje ponasanja i podatke po smislu, dakle u skladu sa nekim realnim objektom na osnovu koga se klasa modeluje
- npr. ako modelujemo klasu `Automobil` od podatka cemo imati broj motore, kubikazu itd, a od ponasanja kreni, stani itd.
- pridevi koji opisuju neki objekat iz realnog sveta pretvaraju se u atribute klase
- glagoli koji opisuju radnje koje neki objekat iz realnog sve obavlja pretvaraju se u metode klase
- skup svih ponasanja (metoda) klase nazivamo interfejs klase
- u nekim programskim jezicima mozemo da zabelezimo samo interfejs klase na sledeci nacin:
```
interface A {
	doSomething();
}
```
- metode u interfejsu su samo deklarisane, dakle nisu implementirane, tj. nemaju "body" deo
- u JavaScript-u nemamo kljucnu rec `interface`
- virtuelni metod neke klase je metod koji nije implementiran, vec je samo deklarisan (kao kod interfejsa)
- interfejs ima sve metode samo deklarisane
- abstraktna klasa je klasa koja ima barem jedan virtuelni metod
- u JavaScript-u nemamo nacin da definisemo virtuelni metod pa samim tim ni abstraktnu klasu
- jedna od vaznih osobina abstrakten klase je da ne moze da se instancira objekat abstraktne klase
- objekat instanciramo (kreiramo) pomocu kljucne reci `new`: `obj = new SomeClass()`
- dakle, ukoliko je klasa abstraktna ne mozemo da uradimo sledece: `obj = new SomeAbstractClass()` (mozemo da napisemo ali ce se prilikom izvrsavanja dogoditi neki Exception, interpreter ce prekinuti izvrsavanje i prijaviti gresku)
- objektno orjentisano programirnje pociva na sledecim konceptima: nasledjivanje (inheritance), enkapsulacija (encapsulation) i polimorfizam (polymorphism) 
- nasledjivanje: izvedena klasa (ona koja nasledjuje) preuzima sve metode i atribute bazne klase (one koja je nasledjena)
- enkapsulacija: sprecavanje da source code koji je van definicije klase poziva metode ili koristi atribute objekta 
- polimorfizam: kada se pozove metod objekta izvedene klase bice izvrsen ili taj metod ako postoji ili metod bazne klase
- u JavaScript-u ne mozemo da ostvarimo enkapsuliranje jer se za to koriste modifikatori `private` i `public` koji u JavaScript-u ne postoje
- evo primera u pseudo source code-u koji oslikava sta znaci enkapsuliranje:
```
class A {
	public x(){}
	private y(){}
}
a = new A();
a.x(); // ovo je dozvoljeno jer je metod "x" public (javni) metod
a.y(); // ovo je nije dozvoljeno jer je metod "y" private (privatni, interni) metod
```
- evo primera u JavaScript-u koji oslikava nasledjivanje:
```
class B {
	log(msg){
		console.log(msg);
	}
}
class A extends B {
	
}
let a = new A();
a.log('hello');
```
Ovaj primer radi jer klasa A nasledjuje klasu B koja ima metod log inace bi interpreter prijavio gresku da log nije funkcija.
- iako JavaScript ne podrzava koncept virtuelne metode ipak mozemo da se "snadjemo" tako sto cemo da u implementaciji metoda koji zelimo da izvedene klase obavezno implementiraju bacimo (`throw`) gresku kako bismo naterali izvedenu klasu da implementira taj metod (kazemo da izvedena  klasa `override`-uje metod bazne klase):
```
class AC {
	doSomething(){
		throw 'Not imlemented!'
	}
}
``` 
- prethodnim "trikom" smo prakticno definisali  abstraktnu klasu
- sledeci problem sto se tice prethonde "look a like" abstraktne klase je sto mozemo da napravim objekat te klase a strogo gledano to ne bi trebalo da je moguce; ipak i  tu mozemo da primenimo jedan trik - da u konstruktoru "abstrakten klase" prijavimo gresu:
```
class AC {
	constructor(){
		if (this.constructor === AC) {
            throw 'Abstract class "AC" cannot be instantiated directly.'; 
        }
	}
   
	doSomething(){
		throw 'Not imlemented!'
	}
}

ac = new AC(); // prijavljuje gresku
```
- sta je "konstruktor" - metod koji se poziva kada se izvrsava `new SomeClass()`
- ikao nemamo `private` i `public` kljucne reci mozemo sebi i drugima pomoci da znamo sta zelimo da se koristi van klase a sta ne usvajanjem konvencije (dogovora) da privatne metode pocinju sa donjom crtom:
```
class X {
	_log(){

	}
	doSomething(){

	}
}
x = new X();
x._log(); // ovo radi ali "ne bi trebalo" to da radimo ukoliko smo se dogvorili da privatne metode pocinju sa donjom crtom
```
- `this` vs `super`: "this" koristimo da iz jednog metoda klase pozovemo metod iste klase a "super" da pozovemo metod bazne klase:
```
class App extends React.Component {
	constructor(props){
		super(props)
	}
}
```
- u JavaScript-u ime za konstruktor metod je uvek isto: `constructor`
- "method overload": kada se dve metode klase zovu isto ali imaju razlicit potpis, tj. spisak parametara

