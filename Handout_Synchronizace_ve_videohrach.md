# Synchronizace ve videohrách

*PDS · Oliver Klinkovský, Dalibor Večeřa, Filip Weissensteiner*

## 1. Úvod

Zpráva po síti nikdy nedorazí okamžitě. **Latenci** zdola omezuje rychlost světla ve vlákně (≈ 200 000 km/s) a k ní se přičítá zpracování a čekání ve frontách. **Ping (RTT)** je doba cesty tam a zpět, **jitter** je kolísání zpoždění jednotlivých paketů. Herní svět se počítá po pevných krocích, kterým se říká **tick**, a číslo ticku slouží jako společná logická značka pořadí. **Snapshot** je stav světa k určitému ticku. Simulace, odesílání stavu a vykreslování přitom běží každé ve vlastní frekvenci. Každá síťová hra musí vyvážit tři požadavky, které jdou proti sobě: **rychlou odezvu na vstup**, **shodu mezi hráči** a **férové rozhodování při různém pingu**.

## 2. Přístupy k synchronizaci:    a) Deterministický lockstep

Lockstep je **replikace stavového automatu (SMR)**. Když všechny uzly začnou ve stejném stavu S₀, používají stejnou přechodovou funkci F a aplikují stejnou posloupnost vstupů, dojdou ke stejnému stavu: S<sub>t+1</sub> = F(S<sub>t</sub>, I<sub>t</sub>). Po síti se posílají jen vstupy. Cílem je dosažení shody o globálním pořadí vstupů (Total Order) v rámci každého tahu. Vstup z tahu T se naplánuje až na tah T+2 **(input delay)**, aby stihl dorazit všem. Před každým tahem stojí **synchronizační bariéra**: tah se spustí až ve chvíli, kdy jsou k dispozici vstupy od všech hráčů. Celá hra proto běží tempem nejpomalejšího uzlu.

Uzly se musí shodovat bit po bitu (**bitový determinismus**). Rozdílné zaokrouhlování `float` se řeší aritmetikou s pevnou řádovou čárkou (fixed-point) nebo striktním IEEE 754. Generátor pseudonáhodných čísel (**PRNG**) musí mít všude stejný seed a volat se ve stejném pořadí. Entity se zpracovávají v pevném pořadí, což omezuje paralelizaci. Rozpad replik (**desync**) se odhalí výměnou hashe stavu. Každý klient má v paměti celý stav světa, takže je zranitelný vůči maphacku, úmyslnému desyncu a čtení cizích vstupů na bariéře (*look-ahead*). Proti look-ahead pomáhá **commit–reveal** (hráči nejdřív pošlou hash vstupu, pak samotný vstup) nebo relay server.

### b) Rollback netcode

**Delay-based** přístup je pesimistický: čeká, až vstup soupeře dorazí. **Rollback** je optimistický. **Predikce vstupu**: chybějící vstup soupeře nahradí jeho posledním známým vstupem a simuluje hned. Před každým snímkem uloží stav do **kruhového bufferu**. Když se predikce ukáže jako chybná, obnoví starý stav a snímky bez vykreslení přepočítá se skutečným vstupem - **resimulace**. Hráč pak vidí, že začátek soupeřovy animace „přeskočí“. Hloubka bufferu určuje **okno predikce** (v knihovně GGRS 8 snímků). Když vstupy chybí déle, hra se zastaví. Proto **lag switch**, úmyslné zadržení paketů pro získání výhody nad protivníkem, má omezený účinek. Rollback potřebuje stejný bitový determinismus jako lockstep a navíc se musí vejít do **rozpočtu snímku**: rollback resimuluje několik snímků v čase pro vykreslení 1 snímku. V praxi se kombinuje s malým input delay (pro menší rollback). Principem odpovídá **spekulativnímu provádění v CPU.** Nejznámější implementací je knihovna GGPO.

### c) State Synchronization

U fyzikálních scén, kde determinismus zaručit nelze, se kromě vstupů posílá i **stav vybraných objektů**: poloha, orientace, rychlost a úhlová rychlost. Příjemce mezi aktualizacemi simuluje dál sám. Pásmo je omezené, takže objekty dostávají místo v paketu podle **priority** a objektu, který se do paketu nevešel, priorita postupně roste. Odchylka se opraví tak, že fyzikální simulace převezme přijatý stav a vykreslení se vyhladí přes několik snímků. Rozdíl oproti **interpolaci snapshotů**: interpolace vykresluje *mezi* dvěma přijatými stavy, a proto se zpožděním, kdežto state sync simuluje *dopředu* od posledního stavu.


## 3. Architektury:
### a) Autoritativní klient-server

Ve **hvězdicové topologii** je server jediným zdrojem pravdy. Jen on počítá logiku i fyziku, klient sbírá vstupy a vykresluje výsledek (**input up, state down**). Simulaci počítá jediný uzel, takže desync nevzniká a determinismus není potřeba. Server se řídí pravidlem **never trust the client** a každý požadavek ověří proti pravidlům hry. Aby provoz nerostl jako O(N²), používá **interest management**: každý klient dostává jen data o relevantních entitách podle prostorového dělení nebo viditelnosti (**PVS**). Výhodou je izolace poruch a možnost připojit se za běhu. Nevýhodou jsou náklady na servery a RTT u každé akce. Zbývají útoky, kterým autorita serveru sama nezabrání: wallhack/ESP (data o soupeřích klient dostává s předstihem), speedhack (brání se mu kontrola časování vstupů) a aimbot.

### b) Peer-to-peer a listen server

V **plné síti (full mesh)** komunikuje každý s každým. Celkový síťový provoz roste kvadraticky, proto se P2P používá pro malé počty hráčů. Přímé spojení prozradí IP adresy hráčů a otevírá cestu k DDoS útokům. Před tím chrání **relay**, který ale neřeší důvěru. Klient navíc parsuje pakety od nedůvěryhodných peerů, takže chyba v parseru může vést ke vzdálenému spuštění kódu. U **listen serveru** je autoritou jeden z hráčů. Je to levné, ale hostitel získává výhodu (**host advantage**) a cheater se může snažit volbu hostitele ovlivnit (**force host**).

**Migrace hosta** musí rozpoznat výpadek (timeout), zvolit nového hostitele a předat mu stav. Starší P2P knihovny volí deterministicky podle replikovaného seznamu hráčů (DirectPlay: nejnižší ID). Pravidlo je stejné jako u algoritmu **Bully**, jen bez výměny volebních zpráv. **Split brain** - může vzniknout víc hostitelů:  při nekonzistentní konektivitě každý klient volí podle svého pohledu na síť.
Dnešní služby proto nového hostitele určují centrálně. Stav (seznam hráčů nebo jako snapshot) se po částech průběžně nahrává do služby, takže poslední změny se mohou ztratit.

### c) MMO, shardy a Time Dilation

Zátěž MMO se dá rozložit dvěma způsoby. **Shardy** (ve WoW Classic i **layers**) jsou paralelní kopie zóny nebo světa, ve kterých se hráči navzájem nevidí. **Prostorové rozdělení** naopak zachová jeden svět a jeho oblasti svěří různým uzlům. Různá data mají různé nároky na **konzistenci**: zastaralou pozici lze opravit, kdežto obchod musí proběhnout jako **atomická transakce**. Když se celá bitva soustředí na jeden uzel, EVE Online použije **Time Dilation a herní čas zpomalí až na 10 % normální rychlosti. Je to řízená reakce na přetížení, při které je zpomalení přijatelnější než rozdělení bitvy.


## 4. Skrývání a kompenzace latence

Při **client-side prediction** klient vlastní vstup okamžitě odsimuluje stejnými pravidly jako server a nečeká celé RTT. **Server reconciliation** opravuje chyby predikce. Vstupy jsou očíslované, server potvrdí stav po určitém vstupu a klient z tohoto stavu znovu přehraje vstupy, které server ještě nepotvrdil. Ostatní hráče klient vykresluje s odstupem mezi dvěma snapshoty (**entity interpolation**), takže na obrazovce se potkávají dva časy: vlastní postava „teď“ a ostatní „před chvílí“.

Střelec tedy míří na minulou polohu cíle. **Lag compensation** to řeší tak, že server uchovává historii hitboxů a výstřel otestuje proti stavu, který střelec viděl. Výsledek pak zapíše do aktuálního stavu. Odtud pochází **zásah za rohem**: obránce je už v krytu, ale server výstřel hodnotí podle staršího stavu. **Okno kompenzace** určuje, jak daleko do minulosti smí server sáhnout, a tím volí kompromis mezi férovostí pro střelce a pro obránce. Nezávisle na tom vzniká **peeker's advantage**: kdo vykoukne zpoza rohu, vidí soupeře dřív, než se soupeři zobrazí.


## Srovnání

|                         | Lockstep                   | Rollback                     | State sync            | Autoritativní server     |
| ----------------------- | -------------------------- | ---------------------------- | --------------------- | ------------------------ |
| Co se posílá            | vstupy                     | vstupy                       | vstupy + stav objektů | vstupy ↑, stav ↓         |
| Determinismus           | bitový                     | bitový                       | ne                    | ne                       |
| Odezva vlastního vstupu | input delay                | ~okamžitá                    | okamžitá              | okamžitá (díky predikci) |
| Typický žánr            | RTS                        | fighting games               | fyzikální co-op       | FPS, MMO                 |
| Hlavní slabina          | nejpomalejší uzel, maphack | CPU rozpočet, vizuální skoky | rozcházení kopií      | náklady, wallhack/ESP    |
**Zdroje:** Bernier (Valve, 2001) · Fiedler, _Gaffer On Games_ · Bettner & Terrano, _1500 Archers_ (GDC 2001) · Stallone, _8 Frames in 16ms_ (GDC 2018) · Schneider, _State Machine Approach_ (1990) · Microsoft, _DirectPlay 4/8 Protocol Specification_ · Photon, _Master Client and Host Migration_ · CCP, _Time Dilation_ · Riot, _VALORANT's Netcode_
