# Testowanie oprogramowania – pytania na egzamin ustny

## 1. Czym jest testowanie oprogramowania i jakie są jego cele?
**Słowa kluczowe:** ocenić jakość oprogramowania, zmniejszyć ryzyko, wykrycie defektów, weryfikacja, walidacja, decyzję o wydaniu, przeglądy dokumentacji i kodu, testowanie statyczne.

Testowanie to zestaw czynności, które pozwalają ocenić jakość oprogramowania i zmniejszyć ryzyko jego awarii w działaniu. Celem jest wykrycie defektów, sprawdzenie zgodności z wymaganiami (weryfikacja) i z potrzebami użytkownika (walidacja), a także dostarczenie informacji, na podstawie których podejmuje się decyzję o wydaniu. Testowanie to nie tylko uruchamianie programu, bo obejmuje też przeglądy dokumentacji i kodu (testowanie statyczne).

## 2. Wyjaśnij łańcuch: pomyłka – defekt – awaria.
**Słowa kluczowe:** Pomyłka (error), działanie człowieka, defektu (fault, bug), awarię (failure), odstępstwo od oczekiwanego zachowania, Nie każdy defekt daje awarię.

Pomyłka (error) to działanie człowieka, np. źle zrozumiane wymaganie, które prowadzi do wprowadzenia defektu (fault, bug) do kodu lub dokumentu. Uruchomienie kodu z defektem może spowodować awarię (failure), czyli widoczne odstępstwo od oczekiwanego zachowania. Nie każdy defekt daje awarię, bo musi zostać wykonany w odpowiednich warunkach. Przykład z ćwiczeń: warunek `wiek <= 100` zamiast `<= 99` ujawnił się dopiero dla wartości 100.

## 3. Omów siedem zasad testowania według ISTQB.
**Słowa kluczowe:** obecność defektów, Testowanie wyczerpujące jest niemożliwe, Wczesne testowanie, shift-left, Defekty kumulują się, paradoks pestycydów, zależy od kontekstu, Brak defektów nie oznacza sukcesu.

1. Testowanie ujawnia obecność defektów, ale nie dowodzi ich braku.
2. Testowanie wyczerpujące jest niemożliwe, więc trzeba priorytetyzować według ryzyka.
3. Wczesne testowanie oszczędza czas i pieniądze (shift-left).
4. Defekty kumulują się w niewielu modułach.
5. Te same testy powtarzane w kółko przestają wykrywać nowe defekty (paradoks pestycydów), więc trzeba je aktualizować.
6. Testowanie zależy od kontekstu, bo inaczej testuje się sklep internetowy, a inaczej system medyczny.
7. Brak defektów nie oznacza sukcesu, jeśli system nie spełnia potrzeb użytkownika.

## 4. Jakie są zalety i ograniczenia testowania?
**Słowa kluczowe:** wykrywa defekty, obniża ryzyko, mierzalnej informacji o jakości, Ograniczenia, nie da się przetestować wszystkiego, kosztują czas i pieniądze, wyroczni, obecność błędów.

Testowanie wykrywa defekty przed użytkownikiem, obniża ryzyko i koszt awarii na produkcji oraz dostarcza mierzalnej informacji o jakości. Ograniczenia: nie da się przetestować wszystkiego, testy kosztują czas i pieniądze, a ich jakość zależy od wymagań i wyroczni (skąd wiemy, jaki wynik jest poprawny). Testy pokazują tylko obecność błędów w sprawdzonych przypadkach, nie ich brak.

## 5. Jakie czynniki wpływają na dobór procesu testowego?
**Słowa kluczowe:** kontekstu projektu, poziom ryzyka, dziedzina, model wytwarzania, wymagania prawne i normy, budżet i czas, umiejętności zespołu, dostępne narzędzia, architektura systemu.

Proces testowy dobiera się do kontekstu projektu. Liczą się poziom ryzyka i dziedzina (np. bezpieczeństwo, finanse), model wytwarzania (kaskadowy, zwinny), wymagania prawne i normy, budżet i czas, a także umiejętności zespołu i dostępne narzędzia. Ważne są też architektura systemu oraz to, czy wymagania są stabilne i dobrze opisane.

## 6. Omów czynności procesu testowego.
**Słowa kluczowe:** planowanie, monitorowanie i nadzór, analizę testów, warunki testowe, projektowanie, implementację, wykonanie, ukończenie, iteracyjnie.

Według ISTQB proces obejmuje: planowanie (cele, zakres, podejście), monitorowanie i nadzór (porównanie postępu z planem), analizę testów („co testować”, czyli warunki testowe), projektowanie („jak testować”, czyli przypadki i dane), implementację (skrypty, środowisko, dane), wykonanie (uruchomienie i raportowanie defektów) oraz ukończenie (podsumowanie, archiwizacja, wnioski). Czynności mogą się nakładać i powtarzać iteracyjnie.

## 7. Omów poziomy testów.
**Słowa kluczowe:** Testy modułowe, w izolacji, Testy integracyjne, współpracę modułów i interfejsy, Testy systemowe, cały system względem wymagań, akceptacyjne, potrzeby klienta.

Testy modułowe sprawdzają pojedyncze funkcje lub klasy w izolacji (u nas: `grade_from_percent` w ćwiczeniach 2). Testy integracyjne sprawdzają współpracę modułów i interfejsy, np. aplikacji z bazą danych. Testy systemowe sprawdzają cały system względem wymagań (testy przez UI SklepTO), a akceptacyjne potwierdzają, że system spełnia potrzeby klienta i jest gotowy do wdrożenia.

## 8. Jaką rolę pełni dokumentacja testowa w projekcie?
**Słowa kluczowe:** zaplanować testy, powtórzyć, wymagania zostały pokryte, śledzenie od wymagania do testu i defektu, narzędziem komunikacji, dowodem przy audytach, szczegółowość zależy od kontekstu.

Dokumentacja pozwala zaplanować testy, powtórzyć je i pokazać, które wymagania zostały pokryte (śledzenie od wymagania do testu i defektu). Jest narzędziem komunikacji między testerami, programistami i kierownictwem oraz dowodem przy audytach. Jej szczegółowość zależy od kontekstu: w projektach zwinnych bywa lżejsza, w regulowanych znacznie bardziej formalna.

## 9. Co odróżnia dobry raport o defekcie od złego?
**Słowa kluczowe:** tytuł mówiący gdzie, co i przy jakich danych, kroki, wynik oczekiwany, wynik rzeczywisty, środowisko, zrzut ekranu, ogólnikowy, nie da się go odtworzyć, opinie zamiast faktów.

Dobry raport ma tytuł mówiący gdzie, co i przy jakich danych („Rejestracja – wiek 100 jest akceptowany”), a nie „nie działa”. Zawiera kroki, które da się powtórzyć od stanu początkowego, dane, wynik oczekiwany z odwołaniem do wymagania, wynik rzeczywisty, środowisko i zrzut ekranu. Zły raport jest ogólnikowy, nie da się go odtworzyć, łączy kilka problemów naraz albo zawiera opinie zamiast faktów.

## 10. Jak dzielimy techniki projektowania testów?
**Słowa kluczowe:** Techniki czarnoskrzynkowe, specyfikacji, Techniki białoskrzynkowe, strukturze kodu, Techniki oparte na doświadczeniu, wiedzę testera.

Techniki czarnoskrzynkowe opierają się na specyfikacji bez znajomości kodu: klasy równoważności, wartości brzegowe, tablice decyzyjne, przejścia między stanami. Techniki białoskrzynkowe opierają się na strukturze kodu, np. pokrycie instrukcji lub gałęzi. Techniki oparte na doświadczeniu wykorzystują wiedzę testera: zgadywanie błędów, testowanie eksploracyjne i listy kontrolne.

## 11. Na czym polega podział na klasy równoważności?
**Słowa kluczowe:** przetwarzać tak samo, reprezentanta, klasy poprawne, niepoprawne, Pokrycie EP, zmniejsza liczbę testów.

Dane wejściowe dzieli się na klasy, które system powinien przetwarzać tak samo, i z każdej wybiera się jednego reprezentanta. Wyróżnia się klasy poprawne (np. wiek 18–99) i niepoprawne (poniżej 18, powyżej 99, ułamek, tekst, pole puste). Pokrycie EP to stosunek przetestowanych klas do wszystkich, a technika radykalnie zmniejsza liczbę testów bez utraty sensu.

## 12. Dlaczego w jednym teście umieszczamy tylko jedną klasę niepoprawną?
**Słowa kluczowe:** dwie niepoprawne wartości, odrzucić dane z powodu pierwszej, zamaskowany, pozostałe pola mają wartości poprawne, dokładnie jednego błędu.

Jeśli w jednym teście podamy dwie niepoprawne wartości, system może odrzucić dane z powodu pierwszej i nigdy nie sprawdzić drugiej. Defekt w obsłudze drugiej wartości zostałby zamaskowany. Dlatego pozostałe pola mają wartości poprawne, a test oczekuje dokładnie jednego błędu (tak działało `oczekuj_bledu` w ćwiczeniach 6).

## 13. Czym różni się 2-punktowa analiza wartości brzegowych od 3-punktowej?
**Słowa kluczowe:** wariancie 2-punktowym, granicy, wartość brzegową, najbliższego sąsiada, wariancie 3-punktowym, wewnątrz klasy, więcej testów, przesunięcie granicy.

W wariancie 2-punktowym dla każdej granicy testuje się wartość brzegową i jej najbliższego sąsiada w klasie obok (dla 18–99: 17, 18, 99, 100). W wariancie 3-punktowym dodaje się sąsiada po drugiej stronie granicy, wewnątrz klasy (19 i 98). Wariant 3p wymaga więcej testów, ale wykrywa też błędy typu `== 18` zamiast `>= 18` albo przesunięcie granicy do wnętrza klasy. Przykład z ćwiczeń 2: defekt `parking_fee(1)` wykryła dopiero wartość 1 z wariantu 3p.

## 14. Kiedy warto zastosować tablice decyzyjne?
**Słowa kluczowe:** kombinacji kilku warunków, reguła, akcje, wszystkie kombinacje, luki lub sprzeczności w wymaganiach.

Tablice decyzyjne opłaca się stosować, gdy wynik zależy od kombinacji kilku warunków, np. rabat zależny od karty klienta, kodu i wartości koszyka. Każda kolumna to reguła: zestaw wartości warunków i wynikające z niego akcje. Technika systematycznie pokazuje wszystkie kombinacje i ujawnia luki lub sprzeczności w wymaganiach.

## 15. Na czym polega minimalizacja tablicy decyzyjnej i jakie niesie ryzyko?
**Słowa kluczowe:** scalaniu kolumn, identycznych akcjach, nieistotny („–”), Zmniejsza to liczbę testów, Ryzyko, pominiętej kombinacji, niewykryty.

Minimalizacja polega na scalaniu kolumn o identycznych akcjach, różniących się tylko jednym warunkiem, który wtedy oznacza się jako nieistotny („–”). Zmniejsza to liczbę testów, np. z 8 do 6 w kalkulatorze. Ryzyko: zakładamy, że implementacja rzeczywiście ignoruje ten warunek, więc jeśli kod działa inaczej niż specyfikacja, defekt w pominiętej kombinacji może zostać niewykryty.

## 16. Na czym polega testowanie przejść między stanami?
**Słowa kluczowe:** zbiór stanów i przejść, zdarzeniami, Kryteria pokrycia, przejścia poprawne (0-switch), przejścia niepoprawne, pary przejść (1-switch), akcjach przejścia.

System modeluje się jako zbiór stanów i przejść wywoływanych zdarzeniami, np. konto: A0, A1, A2, zablokowane, zalogowany. Kryteria pokrycia to wszystkie stany, wszystkie przejścia poprawne (0-switch), przejścia niepoprawne oraz pary przejść (1-switch). Pary wykrywają defekty ukryte w akcjach przejścia, np. niezerowanie licznika prób w ćwiczeniach 8, którego pojedyncze przejścia nie ujawniły.

## 17. Dlaczego 100% pokrycia kodu nie oznacza braku defektów?
**Słowa kluczowe:** Pokrycie, fragmenty kodu zostały wykonane, wynik był sprawdzony, brakującej funkcjonalności, błędów w wymaganiach, błędnych asercji, kombinacji danych.

Pokrycie mówi tylko, które fragmenty kodu zostały wykonane, a nie czy wynik był sprawdzony poprawnie. Nie wykryje brakującej funkcjonalności (kodu, którego nie ma), błędów w wymaganiach, błędnych asercji ani defektów zależnych od konkretnych wartości lub kombinacji danych. Test może przejść przez każdą linię i nadal niczego nie sprawdzać.

## 18. Omów techniki testowania oparte na doświadczeniu.
**Słowa kluczowe:** Zgadywanie błędów, typowych pomyłek, Testowanie eksploracyjne, sesjach, kartą testu, list kontrolnych, uzupełniają metody formalne.

Zgadywanie błędów polega na przewidywaniu typowych pomyłek, np. pustych pól, zera, bardzo długich tekstów czy znaków specjalnych. Testowanie eksploracyjne to równoczesne uczenie się systemu, projektowanie i wykonywanie testów w ograniczonych czasowo sesjach, z kartą testu. Testowanie na podstawie list kontrolnych korzysta z gotowych list warunków do sprawdzenia, np. dostępności czy bezpieczeństwa. Te techniki uzupełniają metody formalne, zwłaszcza gdy specyfikacja jest słaba.

## 19. Jak sformułować scenariusze testowe dla formularza rejestracji?
**Słowa kluczowe:** scenariusza pozytywnego, jednej klasie niepoprawnej na test, wartości brzegowe, walidacja działa po stronie serwera, znanego stanu bazy.

Zaczyna się od scenariusza pozytywnego (wszystkie dane poprawne, konto zapisane w bazie), potem po jednej klasie niepoprawnej na test dla każdego pola: login za krótki, z wielkimi literami, zajęty; zły e-mail; wiek poza zakresem; hasło bez cyfry; różne hasła; brak regulaminu. Dochodzą wartości brzegowe długości loginu, hasła i wieku oraz sprawdzenie, że walidacja działa po stronie serwera, a nie tylko przeglądarki. Każdy test powinien zaczynać się od znanego stanu bazy.

## 20. Jakie miejsce zajmuje automatyzacja testów w cyklu życia oprogramowania?
**Słowa kluczowe:** ciągłej integracji, każdej zmianie kodu, regresji, piramidą testów, poziomie jednostkowym i API, poziomie UI, nie zastępuje testowania manualnego, powtarzalną pracę.

Automatyzacja jest częścią ciągłej integracji: testy uruchamiają się przy każdej zmianie kodu i szybko informują o regresji. Zgodnie z piramidą testów najwięcej automatyzuje się na poziomie jednostkowym i API, a mniej na poziomie UI, który jest wolniejszy i droższy w utrzymaniu. Automatyzacja nie zastępuje testowania manualnego, tylko przejmuje powtarzalną pracę.

## 21. Porównaj testy automatyczne i manualne.
**Słowa kluczowe:** szybkie, powtarzalne, tanie przy wielokrotnym uruchamianiu, kosztownego przygotowania i utrzymania, elastyczne, użyteczność, eksplorację, zmęczenie testera, uzupełniają.

Testy automatyczne są szybkie, powtarzalne i tanie przy wielokrotnym uruchamianiu, ale wymagają kosztownego przygotowania i utrzymania przy zmianach aplikacji. Testy manualne są elastyczne, pozwalają ocenić użyteczność, wygląd i nietypowe zachowania, a także prowadzić eksplorację, ale są wolne i podatne na zmęczenie testera. W praktyce oba podejścia się uzupełniają.

## 22. Kiedy automatyzacja testów się opłaca, a kiedy nie?
**Słowa kluczowe:** uruchamiane wielokrotnie, regresja, CI, stabilne, krótkich, jednorazowych projektach, często zmieniającym się UI, ludzkiej oceny, koszt utrzymania skryptów przewyższa zysk.

Automatyzacja się opłaca, gdy testy są uruchamiane wielokrotnie (regresja, CI), wymagania i interfejs są stabilne, a dane i obliczenia złożone (np. wiele reguł tablicy decyzyjnej). Nie opłaca się w krótkich, jednorazowych projektach, przy często zmieniającym się UI, dla testów wymagających ludzkiej oceny (wygląd, użyteczność) oraz gdy koszt utrzymania skryptów przewyższa zysk.

## 23. Jakie są główne problemy automatyzacji testów interfejsu użytkownika?
**Słowa kluczowe:** wolne, kruche, lokalizatory, synchronizacja, zależność od środowiska, stanu danych, kluczowych ścieżek, API lub adres GET.

Testy UI są wolne, bo uruchamiają przeglądarkę, i kruche, bo zmiana układu strony psuje lokalizatory. Trudna jest synchronizacja z asynchronicznie ładującą się stroną, a także zależność od środowiska, wersji przeglądarki i stanu danych. Dlatego test UI warto ograniczać do kluczowych ścieżek, a logikę sprawdzać niżej, np. przez API lub adres GET (ćwiczenia 7: GET był ok. 8 razy szybszy).

## 24. Czym są testy niestabilne (flaky) i skąd się biorą?
**Słowa kluczowe:** różne wyniki dla tego samego kodu, brak właściwej synchronizacji, `sleep`, jawnego oczekiwania, zależność od kolejności testów, wspólnego stanu danych, wolna sieć, animacje, podważają zaufanie.

Test niestabilny daje różne wyniki dla tego samego kodu. Najczęstsze przyczyny to brak właściwej synchronizacji (`sleep` zamiast jawnego oczekiwania), zależność od kolejności testów lub wspólnego stanu danych, wolna sieć lub serwer oraz animacje. Przykład z ćwiczeń 5: test edytora TinyMCE padał mniej więcej raz na trzy uruchomienia, dopóki nie dodaliśmy czekania na treść. Takie testy podważają zaufanie do całego zestawu, więc trzeba je naprawiać, a nie powtarzać.

## 25. Omów architekturę Selenium WebDriver.
**Słowa kluczowe:** biblioteki klienckiej, protokół W3C WebDriver, HTTP/JSON, sterownika, chromedrivera, natywnie, Selenium Manager, Selenium Grid, zdalnie i równolegle.

Test korzysta z biblioteki klienckiej (np. Python), która wysyła polecenia przez protokół W3C WebDriver (HTTP/JSON) do sterownika konkretnej przeglądarki, np. chromedrivera. Sterownik wykonuje je natywnie w przeglądarce i zwraca wynik. Selenium Manager sam pobiera właściwy sterownik, a Selenium Grid pozwala uruchamiać testy zdalnie i równolegle na wielu maszynach.

## 26. Jakimi zasadami kierować się przy wyborze lokalizatorów elementów?
**Słowa kluczowe:** dokładnie jeden element, odporny na zmiany, czytelny, `id`, `name`, atrybuty testowe, krótkie selektory CSS, bezwzględnych ścieżek XPath, zależności od pozycji.

Lokalizator powinien wskazywać dokładnie jeden element, być odporny na zmiany układu strony i czytelny. Najlepsze są `id`, `name` albo specjalne atrybuty testowe (np. `data-test`), potem krótkie selektory CSS. Należy unikać bezwzględnych ścieżek XPath i zależności od pozycji (`nth-child`), bo psują się przy najmniejszej zmianie HTML.

## 27. Jakie rodzaje interakcji z aplikacją może wykonać test w Selenium?
**Słowa kluczowe:** nawigować, klikać, wpisywać, `Select`, alerty, confirm i prompt, ramkami, oknami i kartami, `ActionChains`, JavaScript, zrzuty ekranu.

Test może otwierać adresy i nawigować, klikać, wpisywać i czyścić tekst, wybierać opcje z list (`Select`) oraz zaznaczać pola wyboru. Obsługuje alerty, confirm i prompt, przełącza się między ramkami, oknami i kartami. Przez `ActionChains` wykonuje złożone gesty (najechanie, przeciągnięcie, prawy klik, klawisze), może uruchamiać JavaScript, przewijać stronę, odczytywać atrybuty i właściwości elementów oraz robić zrzuty ekranu.

## 28. Dlaczego synchronizacja jest kluczowym problemem testów UI?
**Słowa kluczowe:** asynchronicznie, `sleep`, Implicit wait, obecność elementu w DOM, widoczność, jawne oczekiwanie, `WebDriverWait`, konkretny warunek.

Strona ładuje i zmienia się asynchronicznie, więc test działający szybciej niż przeglądarka szuka elementów, których jeszcze nie ma lub które są ukryte. `sleep` czeka zawsze tyle samo, więc spowalnia testy i nadal bywa za krótki. Implicit wait czeka tylko na obecność elementu w DOM, a nie na jego widoczność. Najlepsze jest jawne oczekiwanie (`WebDriverWait`) na konkretny warunek, np. widoczność, klikalność czy pojawienie się tekstu.

## 29. Jak zapewnić niezależność testów i zarządzać danymi testowymi?
**Słowa kluczowe:** znanego stanu, nie zależeć od innych testów, kolejności, fixture, reset bazy, unikalnych danych, czyszczenie ciasteczek i sesji, dwukrotne uruchomienie.

Każdy test powinien zaczynać od znanego stanu i nie zależeć od innych testów ani od ich kolejności. Osiąga się to przez fixture przygotowujące i sprzątające (np. reset bazy przez `install.php?reset=1`), generowanie unikalnych danych (`unikalny_login()`), czyszczenie ciasteczek i sesji oraz osobną przeglądarkę lub dane dla testu. Sprawdzianem jest dwukrotne uruchomienie zestawu z tym samym wynikiem.

## 30. Jak chronić dane osobowe w środowisku testowym?
**Słowa kluczowe:** danych osobowych z produkcji, RODO, dane syntetyczne, anonimizację, pseudonimizację, maskowanie, minimalizacja, ograniczony dostęp, usuwanie danych.

Prawdziwych danych osobowych z produkcji nie powinno się kopiować do środowisk testowych bez zabezpieczeń, bo RODO obowiązuje także tam. Stosuje się dane syntetyczne (wygenerowane, jak `jan@example.com`), anonimizację lub pseudonimizację i maskowanie wrażliwych pól. Dochodzą minimalizacja zakresu danych, ograniczony dostęp do środowiska oraz usuwanie danych po zakończeniu testów.
