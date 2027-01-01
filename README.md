# Arhiva Loto România – Loto 6/49

**Versiune curentă: [0.4.0](releases/v0.4.0.md)**  
**Data publicării:** 01.01.2027  
**Snapshot versionat:** [ramura release/v0.4.0](https://github.com/dorin/arhiva-loto-romania/tree/release/v0.4.0)  
**Stare:** bază actualizată; reconciliere oficială parțială.

Repository-ul conține un registru istoric pentru extragerile Loto 6/49. Versiunea 0.4.0 stabilește un singur registru cumulativ: `data/extrageri_2022_arhiva.csv`. Acesta începe cu extragerile din 2022 și va include, în ordine cronologică, toate extragerile ulterioare, inclusiv cele din 2027 și anii următori. Nu se creează fișiere CSV anuale separate.

## Fișiere

- [Procedura reutilizabilă de actualizare](docs/PROCEDURA_ACTUALIZARE_LOTO_6_49.md)
- [Instrucțiuni pentru proiectul ChatGPT](docs/INSTRUCTIUNI_PROJECT_LOTO.md)
- [Arhiva cumulativă 2022–prezent](data/extrageri_2022_arhiva.csv)
- [Raport de reconciliere 2022–2026](reports/raport_reconciliere_2022_2026.md)
- [Analiză statistică descriptivă 2022–2026 – raportul istoric disponibil](reports/analiza_statistica_v0.2.1.md)
- [Frecvențe numerice 2022–2026 – setul istoric disponibil](reports/frecventa_numere_v0.2.1.csv)
- [Istoricul modificărilor](CHANGELOG.md)
- [Notele versiunii curente 0.4.0](releases/v0.4.0.md)
- [Fișierul VERSION](VERSION)

**Notă privind rapoartele statistice:** fișierele de analiză și frecvențe enumerate mai sus sunt cele mai recente rapoarte statistice identificate în repository la 01.01.2027, dar acoperă perioada istorică 2022–2026 și poartă versiunea lor proprie de raport. Ele nu trebuie confundate cu versiunea curentă a arhivei (0.4.0) și nu includ automat actualizări ulterioare ale registrului. La fiecare actualizare, verifică din nou directorul `reports/` și actualizează această secțiune dacă apar rapoarte mai noi.

## Situația registrului cumulativ la 01.01.2027 (date până la 31.12.2026)

| Indicator | Valoare |
|---|---:|
| Înregistrări | 526 |
| Extrageri principale | 505 |
| Extrageri suplimentare | 21 |
| Înregistrări structural invalide | 0 |
| ID-uri duplicate | 0 |
| Interval acoperit | 2022–31.12.2026 |

### Înregistrări pe an

| An | Înregistrări |
|---|---:|
| 2022 | 103 |
| 2023 | 106 |
| 2024 | 106 |
| 2025 | 105 |
| 2026 | 106 |
| **Total** | **526** |

### Statutul verificării numerelor (`status_numere`)

| Statut | Înregistrări |
|---|---:|
| `confirmat_arhiva_oficiala` | 118 |
| `confirmat_buletin_oficial` | 10 |
| `confirmat_document_oficial` | 2 |
| `neconfirmat_individual` | 396 |
| **Total** | **526** |

**Atenție:** tabelul de mai sus descrie numai `status_numere`. `confirmat_arhiva_oficiala` înseamnă confirmare într-o ediție retrospectivă oficială Loto-Prono, nu neapărat într-un buletin individual. Unele ediții retrospective conțin ele însele neconcordanțe; raportul de reconciliere arată ce sursă a fost preferată și de ce. Statutul tipului P/S (`status_tip`) se evaluează separat. Prin urmare, cele 130 de înregistrări cu numere confirmate nu trebuie considerate automat integral verificate.

## Modificări de date și reconciliere incluse în istoricul arhivei

- Corectat rezultatul din **20.11.2025**: 36, 47, 33, **17**, 34, 3.
- Corectat rezultatul din **21.12.2025**: 43, 5, 22, 34, **11**, 42.
- Confirmate cu buletine oficiale înregistrările 19.06.2022 și 12.01.2023; numerele existente erau deja corecte.
- Confirmat oficial în arhiva retrospectivă rezultatul din 24.05.2026 și actualizat statutul acestuia.
- Adăugate extragerile principală și suplimentară din 31.12.2026:
  - Principală: 32, 39, 22, 25, 26, 24.
  - Suplimentară: 13, 43, 5, 31, 23, 46.
- Confirmat rezultatul din 26.04.2026 pe baza arhivelor oficiale nr.18 și nr.51; semnalată neconcordanța din nr.52.
- Actualizate analiza statistică și frecvențele separat pentru toate înregistrările și subsetul confirmat oficial.

Detaliile sunt în [CHANGELOG](CHANGELOG.md), [raportul de reconciliere](reports/raport_reconciliere_2022_2026.md) și [notele versiunii curente 0.4.0](releases/v0.4.0.md).

## Verificări încă restante

- Verificare individuală pentru toate extragerile din 2022–2024.
- Verificare individuală pentru 01.01–01.11.2025.
- Verificare individuală suplimentară pentru rândurile 2026 și clasificarea P/S acolo unde arhivele diferă.

**Starea validării registrului curent (v0.4.0):** arhiva nu este validată oficial integral. La data de referință, 396 de înregistrări au statutul `neconfirmat_individual` pentru numere. În plus, confirmarea integrală a fiecărei înregistrări necesită verificarea separată a câmpului `status_tip`.

## Reguli de utilizare

1. Pentru calcule de audit, filtrează separat după `status_numere` și `status_tip`; precizează dacă analiza include numere confirmate sau numai înregistrări integral verificate.
2. Nu deduplica înregistrările după dată: pot exista extrageri principale și suplimentare în aceeași zi.
3. Nu trata frecvențele istorice, perechile sau întârzierile ca predicții. Fiecare combinație de 6 numere din 49 are aceeași probabilitate într-o extragere corectă.
4. Orice modificare viitoare trebuie să includă sursa, motivul corecției și o intrare în CHANGELOG.

## Disclaimer – limitarea responsabilității privind datele

Arhiva este pusă la dispoziție exclusiv în scop informativ, documentar și statistic. Deși se depun eforturi pentru colectarea, verificarea și actualizarea datelor pe baza surselor disponibile, **nu ne asumăm responsabilitatea și nu garantăm corectitudinea, completitudinea, actualitatea sau lipsa erorilor din datele publicate**. Pot exista erori de transcriere, omisiuni, întârzieri de publicare ori neconcordanțe între surse. Utilizatorul trebuie să verifice rezultatele direct la Loteria Română și în documentele oficiale înainte de a se baza pe acestea. Datele și analizele nu constituie recomandări de joc și nu pot prezice rezultatele viitoare.

## Surse oficiale recente

- [Rezultate Loto 6/49 – Loteria Română](https://www.loto.ro/loto-new/newLotoSiteNexioFinalVersion/web/app2.php/jocuri/649_si_noroc/rezultate_extragere.html)
- [Loto-Prono nr. 52 – 29 decembrie 2026](https://www.loto.ro/storage/2026/12/2026_52.pdf)
- [Buletin individual – tragerea principală 31.12.2026](https://www.romaniatv.net/wp-content/uploads/2026/12/Loto-649-Tr-Principala.pdf#page=1)
- [Buletin individual – tragerea suplimentară 31.12.2026](https://www.romaniatv.net/wp-content/uploads/2026/12/Loto-649-Tr-Suplimentara.pdf#page=1)
