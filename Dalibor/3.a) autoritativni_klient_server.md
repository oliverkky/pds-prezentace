# 3.a) Autoritativní Klient-Server (5 minut)

**Hlavní myšlenka:** Představit hvězdicovou architekturu s dedikovaným centrálním serverem jako jediným držitelem pravdy (*Single Source of Truth*), vysvětlit asymetrický tok dat, optimalizaci přenosu pomocí *Interest Managementu* a zhodnotit kompromisy mezi bezpečností, finančními náklady a síťovou latencí.

### Časový harmonogram prezentace

* **Slide 1 (0:00–1:00):** Topologie, role uzlů a princip *Single Source of Truth*
* **Slide 2 (1:00–2:00):** Asymetrický tok dat (*Input Up, State Down*) a serverová validace
* **Slide 3 (2:00–3:00):** Škálování provozu a *Interest Management*
* **Slide 4 (3:00–4:00):** Architektonické kompromisy (izolace poruch vs. náklady a *Peeker's Advantage*)
* **Slide 5 (4:00–5:00):** Bezpečnostní přínosy a zbývající vektory útoků (Cheating)

---

## Slide 1 — Topologie a princip „Single Source of Truth“
*Časová dotace: 1:00*

### Hvězdicová topologie (Star Topology)
* Klienti spolu nekomunikují napřímo (na rozdíl od P2P lockstepu nebo rollbacku). Veškerá síťová komunikace prochází přes dedikovaný centrální server.

### Rozdělení rolí a Single Source of Truth
* **Autoritativní server (Single Source of Truth):** Drží jediný platný stav herního světa. Jako jediný spouští kompletní herní logiku, fyzikální engine, detekci kolizí a vyhodnocování pravidel. V případě sporu platí výhradně verze serveru.
* **Klient (Dumb Terminal):** Role klienta je zredukována na sběr uživatelských vstupů a vykreslování stavu, který mu server pošle zpět. Nemá rozhodovací pravomoc.

### Osvobození od bitového determinismu
* Protože simulaci světa počítá pouze jeden uzel (server), odpadá nutnost řešit rozdíly v zaokrouhlování `float` aritmetiky napříč různými procesory klientů. Nemůže tak nastat klasický rozpad simulace (*Desync*).

---

## Slide 2 — Asymetrický tok dat a validace na serveru
*Časová dotace: 1:00*

### Asymetrie komunikace
* **Směr Klient $\rightarrow$ Server:** Klient neodesílá výsledný stav své entity (aktuální pozici v prostoru), ale pouze surové vstupy a akční záměry (např. směr pohybu v daném časovém kroku či požadavek na střelbu).
* **Směr Server $\rightarrow$ Klient:** Server zpracuje vstupy všech hráčů a klientům vrací ověřený stav světa (snapshot) – souřadnice, životy a události, které se skutečně staly.

### Zero Trust a Server-Side Validation
* Základní bezpečnostní pravidlo zní *„Never trust the client“*. Server bere každý příchozí paket od klienta jen jako nezávazný požadavek a validuje jej proti pravidlům hry (má hráč dost munice? nestřílí přes zeď? nepřekročil maximální rychlost pohybu?).
* **State Correction:** Pokud klient pošle neplatný požadavek (kvůli cheatu nebo ztrátě paketů), server akci zamítne a v dalším paketu klientovi vnutí svou autoritativní pozici zpět.

---

## Slide 3 — Škálování a Interest Management
*Časová dotace: 1:00*

### Problém kvadratického růstu provozu ($O(N^2)$)
* Kdyby server v každém simulačním kroku (ticku, např. 64× za sekundu) posílal každému ze 100 hráčů kompletní stav všech 100 hráčů a tisíců projektilů, datový tok by rostl kvadraticky a zahltil by síť i klientské procesory.

### Interest Management
* Protože server zná celou mapu, filtruje data pro každého klienta zvlášť a posílá mu jen data o entitách v jeho oblasti relevance:
  * **Prostorové dělení (Spatial Partitioning):** Mapa je rozdělena do mřížky – klient dostává informace jen o entitách ve svém okolí.
  * **Výpočet viditelnosti (PVS – Potentially Visible Set):** Server vyhodnocuje, co hráč reálně může vidět, a data o nepřátelích za zdmi vůbec neodesílá (čímž zároveň brání *Wallhacku*).

### Dynamická prioritizace aktualizací
* Entity v přímém souboji dostávají aktualizace každý serverový tick (64 Hz), zatímco vzdálené nebo statické objekty jen jednou za několik ticků.

---

## Slide 4 — Architektonické kompromisy (Trade-offs)
*Časová dotace: 1:00*

### Výhody: Izolace poruch a Drop-in / Drop-out
* **Nezávislost na nejpomalejším uzlu:** Na rozdíl od lockstepu lag nebo pád jednoho klienta nezastaví hru ostatním – server pokračuje v simulaci dál.
* **Snadné připojování za běhu:** Nový hráč se může kdykoliv připojit do rozběhnutého zápasu, protože mu server jednoduše pošle aktuální stav světa.

### Nevýhody: Náklady a asymetrie latence
* **Finanční a výpočetní náročnost:** Provozovatel musí financovat a škálovat výkonné dedikované servery po celém světě.
* **Latence a Peeker's Advantage:** Každá akce musí urazit cestu *Klient $\rightarrow$ Server $\rightarrow$ Klient* (RTT). Útočník vybíhající zpoza rohu tak díky lokálnímu vykreslení svého pohybu vidí stojícího obránce dříve, než server stihne informaci o jeho vyběhnutí doručit obránci.

---

## Slide 5 — Bezpečnostní slabiny a útoky
*Časová dotace: 1:00*

### Co architektura eliminuje sama
* Přímá manipulace se stavem v paměti klienta (přepsání HP, peněz, nesmrtelnost nebo neomezená munice v RAM) je neúčinná – server si tyto hodnoty drží u sebe a klientské změny ignoruje.

### Zbývající útoky
1. **Wallhack / ESP:** Aby nepřátelé nevyskakovali zpoza rohu pozdě kvůli síťové latenci, musí server poslat jejich pozici klientovi o zlomek sekundy *dříve*, než skutečně vstoupí do zorného pole. Cheaty tato data v RAM přečtou a vykreslí obrysy přes zdi.
2. **Speedhack (Manipulace s časovačem):** Útočník zrychlí systémové hodiny svého PC a posílá serveru pakety se vstupy rychleji, než odpovídá reálnému času. Server se brání striktní kontrolou časových rozestupů a zahazováním nadbytečných vstupů.
3. **Aimbot / Triggerbot (Automatizace vstupů):** Protože klient posílá legitimní vstupy (pohyb myši a kliknutí), server ze sítě nepozná, zda myš ovládá člověk, nebo algoritmus. Zde síťová architektura nestačí a nastupuje klientský anti-cheat.

---

## Použité zdroje


* **Y. W. Bernier:** *Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization* (GDC 2001) — https://developer.valvesoftware.com/wiki/Latency_Compensating_Methods_in_Client/Server_In-game_Protocol_Design_and_Optimization

* **G. Fiedler:** *What Every Programmer Needs To Know About Game Networking* (Gaffer On Games, 2010) — https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/

* **G. Gambetta:** *Client-Server Game Architecture* (Fast-Paced Multiplayer Series) — https://www.gabrielgambetta.com/client-server-game-architecture.html

* **J. Yan, B. Randell:** *A Systematic Classification of Cheating in Online Games* (ACM NetGames 2005, volně dostupné PDF) — https://dl.acm.org/doi/epdf/10.1145/1103599.1103606

* **J.-S. Boulanger, J. Kienzle, C. Verbrugge:** *Comparing Interest Management Algorithms for Massively Multiplayer Games* (ACM NetGames 2006, volně dostupné PDF) — https://dl.acm.org/doi/epdf/10.1145/1230040.1230069
* **Valve Developer Community:** *Source Multiplayer Networking* — https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking