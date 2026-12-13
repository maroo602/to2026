# Testowanie oprogramowania – pytania na egzamin ustny

## 1. Czym jest testowanie i jakie są jego cele?

**Słowa kluczowe:** ocena jakości, wykrywanie defektów, weryfikacja i walidacja, budowanie zaufania, redukcja ryzyka, informacja dla decydentów.

Testowanie to zestaw czynności, które pozwalają ocenić jakość oprogramowania i zmniejszyć ryzyko jego awarii w działaniu. Celem jest wykrycie defektów, sprawdzenie zgodności z wymaganiami (weryfikacja) i z potrzebami użytkownika (walidacja), a także dostarczenie informacji, na podstawie których podejmuje się decyzję o wydaniu. Testowanie to nie tylko uruchamianie programu, bo obejmuje też przeglądy dokumentacji i kodu (testowanie statyczne).

## 2. Łańcuch: pomyłka – defekt – awaria

**Słowa kluczowe:** błąd człowieka, usterka w kodzie lub dokumentacji, objaw w działaniu, przyczyna źródłowa.

Pomyłka (error) to działanie człowieka, np. źle zrozumiane wymaganie, które prowadzi do wprowadzenia defektu (fault, bug) do kodu lub dokumentu. Uruchomienie kodu z defektem może spowodować awarię (failure), czyli widoczne odstępstwo od oczekiwanego zachowania. Nie każdy defekt daje awarię, bo musi zostać wykonany w odpowiednich warunkach. Przykład z ćwiczeń: warunek `wiek <= 100` zamiast `<= 99` ujawnił się dopiero dla wartości 100.

## 3. Siedem zasad testowania ISTQB

**Słowa kluczowe:** obecność defektów, niemożliwość testowania wyczerpującego, wczesne testowanie, kumulacja defektów, paradoks pestycydów, zależność od kontekstu, złudzenie braku błędów.

1. Testowanie ujawnia obecność defektów, ale nie dowodzi ich braku.
2. Testowanie wyczerpujące jest niemożliwe, więc trzeba priorytetyzować według ryzyka.
3. Wczesne testowanie oszczędza czas i pieniądze (shift-left).
4. Defekty kumulują się w niewielu modułach.
5. Te same testy powtarzane w kółko przestają wykrywać nowe defekty (paradoks pestycydów), więc trzeba je aktualizować.
6. Testowanie zależy od kontekstu, bo inaczej testuje się sklep internetowy, a inaczej system medyczny.
7. Brak defektów nie oznacza sukcesu, jeśli system nie spełnia potrzeb użytkownika.

## 4. Zalety i ograniczenia testowania

**Słowa kluczowe:** wykrywanie defektów, redukcja ryzyka, zaufanie, koszt, czas, nie dowodzi poprawności, wyrocznia testowa.

Testowanie wykrywa defekty przed użytkownikiem, obniża ryzyko i koszt awarii na produkcji oraz dostarcza mierzalnej informacji o jakości. Ograniczenia: nie da się przetestować wszystkiego, testy kosztują czas i pieniądze, a ich jakość zależy od wymagań i wyroczni (skąd wiemy, jaki wynik jest poprawny). Testy pokazują tylko obecność błędów w sprawdzonych przypadkach, nie ich brak.

## 5. Czynniki wpływające na dobór procesu testowego

**Słowa kluczowe:** kontekst, ryzyko, model wytwarzania, dziedzina, regulacje, budżet, terminy, kompetencje zespołu, narzędzia.

Proces testowy dobiera się do kontekstu projektu. Liczą się poziom ryzyka i dziedzina (np. bezpieczeństwo, finanse), model wytwarzania (kaskadowy, zwinny), wymagania prawne i normy, budżet i czas, a także umiejętności zespołu i dostępne narzędzia. Ważne są też architektura systemu oraz to, czy wymagania są stabilne i dobrze opisane.

## 6. Czynności procesu testowego

**Słowa kluczowe:** planowanie, monitorowanie i nadzór, analiza, projektowanie, implementacja, wykonanie, ukończenie.

Według ISTQB proces obejmuje: planowanie (cele, zakres, podejście), monitorowanie i nadzór (porównanie postępu z planem), analizę testów („co testować”, czyli warunki testowe), projektowanie („jak testować”, czyli przypadki i dane), implementację (skrypty, środowisko, dane), wykonanie (uruchomienie i raportowanie defektów) oraz ukończenie (podsumowanie, archiwizacja, wnioski). Czynności mogą się nakładać i powtarzać iteracyjnie.

## 7. Poziomy testów

**Słowa kluczowe:** testy modułowe (jednostkowe), integracyjne, systemowe, akceptacyjne, piramida testów.

Testy modułowe sprawdzają pojedyncze funkcje lub klasy w izolacji (u nas: `grade_from_percent` w ćwiczeniach 2). Testy integracyjne sprawdzają współpracę modułów i interfejsy, np. aplikacji z bazą danych. Testy systemowe sprawdzają cały system względem wymagań (testy przez UI SklepTO), a akceptacyjne potwierdzają, że system spełnia potrzeby klienta i jest gotowy do wdrożenia.

## 8. Rola dokumentacji testowej

**Słowa kluczowe:** plan testów, przypadki testowe, raport defektu, raport z testów, śledzenie wymagań (traceability), powtarzalność, komunikacja.

Dokumentacja pozwala zaplanować testy, powtórzyć je i pokazać, które wymagania zostały pokryte (śledzenie od wymagania do testu i defektu). Jest narzędziem komunikacji między testerami, programistami i kierownictwem oraz dowodem przy audytach. Jej szczegółowość zależy od kontekstu: w projektach zwinnych bywa lżejsza, w regulowanych znacznie bardziej formalna.

## 9. Dobry a zły raport o defekcie

**Słowa kluczowe:** konkretny tytuł, kroki do odtworzenia, dane testowe, wynik oczekiwany i rzeczywisty, środowisko, ważność, załączniki, obiektywność.

Dobry raport ma tytuł mówiący gdzie, co i przy jakich danych („Rejestracja – wiek 100 jest akceptowany”), a nie „nie działa”. Zawiera kroki, które da się powtórzyć od stanu początkowego, dane, wynik oczekiwany z odwołaniem do wymagania, wynik rzeczywisty, środowisko i zrzut ekranu. Zły raport jest ogólnikowy, nie da się go odtworzyć, łączy kilka problemów naraz albo zawiera opinie zamiast faktów.

## 10. Podział technik projektowania testów

**Słowa kluczowe:** czarnoskrzynkowe, białoskrzynkowe, oparte na doświadczeniu.

Techniki czarnoskrzynkowe opierają się na specyfikacji bez znajomości kodu: klasy równoważności, wartości brzegowe, tablice decyzyjne, przejścia między stanami. Techniki białoskrzynkowe opierają się na strukturze kodu, np. pokrycie instrukcji lub gałęzi. Techniki oparte na doświadczeniu wykorzystują wiedzę testera: zgadywanie błędów, testowanie eksploracyjne i listy kontrolne.

## 11. Podział na klasy równoważności (EP)

**Słowa kluczowe:** klasa poprawna i niepoprawna, reprezentant, takie samo przetwarzanie, pokrycie klas.

Dane wejściowe dzieli się na klasy, które system powinien przetwarzać tak samo, i z każdej wybiera się jednego reprezentanta. Wyróżnia się klasy poprawne (np. wiek 18–99) i niepoprawne (poniżej 18, powyżej 99, ułamek, tekst, pole puste). Pokrycie EP to stosunek przetestowanych klas do wszystkich, a technika radykalnie zmniejsza liczbę testów bez utraty sensu.

## 12. Dlaczego tylko jedna klasa niepoprawna w teście?

**Słowa kluczowe:** maskowanie defektów, izolacja przyczyny, jednoznaczny wynik.

Jeśli w jednym teście podamy dwie niepoprawne wartości, system może odrzucić dane z powodu pierwszej i nigdy nie sprawdzić drugiej. Defekt w obsłudze drugiej wartości zostałby zamaskowany. Dlatego pozostałe pola mają wartości poprawne, a test oczekuje dokładnie jednego błędu (tak działało `oczekuj_bledu` w ćwiczeniach 6).

## 13. AWB 2-punktowa a 3-punktowa

**Słowa kluczowe:** granica klasy, wartość brzegowa, najbliższy sąsiad, liczba testów.

W wariancie 2-punktowym dla każdej granicy testuje się wartość brzegową i jej najbliższego sąsiada w klasie obok (dla 18–99: 17, 18, 99, 100). W wariancie 3-punktowym dodaje się sąsiada po drugiej stronie granicy, wewnątrz klasy (19 i 98). Wariant 3p wymaga więcej testów, ale wykrywa też błędy typu `== 18` zamiast `>= 18` albo przesunięcie granicy do wnętrza klasy. Przykład z ćwiczeń 2: defekt `parking_fee(1)` wykryła dopiero wartość 1 z wariantu 3p.

## 14. Kiedy stosować tablice decyzyjne?

**Słowa kluczowe:** kombinacje warunków, reguły biznesowe, logika wieloczynnikowa, akcje.

Tablice decyzyjne opłaca się stosować, gdy wynik zależy od kombinacji kilku warunków, np. rabat zależny od karty klienta, kodu i wartości koszyka. Każda kolumna to reguła: zestaw wartości warunków i wynikające z niego akcje. Technika systematycznie pokazuje wszystkie kombinacje i ujawnia luki lub sprzeczności w wymaganiach.

## 15. Minimalizacja tablicy decyzyjnej i jej ryzyko

**Słowa kluczowe:** scalanie kolumn, warunek nieistotny („–”), mniej testów, utrata kombinacji.

Minimalizacja polega na scalaniu kolumn o identycznych akcjach, różniących się tylko jednym warunkiem, który wtedy oznacza się jako nieistotny („–”). Zmniejsza to liczbę testów, np. z 8 do 6 w kalkulatorze. Ryzyko: zakładamy, że implementacja rzeczywiście ignoruje ten warunek, więc jeśli kod działa inaczej niż specyfikacja, defekt w pominiętej kombinacji może zostać niewykryty.

## 16. Testowanie przejść między stanami

**Słowa kluczowe:** stan, zdarzenie, przejście, akcja, diagram i tablica stanów, przejścia niepoprawne, 0-switch, 1-switch.

System modeluje się jako zbiór stanów i przejść wywoływanych zdarzeniami, np. konto: A0, A1, A2, zablokowane, zalogowany. Kryteria pokrycia to wszystkie stany, wszystkie przejścia poprawne (0-switch), przejścia niepoprawne oraz pary przejść (1-switch). Pary wykrywają defekty ukryte w akcjach przejścia, np. niezerowanie licznika prób w ćwiczeniach 8, którego pojedyncze przejścia nie ujawniły.

## 17. Dlaczego 100% pokrycia kodu nie oznacza braku defektów?

**Słowa kluczowe:** pokrycie instrukcji i gałęzi, brakujący kod, złe asercje, kombinacje danych, wymagania.

Pokrycie mówi tylko, które fragmenty kodu zostały wykonane, a nie czy wynik był sprawdzony poprawnie. Nie wykryje brakującej funkcjonalności (kodu, którego nie ma), błędów w wymaganiach, błędnych asercji ani defektów zależnych od konkretnych wartości lub kombinacji danych. Test może przejść przez każdą linię i nadal niczego nie sprawdzać.

## 18. Techniki oparte na doświadczeniu

**Słowa kluczowe:** zgadywanie błędów, atak usterek, testowanie eksploracyjne, sesje, karta testu, listy kontrolne.

Zgadywanie błędów polega na przewidywaniu typowych pomyłek, np. pustych pól, zera, bardzo długich tekstów czy znaków specjalnych. Testowanie eksploracyjne to równoczesne uczenie się systemu, projektowanie i wykonywanie testów w ograniczonych czasowo sesjach, z kartą testu. Testowanie na podstawie list kontrolnych korzysta z gotowych list warunków do sprawdzenia, np. dostępności czy bezpieczeństwa. Te techniki uzupełniają metody formalne, zwłaszcza gdy specyfikacja jest słaba.

## 19. Scenariusze testowe dla formularza rejestracji

**Słowa kluczowe:** klasy poprawne i niepoprawne pól, wartości brzegowe, unikalność, walidacja klienta i serwera, stan bazy.

Zaczyna się od scenariusza pozytywnego (wszystkie dane poprawne, konto zapisane w bazie), potem po jednej klasie niepoprawnej na test dla każdego pola: login za krótki, z wielkimi literami, zajęty; zły e-mail; wiek poza zakresem; hasło bez cyfry; różne hasła; brak regulaminu. Dochodzą wartości brzegowe długości loginu, hasła i wieku oraz sprawdzenie, że walidacja działa po stronie serwera, a nie tylko przeglądarki. Każdy test powinien zaczynać się od znanego stanu bazy.

## 20. Miejsce automatyzacji w cyklu życia oprogramowania

**Słowa kluczowe:** testy regresji, CI/CD, piramida testów, szybka informacja zwrotna, shift-left.

Automatyzacja jest częścią ciągłej integracji: testy uruchamiają się przy każdej zmianie kodu i szybko informują o regresji. Zgodnie z piramidą testów najwięcej automatyzuje się na poziomie jednostkowym i API, a mniej na poziomie UI, który jest wolniejszy i droższy w utrzymaniu. Automatyzacja nie zastępuje testowania manualnego, tylko przejmuje powtarzalną pracę.

## 21. Testy automatyczne a manualne

**Słowa kluczowe:** powtarzalność, szybkość, koszt początkowy i utrzymania, kreatywność, ocena użyteczności.

Testy automatyczne są szybkie, powtarzalne i tanie przy wielokrotnym uruchamianiu, ale wymagają kosztownego przygotowania i utrzymania przy zmianach aplikacji. Testy manualne są elastyczne, pozwalają ocenić użyteczność, wygląd i nietypowe zachowania, a także prowadzić eksplorację, ale są wolne i podatne na zmęczenie testera. W praktyce oba podejścia się uzupełniają.

## 22. Kiedy automatyzacja się opłaca, a kiedy nie?

**Słowa kluczowe:** zwrot z inwestycji (ROI), częste uruchamianie, stabilne wymagania, regresja, krótki projekt, zmienny interfejs.

Automatyzacja się opłaca, gdy testy są uruchamiane wielokrotnie (regresja, CI), wymagania i interfejs są stabilne, a dane i obliczenia złożone (np. wiele reguł tablicy decyzyjnej). Nie opłaca się w krótkich, jednorazowych projektach, przy często zmieniającym się UI, dla testów wymagających ludzkiej oceny (wygląd, użyteczność) oraz gdy koszt utrzymania skryptów przewyższa zysk.

## 23. Główne problemy automatyzacji testów UI

**Słowa kluczowe:** kruche lokalizatory, synchronizacja, wolne działanie, środowisko, dane testowe, utrzymanie.

Testy UI są wolne, bo uruchamiają przeglądarkę, i kruche, bo zmiana układu strony psuje lokalizatory. Trudna jest synchronizacja z asynchronicznie ładującą się stroną, a także zależność od środowiska, wersji przeglądarki i stanu danych. Dlatego test UI warto ograniczać do kluczowych ścieżek, a logikę sprawdzać niżej, np. przez API lub adres GET (ćwiczenia 7: GET był ok. 8 razy szybszy).

## 24. Testy niestabilne (flaky)

**Słowa kluczowe:** niedeterminizm, raz przechodzi, raz nie, wyścig z czasem, zależność od kolejności, środowisko, utrata zaufania.

Test niestabilny daje różne wyniki dla tego samego kodu. Najczęstsze przyczyny to brak właściwej synchronizacji (`sleep` zamiast jawnego oczekiwania), zależność od kolejności testów lub wspólnego stanu danych, wolna sieć lub serwer oraz animacje. Przykład z ćwiczeń 5: test edytora TinyMCE padał mniej więcej raz na trzy uruchomienia, dopóki nie dodaliśmy czekania na treść. Takie testy podważają zaufanie do całego zestawu, więc trzeba je naprawiać, a nie powtarzać.

## 25. Architektura Selenium WebDriver

**Słowa kluczowe:** skrypt testowy, biblioteka klienta, protokół W3C WebDriver, sterownik (chromedriver), przeglądarka, Selenium Manager, Grid.

Test korzysta z biblioteki klienckiej (np. Python), która wysyła polecenia przez protokół W3C WebDriver (HTTP/JSON) do sterownika konkretnej przeglądarki, np. chromedrivera. Sterownik wykonuje je natywnie w przeglądarce i zwraca wynik. Selenium Manager sam pobiera właściwy sterownik, a Selenium Grid pozwala uruchamiać testy zdalnie i równolegle na wielu maszynach.

## 26. Zasady wyboru lokalizatorów

**Słowa kluczowe:** unikalny, stabilny, krótki, czytelny, id, name, atrybuty testowe, unikanie XPath bezwzględnego.

Lokalizator powinien wskazywać dokładnie jeden element, być odporny na zmiany układu strony i czytelny. Najlepsze są `id`, `name` albo specjalne atrybuty testowe (np. `data-test`), potem krótkie selektory CSS. Należy unikać bezwzględnych ścieżek XPath i zależności od pozycji (`nth-child`), bo psują się przy najmniejszej zmianie HTML.

## 27. Rodzaje interakcji w Selenium

**Słowa kluczowe:** nawigacja, kliknięcie, wpisywanie, Select, okna dialogowe, ramki i okna, ActionChains, JavaScript, zrzuty ekranu.

Test może otwierać adresy i nawigować, klikać, wpisywać i czyścić tekst, wybierać opcje z list (`Select`) oraz zaznaczać pola wyboru. Obsługuje alerty, confirm i prompt, przełącza się między ramkami, oknami i kartami. Przez `ActionChains` wykonuje złożone gesty (najechanie, przeciągnięcie, prawy klik, klawisze), może uruchamiać JavaScript, przewijać stronę, odczytywać atrybuty i właściwości elementów oraz robić zrzuty ekranu.

## 28. Dlaczego synchronizacja jest kluczowa w testach UI?

**Słowa kluczowe:** asynchroniczność, AJAX, sleep (antywzorzec), implicit wait, explicit wait (WebDriverWait), warunki oczekiwania.

Strona ładuje i zmienia się asynchronicznie, więc test działający szybciej niż przeglądarka szuka elementów, których jeszcze nie ma lub które są ukryte. `sleep` czeka zawsze tyle samo, więc spowalnia testy i nadal bywa za krótki. Implicit wait czeka tylko na obecność elementu w DOM, a nie na jego widoczność. Najlepsze jest jawne oczekiwanie (`WebDriverWait`) na konkretny warunek, np. widoczność, klikalność czy pojawienie się tekstu.

## 29. Niezależność testów i zarządzanie danymi testowymi

**Słowa kluczowe:** znany stan początkowy, reset bazy, fixture, unikalne dane, brak zależności od kolejności, sprzątanie.

Każdy test powinien zaczynać od znanego stanu i nie zależeć od innych testów ani od ich kolejności. Osiąga się to przez fixture przygotowujące i sprzątające (np. reset bazy przez `install.php?reset=1`), generowanie unikalnych danych (`unikalny_login()`), czyszczenie ciasteczek i sesji oraz osobną przeglądarkę lub dane dla testu. Sprawdzianem jest dwukrotne uruchomienie zestawu z tym samym wynikiem.

## 30. Ochrona danych osobowych w środowisku testowym

**Słowa kluczowe:** RODO, anonimizacja, pseudonimizacja, maskowanie, dane syntetyczne, minimalizacja, kontrola dostępu.

Prawdziwych danych osobowych z produkcji nie powinno się kopiować do środowisk testowych bez zabezpieczeń, bo RODO obowiązuje także tam. Stosuje się dane syntetyczne (wygenerowane, jak `jan@example.com`), anonimizację lub pseudonimizację i maskowanie wrażliwych pól. Dochodzą minimalizacja zakresu danych, ograniczony dostęp do środowiska oraz usuwanie danych po zakończeniu testów.
