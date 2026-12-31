# Raport de reconciliere – Loto 6/49

**Versiune:** 0.2.0  
**Data:** 31.12.2026

## Rezumat

Registrul are 524 rânduri: 504 principale și 20 suplimentare. Nu există rânduri cu format invalid sau ID-uri duplicate. Aceste controale sunt structurale, nu înlocuiesc validarea sursei.

### Statut numere
- `confirmat_arhiva_oficiala`: 118
- `confirmat_buletin_oficial`: 10
- `neconfirmat_individual`: 396

## Corecții aplicate în v0.2.0

1. **20.11.2025**: 36,47,33,17,34,3. Numărul 39 din versiunea anterioară a fost corectat la 17, conform tabelului oficial retrospectiv Loto-Prono nr.51, p.4: https://www.loto.ro/storage/2026/12/2026_51.pdf#page=4
2. **21.12.2025**: 43,5,22,34,11,42. Numărul 1 din versiunea anterioară a fost corectat la 11, conform aceluiași tabel oficial nr.51. Ediția nr.52 are o valoare diferită în acest rând.
3. **24.05.2026**: 15,17,1,23,21,3. Confirmat în tabelul oficial Loto-Prono nr.49: https://www.loto.ro/storage/2026/12/2026_49.pdf#page=4. Statutul a fost ridicat de la sursă secundară la arhivă oficială.
4. **26.04.2026**: 3,36,13,5,11,34. Confirmat în arhivele oficiale nr.18 și nr.51. Nr.52 are o valoare contradictorie la numărul cinci; s-a păstrat 11, concordant între celelalte două ediții: https://www.loto.ro/storage/2026/05/2026_18.pdf#page=4 și https://www.loto.ro/storage/2026/12/2026_51.pdf#page=4.
5. **19.06.2022**: buletinul individual oficial confirmă 28,26,9,2,48,5; rândul CSV era deja corect: https://www.loto.ro/storage/2022/06/Loto_649-1.pdf#page=1.
6. **12.01.2023**: buletinul individual oficial confirmă 6,2,4,7,12,39; rândul CSV era deja corect: https://www.loto.ro/storage/2023/01/2023_03.pdf#page=2.

## Revizuirea afirmațiilor anterioare

În cursul conversației au fost comunicate două presupuse corecții care nu sunt reale:
- 19.06.2022: rezultatul oficial este 28,26,9,2,48,5; CSV-ul inițial avea deja aceste numere.
- 12.01.2023: rezultatul oficial este 6,2,4,7,12,39; CSV-ul inițial avea deja aceste numere.

Acestea au fost verificate și nu s-a modificat setul numeric al acestor rânduri.

## Neconcordanțe între publicații oficiale

Tabelele retrospective pot avea erori de transcriere. Exemple:
- 20.11.2025 și 21.12.2025: valorile din nr.51 au fost preferate versiunii contradictorii din nr.52.
- 26.04.2026: nr.18 și nr.51 indică 11; nr.52 indică 1.
- 24.05.2026: nr.49 conține toate cele șase numere; nr.52 lasă ultima celulă necompletată.
- 23.11.2025 și 27.11.2025: tabelul nr.52 are respectiv o dublare de număr și o celulă lipsă; s-au păstrat valorile stabilite în buletinele/edițiile anterioare.

## Verificări încă restante

- 2022–2024: reconciliere individuală completă, tragere cu tragere.
- 01.01–01.11.2025: reconciliere individuală completă.
- 2026: continuarea comparării între buletinele individuale și edițiile retrospective, pentru fiecare extragere.
- Confirmarea documentară a tipului P/S pentru toate zilele cu înregistrări multiple.

**Concluzie:** v0.2.0 este o actualizare controlată, cu corecții documentate și statut per rând. Nu este declarată arhivă complet validată.
