# Ocena z punktów

Prosta aplikacja (PWA) dla nauczyciela: wpisujesz punkty i od razu widzisz ocenę.
Działa offline, na iPhonie i Macu („Do ekranu początkowego” / „Dodaj do Docka”).

**Adres:** https://97f7kngnbd-hash.github.io/ocena/

## Zasady oceniania (z arkusza „Jaka ocena za ile punktów”)

Próg = max punktów × procent, próg wliczony do wyższej oceny. Bez plusów i minusów.

| Ocena | od % max |
|---|---|
| 6 | 98% |
| 5 | 90% |
| 4 | 70% |
| 3 | 50% |
| 2 | 30% |
| 1 | poniżej 30% |

Max punktów domyślnie 35, można zmienić (zapamiętuje się).

## Funkcje

- Duża ocena + procent z maksimum; nad oceną: punkty i ile brakuje do wyższej.
- Lista wyników wg **numeru z dziennika**, sortowana rosnąco (do przepisania do Vulcana).
  Powtórzony numer = pytanie o zastąpienie. Zapis tylko w urządzeniu (`localStorage`, klucz `ocena.list`).
- Podsumowanie: liczba prac, średnia ocen, średni wynik, rozkład ocen.
- Kopiuj tabelę / Kopiuj oceny / Zapisz plik (CSV ze średnikami, otwiera się w Excelu).
- Podpowiedź instalacji na iPhonie, instrukcja „Jak używać” w aplikacji.

## Decyzje

- **Dyktowanie** – zrobione, ale wyłączone (na iPhonie 12 działało wolno).
  Przywrócenie: `DICTATION_ENABLED = true` w `index.html`.
- **Wiersze „nie pisał”** – usunięte, bo grupy chłopców i dziewczynek są osobno (byłoby dużo dziur).
- **Eksport do Vulcana** – na razie ręcznie z posortowanej listy. Rozważane na przyszłość:
  test wklejania kolumny ocen do Vulcana (wtedy tryb grup), ewentualnie bookmarklet.

## Pliki

- `index.html` – cała aplikacja (HTML, CSS, JS w jednym pliku)
- `sw.js` – tryb offline; **po każdej zmianie podbij `CACHE`** (np. `ocena-v10` → `ocena-v11`)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` – instalacja jako aplikacja

## Aktualizacja

Zmiana plików → podbić `CACHE` w `sw.js` → `git commit` → `git push`.
GitHub Pages publikuje sam w ok. minutę; telefony pobiorą nową wersję przy następnym otwarciu z internetem.
