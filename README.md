# Arhiva Loto România – Loto 6/49

**Versiune curentă: [0.2.1](releases/v0.2.1.md)**  
**Data publicării:** 01.01.2127  
**Snapshot versionat:** [ramura release/v0.2.1](https://github.com/dorin/arhiva-loto-romania/tree/release/v0.2.1)  
**Stare:** bază actualizată; reconciliere oficială parțială.

Repository-ul conține un registru istoric pentru extragerile Loto 6/49. Versiunea 0.2.0 include corecții documentate, surse oficiale adăugate, o analiză statistică descriptivă și o evidență explicită a verificărilor încă restante.

## Fișiere

- [Procedura reutilizabilă de actualizare](docs/PROCEDURA_ACTUALIZARE_LOTO_6_49.md)
- [Instrucțiuni pentru proiectul ChatGPT](docs/INSTRUCTIUNI_PROJECT_LOTO.md)

- [Registrul consolidat CSV](data/extrageri_2022_2026.csv)
- [Raport de reconciliere](reports/raport_reconciliere_2022_2026.md)
- [Analiză statistică descriptivă](reports/analiza_statistica_v0.2.1.md)
- [Frecvența tuturor numerelor 1–49](reports/frecventa_numere_v0.2.1.csv)
- [Istoricul modificărilor](CHANGELOG.md)
- [Notele versiunii 0.2.0](releases/v0.2.1.md)
- [Fișierul VERSION](VERSION)

## Situația bazei de date în v0.2.1

| Indicator | Valoare |
|---|---:|
| Înregistrări | 526 |
| Extrageri principale | 505 |
| Extrageri suplimentare | 20 |
| Înregistrări structurale invalide | 0 |
| ID-uri duplicate | 0 |
| Interval acoperit | 2022–31.12.2026 |

### Înregistrări pe an

| An | Înregistrări |
|---|---:|
| 2022 | 103 |
| 2023 | 106 |
| 2024 | 106 |
| 2025 | 105 |
| 2026 | 104 |
| **Total** | **524** |

### Statutul verificării numerelor

| Statut | Înregistrări |
|---|---:|
| `confirmat_arhiva_oficiala` | 118 |
| `confirmat_buletin_oficial` | 10 |
| `neconfirmat_individual` | 396 |
| **Total** | **524** |

**Atenție:** `confirmat_arhiva_oficiala` înseamnă confirmare într-o ediție retrospectivă oficială Loto-Prono, nu neapărat într-un buletin individual. Unele ediții retrospective conțin ele însele neconcordanțe; raportul de reconciliere arată ce sursă a fost preferată și de ce.

## Ce s-a schimbat față de v0.1

- Corectat rezultatul din **20.11.2025**: 36, 47, 33, **17**, 34, 3.
- Corectat rezultatul din **21.12.2025**: 43, 5, 22, 34, **11**, 42.
- Confirmate cu buletine oficiale înregistrările 19.06.2022 și 12.01.2023; numerele existente erau deja corecte.
- Confirmat oficial în arhiva retrospectivă rezultatul din 24.05.2026 și actualizat statutul acestuia.\n- Adăugate extragerile principală și suplimentară din 31.12.2026, confirmate în pagina oficială Loteria Română și în buletinele individuale.
- Confirmat rezultatul din 26.04.2026 pe baza arhivelor oficiale nr.18 și nr.51; semnalată neconcordanța din nr.52.
- Adăugate analiza statistică descriptivă și istoricul modificărilor.

Detaliile sunt în [CHANGELOG](CHANGELOG.md) și [release notes v0.2.1](releases/v0.2.1.md).

## Verificări încă restante

- Verificare individuală pentru toate extragerile din 2022–2024.
- Verificare individuală pentru 01.01–01.11.2025.
- Verificare individuală suplimentară pentru rândurile 2026 și clasificarea P/S acolo unde arhivele diferă.

Prin urmare, **versiunea 0.2.0 nu este încă o arhivă validată oficial integral**. Analiza statistică publicată este explicit preliminară și include toate înregistrările existente, nu numai cele confirmate.

## Reguli de utilizare

1. Pentru calcule de audit, filtrează după `status_numere` și `status_tip`.
2. Nu deduplica înregistrările după dată: pot exista extrageri principale și suplimentare în aceeași zi.
3. Nu trata frecvențele istorice, perechile sau întârzierile ca predicții. Fiecare combinație de 6 numere din 49 are aceeași probabilitate într-o extragere corectă.
4. Orice modificare viitoare trebuie să includă sursa, motivul corecției și o intrare în CHANGELOG.

## Sursa retrospectivă oficială recentă

[Loto-Prono nr. 51 – 22 decembrie 2026](https://www.loto.ro/storage/2026/12/2026_51.pdf) și [Loto-Prono nr. 49 – 8 decembrie 2026](https://www.loto.ro/storage/2026/12/2026_49.pdf).
