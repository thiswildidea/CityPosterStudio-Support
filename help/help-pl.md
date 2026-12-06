# City Poster Studio — plakat z mapą miasta

Ta aplikacja systemu Windows zamienia miasto w plakat uliczny, który można powiesić na ścianie. Rysuje na podstawie prawdziwych danych o drogach, wodzie, parkach i kolei: ulice są zróżnicowane grubością wg klasy, woda i tereny zielone dostają kolory, a na papierze znajdują się nazwa miasta, kraj i współrzędne. Szesnaście starannie skalibrowanych szablonów nadaje tym samym ulicom szesnaście charakterów — od nordyckiego minimalizmu po błękitno-białą porcelanę, od tuszu po neonową noc. Przeglądanie, podgląd i dostosowywanie są bezpłatne; eksport wymaga miesięcznej subskrypcji, którą można anulować w każdej chwili. Plakaty są renderowane na Twoim komputerze.

## Szybki start

1. **Wyszukaj miasto**: wpisz nazwę (np. Shanghai, Paris) i wybierz wynik. Baza nazw offline zawiera około 34 tysięcy miast i akceptuje chińskie nazwy oraz aliasy.
2. **Wybierz styl**: porcelana, vintage, akwarela, sakura, zimowy śnieg, Nowy Rok i inne — wystarczy jedno kliknięcie, a tryb plakatu pokazuje efekt w każdej chwili.
3. **Ustaw kadr**: w trybie mapy przesuwaj i powiększaj, aby objąć kilka wybranych ulic; suwak „Dostosuj zakres" precyzyjnie ustawia rozciągnięcie terenu.
4. **Eksportuj**: PNG / PDF / SVG, wszystkie w jakości drukarskiej. Bez subskrypcji PNG ma znak wodny; po subskrypcji otrzymujesz obrazy w pełnej rozdzielczości i pliki wektorowe bez znaku.

## Tryb mapy i tryb plakatu

Tryb mapy służy do znalezienia miejsca i ustawienia kadru: przesuwaj i powiększaj jak na zwykłej mapie. Tryb plakatu pokazuje gotowy wydruk — proporcje papieru, kolory i tekst aktualizują się na bieżąco. Zmiany w jednym trybie natychmiast pojawiają się na plakacie, a przełączanie zachowuje stan.

Strzałki po lewej stronie paska tytułu działają jak przyciski wstecz/dalej w przeglądarce: **Alt+←** i **Alt+→**, można też użyć bocznych przycisków myszy. Ponownie otwarta strona zachowuje stan, w którym ją opuściłeś.

## Szablony stylów

Szesnaście szablonów, każdy z własną paletą, warstwami i ramką: nordycki minimalizm, noir złoto, błękit północy (bezpłatne); blueprint, vintage, akwarela, pamiątka w różu, tusz, czerwieni noworoczna, porcelana błękitno-biała, noc neonów, Morandi, zimowy śnieg, wiosenna sakura, cynober i złoto, Bauhaus (odblokowane po subskrypcji).

Szablon ustawia grubość i kolory linii, odcienie wody i zieleni oraz ramkę. Indywidualne zmiany kolorów w panelu warstw nadpisują ustawienia szablonu. Zmiana szablonu nie powoduje utraty wybranego miejsca ani zakresu.

## Formaty papieru

| Papier | mm | Papier | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

Można też ustawić własne wymiary od 50 do 2000 mm. Papier określa proporcje plakatu i fizyczny rozmiar PDF; eksporty PNG mają 1500 lub 3000 pikseli szerokości. Mały papier z dużym zakresem daje bardzo gęste linie — przed wyborem sprawdź podgląd plakatu.

## Skala i rozciągnięcie terenu

Skala = szerokość papieru ÷ szerokość terenu. A2 obejmujący 21 km drukuje się w skali około 1:50 000; przy 1:500 ten sam A2 pokrywa tylko 210 m, a ulice wyglądają znacznie grubiej. Najmniejszy zakres w aplikacji to 1 km.

Skala nie jest więc liczbą wpisywaną ręcznie — wynika z ustawionego kadru i wybranego papieru. Powiększ zakres dla całego miasta, zmniejsz dla faktury kilku ulic. Kafelki pochodzą z danych z12–z14; większe powiększenie nie doda szczegółów, których mapa nie zawiera.

## Warstwy i kolory

Tło, woda, tereny zielone, budynki, kolej i każda klasa dróg mogą być niezależnie przebarwione oraz pokazywane lub ukrywane; skalowanie grubości linii dostosowuje wszystkie drogi naraz. Częste wybory: ukryj budynki dla czystszej kartki, zostaw tylko główne drogi dla wyraźniejszego rytmu lub odróżnij kolor wody od odcienia papieru.

## Tytuł i tekst

Tytuł, podtytuł, współrzędne i data są edytowalne. Nazwa miasta i kraju pochodzą domyślnie z wyniku wyszukiwania, współrzędne z centrum ustawionego obszaru. Własny tekst zmienia tylko typografię, nigdy samą mapę.

## Subskrypcja i znak wodny

Do czasu wykupienia subskrypcji podgląd plakatu ma kaflowy znak wodny, a eksport plików (PNG 1500/3000 px i wektorowy PDF) jest zablokowany; subskrypcja usuwa znak wodny i odblokowuje eksport. Wyszukiwanie miast, podgląd mapy, kadrowanie, zmiana szablonów i dostosowywanie warstw pozostają bezpłatne — subskrypcja dotyczy tylko znaku wodnego podglądu i eksportu. Zarządza się nią przez Microsoft Store; aplikacja nie przechowuje własnych kont ani haseł.

## Często zadawane pytania

**Nie mogę znaleźć miasta?** Baza nazw pochodzi z GeoNames — spróbuj angielskiej lub romanizowanej nazwy. Bardzo małe miejscowości mogą nie być wśród około 34 tysięcy wpisów.

**PDF nie pasuje do papieru?** PDF jest generowany w fizycznym rozmiarze wybranego papieru. Drukuj w „Rozmiar rzeczywisty / 100%", a nie „Dopasuj do strony".

**Zmiana koloru się nie pojawiła?** Raz przełącz styl, aby zsynchronizować widok — zmiana szablonu przerysowuje cały plakat z bieżącymi ustawieniami warstw.

## Źródła danych i podziękowania

Drogi, woda i tereny zielone pochodzą od twórców **OpenStreetMap**, udostępnianych przez usługę kafelków **OpenFreeMap**; nazwy miast i współrzędne z offlineowej bazy **GeoNames** (CC BY 4.0). Podczas korzystania z aplikacji pobierane jest na żądanie kilka publicznych kafelków i zapisywanych w lokalnej pamięci podręcznej z limitem rozmiaru; nic nie jest wysyłane na serwer. Sama aplikacja nie zbiera danych, nie ma kont ani telemetrii.

Potrzebujesz pomocy? Napisz na **gaqo@outlook.com**.
