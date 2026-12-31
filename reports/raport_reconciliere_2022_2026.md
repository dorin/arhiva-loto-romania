# Raport de consolidare și reconciliere – Loto 6/49 (2022–2026)

**Versiune:** 0.1 – consolidare inițială, cu statut de verificare la nivel de rând  
**Data realizării:** 31.12.2026  
**Arhivă istorică inițială:** [LotoRO-AI/loto-ro-data – Arhiva_Loto_6_din_49.csv](https://github.com/LotoRO-AI/loto-ro-data/blob/main/Arhiva_Loto_6_din_49.csv)  
**Sursa oficială retrospectivă 2025–2026:** [Loto-Prono nr. 52, 29.12.2026](https://www.loto.ro/storage/2026/12/2026_52.pdf)

## Rezumatul registrului publicat

- Total înregistrări: **524**
- Extrageri principale: **504**
- Extrageri suplimentare: **20**
- 2022: 103; 2023: 106; 2024: 106; 2025: 105; 2026: 104.
- Înregistrări care nu trec controalele structurale: **0** (toate au șase valori întregi distincte, fiecare între 1 și 49).
- 2026 acoperă tragerile până la **24.12.2026**; extragerea din 31.12.2026 nu avusese loc la data raportului.

### Statutul verificării numerelor

| Statut | Număr de înregistrări |
|---|---:|
| Confirmat în buletin oficial individual | 8 |
| Confirmat în document oficial al extragerii | 1 |
| Confirmat în arhiva oficială retrospectivă | 116 |
| Confirmat numai prin surse secundare | 1 |
| Neverificat individual în sursa oficială | 398 |

**Important:** fișierul este o arhivă consolidată cu stări explicite de validare, nu o bază integral verificată oficial. Cele 398 de rânduri neverificate individual sunt în principal din 2022–2024 și 01.01–01.11.2025.

## Corecții confirmate prin surse oficiale

1. Au fost adăugate tragerile principale din 14, 18 și 21 decembrie 2025, care lipseau din CSV-ul inițial:
   - 14.12.2025: 41, 23, 12, 48, 32, 43
   - 18.12.2025: 12, 33, 30, 7, 17, 49
   - 21.12.2025: 43, 5, 22, 34, 1, 42
2. Au fost adăugate tragerile din 31 decembrie 2025:
   - Principală: 48, 24, 23, 34, 28, 49.
   - Suplimentară: 24, 23, 28, 45, 49, 7.
3. Pentru 23.11.2025, buletinul oficial individual nr.47 confirmă 12, 20, 11, 17, 26, 39; tabelul retrospectiv din 2026_52 conține o dublare eronată a numărului 39. [Buletin oficial](https://www.loto.ro/storage/2025/11/2025_47.pdf#page=3)
4. Pentru 27.11.2025, buletinul oficial individual nr.48 confirmă 33, 41, 28, 25, 2, 30; tabelul retrospectiv nu afișează al șaselea număr. [Buletin oficial](https://www.loto.ro/storage/2025/12/2025_48.pdf#page=2)
5. Pentru 18.01.2026, buletinul oficial nr.3/20.01.2026 confirmă 26, 2, 32, 23, 28, 11; tabelul retrospectiv 2026_52 tipărește eronat 3 în poziția a doua. [Buletin oficial](https://www.loto.ro/storage/2026/01/2026_03.pdf#page=3)
6. Pentru 26.04.2026, formularul oficial al extragerii confirmă 3, 36, 13, 5, 11, 34; tabelul retrospectiv 2026_52 conține 1 în loc de 11. [Documentul oficial al extragerii](https://www.romaniatv.net/wp-content/uploads/2026/04/Loto-649-1.pdf#page=1)
7. Pentru 24.05.2026, rezultatul 15, 17, 1, 23, 21, 3 este susținut de două arhive secundare. Tabelul retrospectiv oficial conține numai cinci numere și o celulă necompletată. Rândul este marcat **confirmare secundară, buletin individual oficial neidentificat**. [LotoInfo](https://www.lotoinfo.org/loto-6-49/rezultate/24-05-2026/) · [Digi24](https://www.digi24.ro/amphtml/stiri/actualitate/social/rezultate-loto-duminica-24-mai-2026-la-6-49-reportul-trece-de-489-milioane-de-euro-bani-multi-in-joc-si-la-noroc-3783111)

## Limitări și verificări restante

- Datele din 2022–2024 și cele din 01.01–01.11.2025 provin din arhiva CSV inițială. Au trecut controalele structurale, dar **nu au fost încă verificate individual, extragere cu extragere, în publicațiile oficiale loto.ro**.
- Pentru datele cu două extrageri în aceeași zi din segmentul 2022–2025, prima înregistrare a fost etichetată „principală” și a doua „suplimentară” după ordinea din fișierul-sursă. Câmpul `status_tip` indică explicit cazurile în care această clasificare nu a fost verificată individual.
- Pentru 02.11.2025–24.12.2026 s-a utilizat tabelul retrospectiv oficial, cu excepțiile corectate/semnalate mai sus.

## Câmpuri

- `status_numere`: proveniența și nivelul de confirmare a celor șase numere.
- `status_tip`: dacă tipul principală/suplimentară a fost confirmat oficial sau doar dedus din ordinea înregistrărilor.
- `sursa_url`: sursa consultată pentru rând.
- `observatii`: corecții și limitări relevante.

**Regulă pentru analize:** folosește exclusiv rândurile cu statut adecvat scopului analizei. Nu trata frecvențele istorice ca predicții; la o extragere corectă, toate combinațiile au aceeași probabilitate.
