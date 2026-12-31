# Raport de consolidare și reconciliere – Loto 6/49 (2022–2026)

**Versiune:** 0.1 – consolidare inițială cu statut de verificare pe fiecare rând  
**Data realizării:** 31.12.2026  
**Sursa istorică inițială:** [LotoRO-AI/loto-ro-data – Arhiva_Loto_6_din_49.csv](https://github.com/LotoRO-AI/loto-ro-data/blob/main/Arhiva_Loto_6_din_49.csv)  
**Sursa oficială retrospectivă 2025–2026:** [Loto-Prono nr. 52, 29.12.2026](https://www.loto.ro/storage/2026/12/2026_52.pdf)

## Rezumat

- Înregistrări consolidate: **524**
- Înregistrări principale: **403**
- Înregistrări suplimentare: **20**
- Invalidări structurale (nu sunt șase numere distincte între 1 și 49): **0**
- Distribuție anuală: 2022: 103; 2023: 106; 2024: 106; 2025: 105; 2026: 104.

## Corecții confirmate

1. Au fost adăugate tragerile principale din 14, 18 și 21 decembrie 2025, care lipseau din CSV-ul inițial.
2. Au fost adăugate și corectate tragerile din 31 decembrie 2025:
   - Principală: 48, 24, 23, 34, 28, 49.
   - Suplimentară: 24, 23, 28, 45, 49, 7.
3. Pentru 23.11.2025, buletinul oficial individual confirmă 12, 20, 11, 17, 26, 39; tabelul retrospectiv din 2026_52 avea o dublare eronată a numărului 39.
4. Pentru 27.11.2025, buletinul oficial individual confirmă 33, 41, 28, 25, 2, 30; tabelul retrospectiv nu afișa al șaselea număr.
5. Pentru 18.01.2026, buletinul oficial nr.3/20.01.2026 confirmă 26, 2, 32, 23, 28, 11; tabelul retrospectiv 2026_52 indică eronat 3 în poziția a doua.
6. Pentru 26.04.2026, formularul oficial al extragerii confirmă 3, 36, 13, 5, 11, 34; tabelul retrospectiv 2026_52 conține 1 în loc de 11.
7. Pentru 24.05.2026, rezultatul 15, 17, 1, 23, 21, 3 este susținut de două surse secundare, dar tabelul retrospectiv oficial are doar cinci numere și o celulă necompletată. Rândul este marcat explicit ca **neconfirmat prin buletin individual oficial**.

## Limitări și verificări restante

- Datele din 2022–2024 și cele din 01.01–01.11.2025 au fost importate din arhiva CSV inițială. Au trecut controalele structurale, dar **nu au fost încă verificate individual, extragere cu extragere, în publicațiile oficiale loto.ro**.
- Pentru datele cu două extrageri în aceeași zi din segmentul 2022–2025, prima înregistrare a fost etichetată „principală” și a doua „suplimentară” după ordinea din fișierul-sursă. Câmpul `status_tip` indică explicit că această clasificare nu a fost verificată individual.
- Pentru 2025-11-02–2025-12-31 și pentru 2026 s-a utilizat tabelul retrospectiv oficial, cu excepțiile corectate/semnalate de mai sus.
- Data finală acoperită este 24.12.2026. Extragerile din 31.12.2026 nu au avut încă loc la data acestui raport.

## Semnificația câmpurilor

- `status_numere`: proveniența și nivelul de confirmare a celor șase numere.
- `status_tip`: dacă tipul principală/suplimentară a fost confirmat oficial sau doar dedus din ordinea înregistrărilor.
- `sursa_url`: sursa consultată pentru rând.
- `observatii`: corecții și limitări relevante.

**Important:** această versiune este o bază consolidată pentru continuarea auditului datelor, nu o arhivă declarată integral verificată oficial. Statisticile și analizele ulterioare trebuie să filtreze după `status_numere` și `status_tip`, sau să folosească numai extrageri confirmate oficial.
