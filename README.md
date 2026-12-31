# Arhiva Loto România – Loto 6/49

Arhivă structurată pentru analiza istorică a extragerilor Loto 6/49. Repository: [dorin/arhiva-loto-romania](https://github.com/dorin/arhiva-loto-romania).

> **Stare curentă: versiunea 0.1 – bază consolidată, reconciliere oficială parțială.** Fișierul este publicat și verificat structural, dar nu trebuie descris sau utilizat ca arhivă validată oficial integral.

## Conținutul repository-ului

- [`data/extrageri_2022_2026.csv`](data/extrageri_2022_2026.csv) – registrul consolidat al extragerilor.
- [`reports/raport_reconciliere_2022_2026.md`](reports/raport_reconciliere_2022_2026.md) – metodologia, corecțiile, proveniența și detaliile verificărilor.

## Situația bazei de date

Ultimul control structural al fișierului CSV a confirmat:

- **524** înregistrări în total.
- **504** extrageri principale și **20** extrageri suplimentare.
- Fiecare înregistrare conține șase numere întregi distincte, fiecare între 1 și 49.
- Nu au fost identificate ID-uri duplicate sau înregistrări invalide structural.
- Ultima extragere inclusă este cea din **24.12.2026**.

### Număr de înregistrări pe an

| An | Înregistrări |
|---|---:|
| 2022 | 103 |
| 2023 | 106 |
| 2024 | 106 |
| 2025 | 105 |
| 2026 | 104 |
| **Total** | **524** |

### Statutul verificării numerelor

| Statut în câmpul `status_numere` | Înregistrări |
|---|---:|
| `confirmat_buletin_oficial` | 8 |
| `confirmat_arhiva_oficiala` | 116 |
| `confirmat_document_oficial` | 1 |
| `confirmare_secundara_neoficiala` | 1 |
| `neconfirmat_individual` | 398 |
| **Total** | **524** |

**Interpretarea statutelor:**

- `confirmat_buletin_oficial`: verificat prin publicația oficială individuală a extragerii.
- `confirmat_arhiva_oficiala`: confirmat în arhiva retrospectivă oficială Loteria Română; nu implică o confruntare separată cu buletinul individual pentru fiecare rând.
- `confirmat_document_oficial`: confirmat într-un document oficial al extragerii, dar nu printr-o copie găzduită direct pe domeniul loto.ro.
- `confirmare_secundara_neoficiala`: susținut de surse secundare; buletinul individual oficial nu a fost identificat.
- `neconfirmat_individual`: importat din arhiva CSV inițială și verificat structural, dar încă neconfruntat individual cu o publicație oficială.

## Corecții și neconcordanțe identificate

Au fost completate extragerile principale lipsă din decembrie 2025:

- 14.12.2025: **41, 23, 12, 48, 32, 43**
- 18.12.2025: **12, 33, 30, 7, 17, 49**
- 21.12.2025: **43, 5, 22, 34, 1, 42**

Pentru 31.12.2025, cele două extrageri au fost înlocuite cu:

- Principală: **48, 24, 23, 34, 28, 49**
- Suplimentară: **24, 23, 28, 45, 49, 7**

Au fost corectate și următoarele înregistrări:

- 23.11.2025: **12, 20, 11, 17, 26, 39** – conform buletinului individual.
- 27.11.2025: **33, 41, 28, 25, 2, 30** – conform buletinului individual.
- 18.01.2026: **26, 2, 32, 23, 28, 11** – buletinul individual indică 2, nu 3, cum apărea în tabelul retrospectiv.
- 26.04.2026: **3, 36, 13, 5, 11, 34** – documentul oficial al extragerii indică 11, nu 1.
- 24.05.2026: **15, 17, 1, 23, 21, 3** – confirmare secundară; necesită încă identificarea buletinului individual oficial.

## Verificări restante

1. Verificarea individuală, extragere cu extragere, a înregistrărilor din 2022–2024.
2. Verificarea individuală a perioadei 01.01–01.11.2025.
3. Identificarea buletinului oficial individual pentru 24.05.2026.
4. Confirmarea explicită a tipului principală/suplimentară pentru înregistrările istorice cu două extrageri în aceeași zi. În cazurile neconfirmate, câmpul `status_tip` arată că tipul a fost dedus din ordinea din fișierul-sursă.

Nu se vor elimina înregistrările cu aceeași dată: pot exista extrageri principale și suplimentare în aceeași zi. Tipul și numerele trebuie validate separat.

## Reguli de utilizare pentru analize

- Pentru calcule strict oficiale, filtrează în primul rând după `status_numere` și `status_tip`; nu include automat înregistrările neverificate.
- Păstrează distincte extragerile principale și suplimentare.
- Nu interpreta frecvențele, perechile, triplele sau întârzierile istorice ca predicții. Într-o extragere corectă, toate combinațiile de șase numere au aceeași probabilitate.
- Orice corecție ulterioară trebuie să păstreze sursa, data verificării și explicația modificării în raport.

## Sursa retrospectivă oficială 2025–2026

[Loto-Prono nr. 52, 29 decembrie 2026 – Loteria Română](https://www.loto.ro/storage/2026/12/2026_52.pdf).

## Schema CSV

`id_extragere,data,tip_extragere,numar_1,numar_2,numar_3,numar_4,numar_5,numar_6,status_numere,status_tip,sursa_url,observatii`

Pentru explicațiile detaliate privind reconcilierea și limitările, consultă [raportul de reconciliere](reports/raport_reconciliere_2022_2026.md).
