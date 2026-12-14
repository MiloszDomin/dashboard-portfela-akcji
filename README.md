# Dashboard portfela akcji

![Zrzut ekranu dashboardu](screenshot.png)

## Co to jest
Strona (jeden plik `index.html`, działa bez instalacji i bez internetu), w której składasz własny portfel ze spółek
S&P 500, ustawiasz wagi i od razu widzisz, jak wypada na tle indeksu: ile zarobił i jakim kosztem (ryzyko, największy spadek).
Cel: pokazać, że inwestycję ocenia się nie tylko przez zysk, ale też przez ryzyko.

## Funkcje
- **Wyszukiwarka spółek** z listą ok. 500 spółek S&P 500 (lista przybliżona): wpisz nazwę lub ticker, wybierz z listy. Maks. 15 spółek.
  Można też dodać własny ticker spoza listy.
- **Własne wagi:** przy każdej spółce wpisujesz udział w % (suma nie musi wynosić 100 – wagi są przeliczane proporcjonalnie);
  przycisk „Ustaw równe wagi” wraca do podziału po równo. Portfel jest co miesiąc wyrównywany do tych wag.
- **Okres:** 1, 3 lub 5 lat.
- **Wykres** wzrostu 100 USD (portfel, S&P 500, spółki) z podpowiedzią po najechaniu myszką.
- **Tabela** z wynikami i ryzykiem, z opisem każdej metryki po polsku.
- **Eksport do Excela (.xlsx) na żywych formułach** (5 arkuszy): Podsumowanie (wagi w żółtych komórkach + metryki),
  Wzrost 100 USD, Zwroty (miesięczne; portfel = suma iloczynów wag i zwrotów / suma wag), Spadki (od szczytu) i Ceny
  (dane wejściowe). Zmiana wag w Excelu przelicza cały model.

  Przykładowy eksport (arkusz Podsumowanie; domyślny portfel Apple, Microsoft i J&J po równo; wagi w żółtych komórkach można zmieniać):

  ![Arkusz Podsumowanie w Excelu](excel-podsumowanie.png)

## Dane
- Źródło: [Alpha Vantage](https://www.alphavantage.co/), funkcja `TIME_SERIES_MONTHLY_ADJUSTED`
  (miesięczne ceny skorygowane o dywidendy i splity).
- Wbudowane: AAPL, MSFT, JNJ i SPY, grudzień 2021 – listopad 2026 (60 punktów miesięcznych, 59 zwrotów).
- Pozostałe spółki strona pobiera sama po wklejeniu darmowego klucza API (limit 25 zapytań dziennie)
  i zapamiętuje w przeglądarce. Klucz nie opuszcza przeglądarki i nie jest zapisany w pliku.

## Metryki
| Metryka | Jak liczona |
|---|---|
| Zwrot całkowity | cena końcowa / początkowa − 1 |
| Zwrot roczny (CAGR) | (1 + zwrot całk.)^(12 / liczba miesięcy) − 1 |
| Zmienność roczna | odchylenie standardowe miesięcznych zwrotów × √12 |
| Maks. spadek | największy spadek od historycznego szczytu |
| Sharpe | średni zwrot roczny / zmienność (stopa wolna od ryzyka = 0) |

## Wnioski (domyślny portfel: Apple, Microsoft, J&J w równych częściach)
| | Zwrot roczny | Zmienność | Maks. spadek | Sharpe |
|---|---|---|---|---|
| Portfel | 14,0% | 15,6% | −18,4% | 0,92 |
| S&P 500 (SPY) | 10,6% | 15,6% | −23,9% | 0,73 |
| Apple | 15,6% | 24,4% | −26,4% | 0,72 |
| Microsoft | 8,7% | 26,7% | −30,5% | 0,44 |
| Johnson & Johnson | 12,9% | 17,3% | −15,7% | 0,79 |

- Portfel zarobił więcej niż indeks (14,0% vs 10,6% rocznie) **przy takiej samej zmienności** (15,6%), a jego największy
  spadek był płytszy (−18,4% vs −23,9%). Stąd wyższy Sharpe (0,92 vs 0,73): więcej zysku na jednostkę ryzyka.
- Zmienność portfela (15,6%) jest niższa niż każdej z trzech spółek osobno (17–27%). To efekt **dywersyfikacji**:
  J&J (ochrona zdrowia) nie porusza się w tym samym rytmie co spółki technologiczne, więc wahania częściowo się znoszą.
- Pojedyncze spółki dawały bardziej skrajne wyniki: Apple najwyższy zwrot, ale z dużym ryzykiem; Microsoft najsłabszy
  zwrot przy najwyższej zmienności.
- Zmiana wag zmienia kompromis między zyskiem a ryzykiem. Przykład: 50% Apple, 30% Microsoft, 20% J&J daje 93,1% zwrotu całkowitego,
  ale też wyższą zmienność (18,0%) i głębszy spadek (−20,5%).

## Ograniczenia
- Krótki okres (5 lat) i trzy spółki wybrane z góry, w dodatku znane, duże i udane (ryzyko „wyboru zwycięzców”).
  Wynik nie dowodzi, że ten portfel będzie lepszy w przyszłości.
- Wyrównywanie co miesiąc zakłada brak kosztów transakcji i podatków.
- Stopa wolna od ryzyka w Sharpe wynosi 0, co zaniża „prawdziwą” miarę przy dodatnich stopach procentowych.
- Lista spółek S&P 500 jest przybliżona i może się różnić od aktualnego składu indeksu.

## Jak uruchomić
Otwórz plik `index.html` w przeglądarce (Chrome, Edge, Firefox). Nic nie trzeba instalować.

## Wykorzystane narzędzia
Czysty HTML, CSS i JavaScript (bez bibliotek). Eksport `.xlsx` budowany w przeglądarce; poprawność formuł zweryfikowano
niezależnym przeliczeniem wszystkich formuł (zgodność z obliczeniami strony). Kod napisany z pomocą Claude Code.

## Zastrzeżenie
Projekt edukacyjny. Nie jest poradą inwestycyjną. Wyniki z przeszłości nie gwarantują przyszłych.
