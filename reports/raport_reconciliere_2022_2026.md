# Raport de reconciliere – Loto 6/49

**Versiune:** 0.2.1  
**Data:** 01.01.2027  
**Ramură:** `main`

## Rezumatul actualizării

Au fost adăugate două înregistrări pentru tragerile speciale din 31.12.2026, după verificarea rezultatelor publicate de Loteria Română și confruntarea cu buletinele individuale:
- **Tragerea principală (P):** 32, 39, 22, 25, 26, 24.
- **Tragerea suplimentară (S):** 13, 43, 5, 31, 23, 46.

Pagina oficială de rezultate: https://www.loto.ro/loto-new/newLotoSiteNexioFinalVersion/web/app2.php/jocuri/649_si_noroc/rezultate_extragere.html  
Buletin individual – principală: https://www.romaniatv.net/wp-content/uploads/2026/12/Loto-649-Tr-Principala.pdf#page=1  
Buletin individual – suplimentară: https://www.romaniatv.net/wp-content/uploads/2026/12/Loto-649-Tr-Suplimentara.pdf#page=1

Documentele individuale poartă antetul Loteriei Române; pagina oficială loto.ro afișează rezultatele grafice și situațiile câștigurilor corespunzătoare. Înregistrările sunt separate prin ID: `649-20261231-P` și `649-20261231-S`.

## Situația registrului după actualizare

| Indicator | Valoare |
|---|---:|
| Înregistrări totale | 526 |
| Extrageri principale | 505 |
| Extrageri suplimentare | 21 |
| Confirmate prin arhivă oficială | 118 |
| Confirmate prin buletin oficial | 10 |
| Confirmate prin document oficial | 2 |
| Neconfirmate individual | 396 |
| ID-uri duplicate | 0 (validat) |
| Înregistrări cu structură numerică invalidă | 0 (validat) |

## Istoricul modificărilor în 0.2.1

- Adăugat `649-20261231-P`: 32,39,22,25,26,24.
- Adăugat `649-20261231-S`: 13,43,5,31,23,46.
- Ambele înregistrări au statutul `confirmat_document_oficial` și tipul `confirmat_oficial`.
- Actualizate statisticile pentru întregul registru și separat pentru subsetul cu numere confirmate oficial.
- Actualizate README, CHANGELOG, VERSION și notele versiunii.

## Verificări încă restante

- Reconciliere individuală completă pentru extragerile istorice 2022–2024.
- Reconciliere individuală pentru 01.01–01.11.2025.
- Continuarea verificării individuale pentru toate extragerile din 2026 și confirmarea tipului P/S acolo unde documentele istorice nu sunt explicite.

**Concluzie:** versiunea 0.2.1 include cele două trageri oficiale din 31.12.2026. Arhiva nu este declarată integral validată: 396 înregistrări rămân neconfirmate individual.
