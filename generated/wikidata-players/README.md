# Giocatori da Wikidata (generati)

File **generati automaticamente** dagli script di `kk-app/tools/wikidata` (estrazione, pulizia, nomi brevi, pubblicazione). Non modificare a mano: si rigenerano e si ripubblicano.

- **Fonte:** Wikidata, licenza CC0 1.0 (https://www.wikidata.org). Citare Wikidata nell'app e nell'informativa.
- **Scaricati dall'app on demand** e conservati sul telefono. L'app confronta `manifest.json` (campo `versione`) con la copia locale e riscarica solo se è cambiata.
- Nessuna immagine: solo dati (carriere, club, anni, nazionalità, ruolo, difficoltà).

## File
| File | Contenuto |
|---|---|
| `manifest.json` | versione (hash del contenuto), data, conteggi, fonte, byte e `sha256` di ogni file |
| `club.json` | `{ idClub: [nomeBreve, codicePaese] }` per tutti i club |
| `giocatori-base.json` | giocatori `iconic` e `known` |
| `giocatori-esperti.json` | giocatori `hard` ed `expert` |

## Giocatore (formato compatto)
```
{ "i": "Q615",            // id Wikidata
  "n": "Lionel Messi",    // nome
  "b": 1987,              // anno di nascita
  "c": "AR",              // nazionalità (ISO 3166-1 alpha-2; anche SU, YU, GB-ENG, GB-SCT, GB-WLS, GB-NIR)
  "r": "forward",         // goalkeeper | defender | midfielder | forward | null
  "d": "i",               // difficoltà: i = iconic, k = known, h = hard, e = expert
  "l": 280,               // pagine Wikipedia (misura di notorietà)
  "k": [["Q7156", 2004, 2021, 0]] }   // periodi: [idClub, dal, al (null = in corso), prestito 0/1]
```
Il nome breve e il Paese di ogni club si leggono in `club.json` con l'`idClub`.
