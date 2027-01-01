# Analiză statistică descriptivă Loto 6/49 – versiunea 0.2.1

**Data calculului:** 01.01.2027  
**Sursă:** `data/extrageri_2022_arhiva.csv` din ramura `main`.

> Analiza este descriptivă, nu predictivă. Fiecare combinație de șase numere din 49 are aceeași probabilitate într-o extragere corectă. Setul complet include înregistrări neverificate individual; interpretarea subsetului confirmat este separată.

## Calitatea și acoperirea datelor

| Indicator | Toate înregistrările | Numere confirmate oficial |
|---|---:|---:|
| Înregistrări | 526 | 130 |
| Numere analizate | 3156 | 780 |
| Înregistrări neconfirmate individual | 396 | 0 |
| Media teoretică a aparițiilor/număr | 64.41 | 15.92 |

**Statut:** 396 din 526 înregistrări rămân neconfirmate individual. Confirmarea numerelor nu implică automat că arhiva istorică este integral validată pentru tipul P/S.

## Indicatori descriptivi

| Indicator | Toate | Confirmate |
|---|---:|---:|
| Media sumei celor 6 numere | 148.44 | 146.32 |
| Mediana sumei | 150 | 147.5 |
| Suma minimă | 53 | 53 |
| Suma maximă | 235 | 227 |
| Numere impare / pare | 1565 / 1591 | 393 / 387 |

### Distribuția impar/par

| Numere impare într-o extragere | Toate | Confirmate |
|---:|---:|---:|
| 0 | 4 | 0 |
| 1 | 42 | 11 |
| 2 | 139 | 35 |
| 3 | 179 | 43 |
| 4 | 112 | 27 |
| 5 | 40 | 9 |
| 6 | 10 | 5 |

## Cele mai frecvente numere

### Toate înregistrările

| Număr | Apariții |
|---:|---:|
| 18 | 81 |
| 39 | 80 |
| 6 | 79 |
| 40 | 77 |
| 25 | 75 |
| 10 | 74 |
| 7 | 72 |
| 16 | 71 |
| 19 | 71 |
| 41 | 71 |

### Numai extragerile cu numere confirmate oficial

| Număr | Apariții |
|---:|---:|
| 3 | 23 |
| 7 | 23 |
| 12 | 22 |
| 19 | 21 |
| 5 | 20 |
| 22 | 20 |
| 39 | 20 |
| 2 | 19 |
| 23 | 19 |
| 32 | 19 |

## Cele mai puțin frecvente numere

### Toate înregistrările

| Număr | Apariții |
|---:|---:|
| 11 | 46 |
| 27 | 50 |
| 47 | 52 |
| 1 | 54 |
| 34 | 55 |
| 45 | 55 |
| 48 | 56 |
| 38 | 57 |
| 49 | 58 |
| 28 | 59 |

### Numai extragerile confirmate oficial

| Număr | Apariții |
|---:|---:|
| 47 | 7 |
| 1 | 9 |
| 27 | 10 |
| 24 | 11 |
| 35 | 11 |
| 8 | 12 |
| 29 | 12 |
| 31 | 12 |
| 38 | 12 |
| 45 | 12 |

## Perechi observate cel mai des

### Toate înregistrările

| Pereche | Apariții comune |
|---|---:|
| 4-7 | 18 |
| 4-39 | 16 |
| 10-18 | 16 |
| 2-6 | 15 |
| 6-16 | 15 |
| 6-39 | 15 |
| 8-19 | 15 |
| 18-31 | 15 |
| 18-40 | 15 |
| 4-26 | 14 |

### Numai extragerile confirmate oficial

| Pereche | Apariții comune |
|---|---:|
| 12-17 | 8 |
| 2-28 | 6 |
| 4-7 | 6 |
| 17-30 | 6 |
| 22-46 | 6 |
| 48-49 | 6 |
| 2-16 | 5 |
| 2-22 | 5 |
| 3-5 | 5 |
| 3-7 | 5 |

## Triple observate cel mai des

### Toate înregistrările

| Triplă | Apariții comune |
|---|---:|
| 4-6-7 | 5 |
| 4-7-26 | 5 |
| 8-19-32 | 5 |
| 8-20-32 | 5 |
| 12-44-45 | 5 |
| 1-12-37 | 4 |
| 2-6-24 | 4 |
| 2-6-39 | 4 |
| 2-8-19 | 4 |
| 2-9-25 | 4 |

### Numai extragerile confirmate oficial

| Triplă | Apariții comune |
|---|---:|
| 12-41-43 | 4 |
| 3-5-10 | 3 |
| 3-5-25 | 3 |
| 3-10-25 | 3 |
| 3-34-36 | 3 |
| 5-10-25 | 3 |
| 7-14-49 | 3 |
| 12-16-17 | 3 |
| 12-18-19 | 3 |
| 13-48-49 | 3 |

## Limitări și interpretare

1. Frecvențele, perechile, triplele și întârzierile sunt descriptive, nu predictive.
2. Extragerile principale și suplimentare sunt păstrate distincte în registru, inclusiv când au aceeași dată.
3. Setul confirmat include numai rândurile cu `status_numere` egal cu `confirmat_arhiva_oficiala`, `confirmat_buletin_oficial` sau `confirmat_document_oficial`.
4. Clasificarea P/S trebuie verificată documentar pentru fiecare înregistrare; nu se declară arhiva integral validată până la încheierea verificărilor.
5. Fișierul `reports/frecventa_numere_v0.2.1.csv` conține frecvențele pentru setul complet și subsetul confirmat.

