# GeoFiszki — wersja 78 (wiedza branżowa)

Aplikacja PWA do nauki na egzamin na uprawnienia geologiczne kategorii V i VII.

## Zawartość

- 3381 fiszek, w tym 145 nowych kart branżowych.
- 378 pytań egzaminacyjnych ABC z objaśnieniami i podstawami prawnymi.
- 33 pozycji w indeksie źródeł oraz 4 arkusze egzaminacyjne uwzględniane przez licznik aplikacji.
- Losowa kolejność fiszek domyślnie, także po filtrowaniu; dostępna kolejność zwykła.
- Filtr „Wiedza branżowa – nowe fiszki”, przyciski „Zapytaj ChatGPT”, zapis i eksport postępów.

## Wiedza branżowa

Koncesje, projekty robót geologicznych, mechanika gruntów, parametry efektywne i całkowite, moduły, orientacyjne wartości parametrów, sondowania, klasyfikacja masywu skalnego, stateczność zboczy i hydrogeologia.

## Publikacja na GitHub Pages

1. Rozpakuj ZIP. Wgraj jego zawartość (nie sam ZIP) do katalogu publikowanego przez GitHub Pages, zachowując folder `pdf/`.
2. W Settings → Pages sprawdź istniejącą konfigurację gałęzi i katalogu publikacji. Nie usuwaj repozytorium.
3. Zatwierdź zmiany (Commit changes) i poczekaj na zakończenie wdrożenia w Actions.
4. Otwórz stronę i odśwież Ctrl+F5. Sprawdź liczniki fiszek i pytań oraz filtr branżowy.
5. Przed czyszczeniem danych witryny wyeksportuj postępy. Nie jest to konieczne przy zwykłej aktualizacji plików.

## Ograniczenia

Materiały służą do nauki, nie zastępują aktualnych aktów prawnych ani badań projektowych. Pytania niepewne i historyczne wymagają uwzględnienia objaśnień. Typowe parametry gruntów mają charakter orientacyjny. Biblioteka obejmuje również starsze akty. Nie przeprowadzono ponownego pełnego audytu prawnego ani testu przeglądarkowego w ramach tej aktualizacji README.

W wersji 78 losowanie dotyczy wyłącznie fiszek. Testy ABC zachowują kolejność numerów, również po filtrowaniu. Dane pozostają bez zmian.

Wersja v79: widoczny numer wersji, wymuszenie kolejności ABC i aktualizacja cache.
