# 2.a) Deterministický lockstep (4 minuty)

### Časový harmonogram prezentace
* **Slide 1 (0:00–1:00):** Replikace stavového automatu (SMR) a optimalizace datového toku
* **Slide 2 (1:00–2:00):** Časování simulace: Diskrétní tahy a synchronizační bariéra
* **Slide 3 (2:00–3:15):** Bitový determinismus a riziko rozpadu stavů (*Desync*)
* **Slide 4 (3:15–4:00):** Bezpečnostní slabiny a vektory útoků (Cheating)

---

## Slide 1 — Replikace stavového automatu (SMR) a datový tok
*Časová dotace: 1:00*

### Výchozí motivace
* V komplexních hrách (např. *Age of Empires II*, *StarCraft II*, *Factorio*) se v reálném čase pohybují tisíce nezávislých entit.
* Přenášet po síti kompletní stav světa (souřadnice, rotace, životy) pro každou entitu zvlášť by vedlo k zahlcení sítě.

### Aplikace State Machine Replication (SMR)
* **Princip:** Každý klientský uzel provozuje vlastní instanci hry jako deterministický stavový automat. Pokud všechny uzly začnou v identickém počátečním stavu $S_0$, sdílejí stejnou přechodovou funkci $F$ a aplikují stejnou posloupnost vstupů $I$ ve shodném pořadí, dospějí k totožnému výslednému stavu:
  $$S_{t+1} = F(S_t, I_t)$$
* **Datový tok:** Po síti neputuje výsledný stav světa, ale **výhradně vstupy hráčů**.
* **Přínos:** Minimální nároky na šířku pásma, zcela nezávislé na počtu objektů na mapě.

---

## Slide 2 — Časování: Diskrétní tahy a synchronizační bariéra
*Časová dotace: 1:00*

### Diskrétní kroky
* Herní simulace neběží spojitě, ale je rozdělena na pevné časové úseky (např. 100 ms = 10 simulačních tahů za sekundu), které jsou oddělené od vykreslovací smyčky grafiky (FPS).
* Problém synchronizace stavu se tak redukuje na dosažení shody o globálním pořadí vstupů (Total Order) v rámci každého tahu.

### Plánování do budoucnosti (Input Delay)
* Vstup zadaný hráčem v tahu $T$ se nevykoná okamžitě – označí se časovým razítkem budoucího tahu $T + 2$ (rezerva 200 ms) a rozešle ostatním uzlům.
* Tento záměrný *input lag* vytváří časovou rezervu, která maskuje běžnou síťovou latenci a dává paketům prostor dorazit ke všem hráčům včas.

### Bariéra a úzké hrdlo systému
* Před výpočtem tahu $T + 2$ narazí každý klient na synchronizační bariéru: nesmí spustit simulaci, dokud nemá v paměti pakety se vstupy pro daný tah od všech účastníků (při nečinnosti musí klient poslat prázdný paket `No-Op`).
* **Bottleneck:** Rychlost celé hry je diktována nejpomalejším uzlem v síti. Výpadek nebo vysoká latence jednoho hráče zastaví simulaci všem ostatním.

---

## Slide 3 — Bitový determinismus (Proč se světy rozpadají)
*Časová dotace: 1:15*

### Nulová tolerance odchylek
* Uzly se nesmí shodnout jen „přibližně“, ale do posledního bitu v paměti. Odchylka jediného bitu vyvolá lavinový rozpad simulací, kdy se herní světy jednotlivých hráčů nenávratně rozejdou.

### Hlavní zdroje nedeterminismu v praxi
1. **Plovoucí desetinná čárka (IEEE 754):** Různé architektury procesorů (x86 vs. ARM), instrukční sady (SSE vs. AVX) i optimalizace kompilátoru mohou odlišně zaokrouhlovat typy `float` a `double`. Herní fyzika se proto musí implementovat v celých číslech pomocí aritmetiky s pevnou řádovou čárkou (Fixed-Point Math), případně striktním vynucením IEEE-kompatibilních instrukcí, zákazem asociativních optimalizací a použitím vlastních deterministických matematických knihoven.
2. **Deterministická náhoda (PRNG):** Všichni klienti využívají identický generátor pseudonáhodných čísel inicializovaný stejným počátečním *seedem* a volají jej v naprosto shodném pořadí.
3. **Pořadí zpracování entit:** Objekty na mapě se musí vyhodnocovat v přísně daném pořadí (např. vzestupně podle ID), což výrazně omezuje možnosti paralelizace herní logiky na více vláken.

### Detekce chyb synchronizace
* Na konci každého tahu klienti spočítají kontrolní součet (hash) ze stavu své paměti a vymění si jej. Při detekci neshody hra vyhlásí chybu synchronizace a ukončí zápas.

---

## Slide 4 — Bezpečnostní slabiny a útoky
*Časová dotace: 0:45*

Důvěra v klientské uzly a nutnost držet kompletní stav hry lokálně otevírá prostor pro tři specifické druhy podvádění:

### 1. Pasivní čtení paměti
* Aby klient dokázal sám odsimulovat celý svět, musí mít v paměti pozice všech nepřátelských jednotek – včetně těch skrytých v mlze (*Fog of War*). Cheater nic nemění ani neposílá po síti, pouze čte vlastní operační paměť (RAM).

### 2. Úmyslné vyvolání desyncu
* Prohrávající hráč přepíše v paměti jedinou proměnnou (např. počet životů své jednotky), čímž záměrně rozbije shodu kontrolních součtů. V čistém P2P prostředí bez centrální autority nelze určit viníka a zápas se zruší bez započítání prohry.

### 3. Zneužití bariéry
* **Útok:** Útočník zadrží svůj paket pro tah $T$, počká na bariéře na vstupy poctivých hráčů, přečte je ze sítě a odešle dokonalou protiakci pro tentýž tah.
* **Obrana v P2P (Commit–Reveal):** Výměna vstupů se rozdělí na dvě fáze. Nejprve si hráči vymění pouze kryptografický **hash** svého vstupu (závazek, který nelze změnit), a teprve po přijetí všech hashů odhalí samotný vstup (daní za to je dvojnásobná latence).
* **Obrana v moderní praxi (Relay Server):** Klienti neposílají vstupy napřímo, ale na centrální relay server. Ten je drží v tajnosti a uvolní je všem najednou až ve chvíli, kdy má kompletní sadu (případně po vypršení timeoutu doplní prázdný vstup `No-Op`).

---

## Použité zdroje
* **L. Lamport:** *Time, Clocks, and the Ordering of Events in a Distributed System* (Communications of the ACM 21(7), 1978, volně dostupné PDF) — https://lamport.azurewebsites.net/pubs/time-clocks.pdf
* **F. B. Schneider:** *Implementing Fault-Tolerant Services Using the State Machine Approach: A Tutorial* (ACM Computing Surveys 22(4), 1990, volně dostupné PDF) — https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf
* **P. Bettner, M. Terrano:** *1500 Archers on a 28.8: Network Programming in Age of Empires and Beyond* (GDC 2001) — https://www.gamedeveloper.com/programming/1500-archers-on-a-28-8-network-programming-in-age-of-empires-and-beyond
* **G. Fiedler:** *Floating Point Determinism* (Gaffer On Games, 2015) — https://gafferongames.com/post/floating_point_determinism/
* **N. E. Baughman, B. N. Levine:** *Cheat-Proof Playout for Centralized and Distributed Online Games* (IEEE INFOCOM 2001, volně dostupné PDF) — https://www.cs.ubc.ca/~krasic/cpsc538a-2005/papers/baughman01cheatproof.pdf
* **J. Yan, B. Randell:** *A Systematic Classification of Cheating in Online Games* (ACM NetGames 2005, volně dostupné PDF) — https://dl.acm.org/doi/epdf/10.1145/1103599.1103606