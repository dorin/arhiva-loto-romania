# Arhiva Loto România – Loto 6/49

Arhivă structurată pentru analiza istorică a extragerilor Loto 6/49. Repository: `dorin/arhiva-loto-romania`.

## Fișiere

- `data/extrageri_2022_2026.csv` – registrul consolidat al extragerilor.
- `reports/raport_reconciliere_2022_2026.md` – metodologie, corecții, statutul validării și limitări.

## Atenție la calitatea datelor

Versiunea actuală este **0.1 – consolidare inițială**. Nu toate rândurile pentru 2022–2024 și începutul lui 2025 au fost verificate individual în publicațiile oficiale loto.ro. Pentru fiecare înregistrare există câmpuri de statut care trebuie respectate în calculele statistice. Nu interpreta frecvențele istorice ca predicții.

Pentru detalii și lista corecțiilor vezi [raportul de reconciliere](reports/raport_reconciliere_2022_2026.md).

## Sursa retrospectivă oficială 2025–2026

[Loto-Prono nr. 52, 29 decembrie 2026](https://www.loto.ro/storage/2026/12/2026_52.pdf).

## Schema CSV

`id_extragere,data,tip_extragere,numar_1..numar_6,status_numere,status_tip,sursa_url,observatii`
