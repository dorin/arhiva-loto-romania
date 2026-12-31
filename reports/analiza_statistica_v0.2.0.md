# Analiză statistică descriptivă Loto 6/49 – versiunea 0.2.0

**Data calculului:** 31.12.2026  
**Set analizat:** toate cele 524 înregistrări din `data/extrageri_2022_2026.csv`, inclusiv extragerile suplimentare.

> **Atenție la calitatea datelor:** analiza este descriptivă și preliminară. 128 din 524 înregistrări au un statut de confirmare documentară; 396 nu au fost încă verificate individual în sursa oficială. Statisticile de mai jos descriu setul curent, nu constituie prognoze și nu demonstrează că un număr este mai probabil să apară la următoarea extragere.

## Indicatori generali

| Indicator | Valoare |
|---|---:|
| Extrageri incluse | 524 |
| Numere observate | 3144 |
| Media teoretică a aparițiilor/număr în acest eșantion | 64.16 |
| Media sumei celor 6 numere | 148.38 |
| Mediana sumei | 150.0 |
| Suma minimă observată | 53 |
| Suma maximă observată | 235 |
| Numere impare / pare (total apariții) | 1558 / 1586 |

## Frecvențe observate

### Cele mai frecvente 10 numere

| Număr | Apariții |
| 18 | 81 |
| 6 | 79 |
| 39 | 79 |
| 40 | 77 |
| 10 | 74 |
| 25 | 74 |
| 7 | 72 |
| 16 | 71 |
| 19 | 71 |
| 41 | 71 |

### Cele mai puțin frecvente 10 numere

| Număr | Apariții |
| 11 | 46 |
| 27 | 50 |
| 47 | 52 |
| 1 | 54 |
| 34 | 55 |
| 45 | 55 |
| 48 | 56 |
| 38 | 57 |
| 49 | 58 |
| 13 | 59 |

Frecvența estimată în condiții uniforme ar fi, în medie, 64.16 apariții pentru fiecare număr. Diferențele observate sunt descriptive și pot apărea natural într-un eșantion aleatoriu.

## Distribuția impar/par

| Numere impare într-o extragere | Număr de extrageri |
|---:|---:|
| 0 | 4 |
| 1 | 42 |
| 2 | 138 |
| 3 | 179 |
| 4 | 112 |
| 5 | 39 |
| 6 | 10 |

## Perechi observate cel mai des

| Pereche | Apariții comune |
| 4-7 | 18 |
| 10-18 | 16 |
| 4-39 | 16 |
| 18-31 | 15 |
| 18-40 | 15 |
| 2-6 | 15 |
| 6-16 | 15 |
| 6-39 | 15 |
| 8-19 | 15 |
| 10-21 | 14 |

## Triple observate cel mai des

| Triplă | Apariții comune |
| 12-44-45 | 5 |
| 4-6-7 | 5 |
| 4-7-26 | 5 |
| 8-19-32 | 5 |
| 8-20-32 | 5 |
| 1-12-37 | 4 |
| 10-18-29 | 4 |
| 10-18-31 | 4 |
| 11-16-20 | 4 |
| 11-44-45 | 4 |

## Interpretare și limitări

1. Fiecare extragere este independentă; frecvențele trecute nu cresc și nu reduc probabilitatea viitoare a unui număr.
2. Într-un joc corect, fiecare combinație de 6 numere din 49 are probabilitatea (1/13.983.816).
3. Analiza combină extragerile principale și suplimentare, deoarece clasificarea tipului nu este încă verificată individual pentru toate înregistrările istorice.
4. Pentru o analiză definitivă trebuie încheiată verificarea oficială a celor 396 de rânduri rămase și a clasificării P/S.
5. Nu se utilizează frecvențele pentru a susține afirmații despre numere „calde”, „reci” sau „întârziate” ca predicții.

## Reproductibilitate

Rezultatele sunt calculate direct din fișierul CSV din repository la data versiunii 0.2.0. La fiecare corecție a bazei, acest raport trebuie regenerat.
