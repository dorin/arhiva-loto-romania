# Changelog

Toate modificările relevante ale arhivei Loto 6/49 sunt consemnate aici.

## [0.4.0] – 2027-01-01

### Corectat – modelul arhivei
- `data/extrageri_2022_arhiva.csv` este registrul unic, cumulativ și continuu: conține extragerile începând din 2022 și va primi toate extragerile din 2027 și din anii următori.
- Eliminat fișierul separat, gol, `data/extrageri_2027.csv`; nu se vor crea registre anuale distincte.
- Actualizate README, procedura, instrucțiunile proiectului și notele de versiune.

### Disclaimer
- Publicată o limitare explicită a responsabilității: datele sunt furnizate în scop informativ, fără garanția corectitudinii, completitudinii sau actualității; utilizatorii trebuie să verifice rezultatele la sursele oficiale.


## [0.3.0] – 2027-01-01

### Modificat
- Închisă arhiva istorică 2022–2026 și redenumit fișierul în `data/extrageri_2022_arhiva.csv`, fără modificarea conținutului numeric sau a statuturilor.
- Creat `data/extrageri_2027.csv` ca registru activ separat pentru anul 2027.
- Actualizate README, procedura și instrucțiunile proiectului pentru noua structură.
- Păstrate rapoartele statistice v0.2.1 ca analiză de referință a perioadei 2022–2026.


## [0.2.1] – 2027-01-01

### Adăugat
- 2026-12-31 principală: 32,39,22,25,26,24 – confirmată prin rezultatele oficiale Loteria Română și buletinul individual.
- 2026-12-31 suplimentară: 13,43,5,31,23,46 – confirmată prin rezultatele oficiale Loteria Română și buletinul individual.
- Actualizate raportul de reconciliere, README și statisticile pentru toate înregistrările și separat pentru subsetul confirmat oficial.
- Numărul înregistrărilor neconfirmate individual este 396 din 526.

## [0.2.0] – 2026-12-31

### Corectat
- 2025-11-20: 36,47,33,**17**,34,3 (înlocuit 39 cu 17).
- 2025-12-21: 43,5,22,34,**11**,42 (înlocuit 1 cu 11).

### Confirmat / proveniență nouă
- 2022-06-19: 28,26,9,2,48,5 – buletin oficial individual; valorile erau deja corecte.
- 2023-01-12: 6,2,4,7,12,39 – Loto-Prono nr.3/2023; valorile erau deja corecte.
- 2026-04-26: confirmat 3,36,13,5,11,34 pe baza edițiilor oficiale nr.18 și nr.51; nr.52 conține o discrepantă.
- 2026-05-24: 15,17,1,23,21,3 – confirmat în arhiva oficială Loto-Prono nr.49.

### Adăugat
- Raport statistic descriptiv preliminar pentru cele 524 de înregistrări.
- CSV cu frecvența observată a numerelor 1–49.
- Release notes, fișier VERSION și raport de reconciliere actualizat.
- README extins cu diferențele față de versiunea 0.1.

### Limitări cunoscute
- 396 de înregistrări rămân neconfirmate individual la data versiunii.
- Clasificarea P/S pentru o parte din înregistrările istorice este încă dedusă din ordinea din CSV.

## [0.1.0] – 2026-12-31

- Prima consolidare a registrului 2022–2026.
- 524 de înregistrări, cu statut individual al validării și raport de reconciliere inițial.
