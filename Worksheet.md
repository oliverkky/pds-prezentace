| Téma                                               | Jaký problém řeší a jak                                                                                                                  |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Úvod / fyzika**                                  | Vysvětluje, proč hráči vidí různě starý stav světa. Signál má konečnou rychlost, zpoždění kolísá a pakety se mohou ztratit.              |
| **Deterministický lockstep**                       | Šetří přenos dat. Všichni si vymění vstupy pro daný krok a stejný stav vypočítají sami. Chybějící vstup může všechny zdržet.             |
| **Rollback netcode**                               | Umožňuje pokračovat, i když vstup soupeře ještě nedorazil. Hra ho odhadne a při chybě přepočítá poslední kroky.                          |
| **State Synchronization**                          | Opravuje rozdíly mezi běžícími simulacemi. Vedle vstupů posílá i stav vybraných objektů.                                                 |
| **Autoritativní klient–server**                    | Určuje, kdo rozhoduje o výsledku. Server ověřuje vstupy a spravuje závazný stav hry.                                                     |
| **P2P a listen server**                            | Umožňují hrát bez dedikovaného herního serveru. V P2P komunikují hráči mezi sebou. U listen serveru je jeden z hráčů zároveň autoritou.  |
| **MMO, shardy a Time Dilation**                    | Řeší velký počet hráčů. Shardy rozdělí hráče mezi kopie zóny či světa. Time Dilation zpomalí společnou simulaci, když ji server nestíhá. |
| **Client-Side Prediction a Server Reconciliation** | Zrychlují odezvu vlastního pohybu. Klient ho zobrazí hned a po potvrzení serveru případnou odchylku opraví.                              |
| **Lag Compensation**                               | Řeší, podle jakého okamžiku posoudit výstřel. Server testuje zásah proti historické poloze cíle, kterou střelec přibližně viděl.         |

> Je tam nějaký vztah/etymologie mezi vstupem a jménem?

Pokud myslíš **vstupy hráčů** a **názvy synchronizačních technik**, názvy většinou popisují, co hra se vstupy nebo stavem dělá:

- **Lockstep** znamená „společným krokem“. Všichni postupují po stejných krocích simulace se stejnou sadou vstupů.
- **Rollback** znamená „návrat zpět“. Když dorazí jiný vstup, než hra odhadla, vrátí simulaci a přepočítá ji.
- **State Synchronization** znamená „synchronizace stavu“. Název odkazuje na předávání stavu objektů, který pomáhá opravit odchylky.

Pokud „jménem“ myslíš konkrétní termín z prezentace, který?