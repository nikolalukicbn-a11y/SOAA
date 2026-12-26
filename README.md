# SOAA - domaći zadaci

Samoobučavajući i adaptivni algoritmi, FTN Novi Sad.

| Zadatak | Notebook | Colab |
|---|---|---|
| Domaći 1 - Multiarm Bandit | [domaci1_bandit.ipynb](domaci_1/domaci1_bandit.ipynb) | [Otvori u Colabu](https://colab.research.google.com/github/KORISNIK/soaa-domaci/blob/main/domaci_1/domaci1_bandit.ipynb) |
| Domaći 2 - Lavirint (alternativni, stohastički) | [domaci2_lavirint.ipynb](domaci_2/domaci2_lavirint.ipynb) | [Otvori u Colabu](https://colab.research.google.com/github/KORISNIK/soaa-domaci/blob/main/domaci_2/domaci2_lavirint.ipynb) |

## Domaći 1 - Multiarm Bandit

Uticaj parametara `eps` i `p` (`alfa = 1 - p`), promenljivo `p` tokom obuke, uticaj početnih q-vrednosti, rad sa naučenim `q` uz `eps = 0` i nestacionarni banditi (male kontinuirane i nagle promene).

## Domaći 2 - Lavirint

Lavirint 8x8 sa teleportom i 8 akcija, u kom se izabrana akcija izvršava sa verovatnoćom `p`. Implementirani su value iteration i policy iteration (V i Q), uz ablacionu studiju za `p` = 1, 0.9, 0.75 i 0.6. Optimalne politike su u fajlu [optimalna_politika.json](domaci_2/optimalna_politika.json).

## Pokretanje

Notebookovi rade u Google Colabu bez dodatnih instalacija (Runtime → Run all). Lokalno su potrebni Python 3.10+, `numpy` i `matplotlib`. Rezultati su već sačuvani u notebookovima.


## Kreatori

Zarić Đorđe (poznatiji kao Đoka Đamija) RA 44/2023
Sir Niggamus Jr RA 45/2023
Lukić Nikola RA 47/2023
Vignjević Strahinja RA 56/2023
