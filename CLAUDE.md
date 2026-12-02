# ORIENT! – instrukcje dla Claude Code

## Projekt
ORIENT! – „Zamień spacer w przygodę”. Rodzinna aplikacja łącząca orientację sportową z telefonem. W terenie stoją tabliczki z tagiem NFC i kodem QR, które zawierają link `.../orient/?p=KOD`. Po zeskanowaniu aplikacja sprawdza GPS, pokazuje krótką ciekawostkę o miejscu, zagadkę i przyznaje trofeum. Pilotaż: Zalew Czerwona Woda w Zgorzelcu.

## Właścicielka
Julia nie ma dużego doświadczenia w programowaniu. Testuje na iPhonie 16 Pro (Safari), pracuje na Windows.
- Rozmawiaj po polsku. Komentarze w kodzie i nazwy w `dane.js` też po polsku.
- Po każdej zmianie wytłumacz prosto, co się zmieniło i jak to przetestować na telefonie (np. przez `?test=1`).
- Opis pull requesta pisz po polsku, zrozumiale dla osoby nietechnicznej.

## Technologia i struktura
- Statyczna strona na **GitHub Pages** z gałęzi `main`. Bez etapu budowania, bez frameworka, bez npm w produkcji. Czysty HTML/CSS/JS.
- `index.html`: układ i CSS. Wszystkie kolory są w sekcji „KOLORY ORIENT!” w `:root`. Nowe kolory dodawaj tylko tam.
- `app.js`: logika i ekrany (renderowanie przez `app.innerHTML`, funkcje `ekran...()`).
- `dane.js`: CAŁA treść (USTAWIENIA, PUNKTY, TRASY). Julia edytuje go sama, więc:
  - zachowaj czytelny format i komentarze,
  - nie zmieniaj ani nie usuwaj jej treści (ciekawostek, pytań, współrzędnych) bez wyraźnej prośby,
  - nowe pola dodawaj jako opcjonalne, żeby stare wpisy nadal działały.
- `lib/leaflet/`: biblioteka mapy (Leaflet 1.9.4). Nie modyfikuj.
- `README.md`: instrukcje dla Julii. Aktualizuj go, gdy zmienia się sposób użycia.

## Zasady
- Postępy tylko w `localStorage` (klucz `orient_v1`, zawsze w try/catch). Bez kont i bez zbierania danych osobowych (aplikacja dla dzieci, RODO).
- Bez okienek `alert` / `confirm` / `prompt`.
- Tekst z `dane.js` wstawiaj przez funkcję `esc()`.
- Parametry URL: `?p=KOD` (punkt), `?trasa=ID`, `?test=1` (tryb testowy, bez GPS), `?tworca=1` (tryb twórcy: pomiar współrzędnych). Nie zmieniaj formatu `?p=KOD`, bo jest zapisany na fizycznych tagach NFC.
- Kolory marki: fiolet `#5E17EB`, zieleń `#2E6B1F`, granat `#0F1529`, tło `#F7F5FC`.
- Treści dla dzieci: krótko i przyjemnie, tylko prawdziwe fakty. Nie wymyślaj lokalnej historii. Brakującą treść oznacz `[DO SPRAWDZENIA]`.
- Zachowaj zgodność z Safari na iOS (NFC otwiera link w Safari).
- Małe, czytelne zmiany. Jeden pull request = jedna funkcja.
