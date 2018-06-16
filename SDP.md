# SDP

## 1. Wstęp
Celem niniejszego dokumentu jest wyznaczenie ról poszczególnych uczestników projektu oraz przewidywanego harmonogramu prac.

## 1.1. Słownik

| Pojęcie | Definicja |
| :-------------: |:-------------:|
|   Development   |   Dostarcza produkt zgodny ze specyfikacją.   |
|   User Experience   |   Poprawia jakość użytkowania aplikacji.   |
|   Product Management   |   Dba o spełnienie wymagań klienta.   |
|   Test   |   Odpowiada za poprawne działanie aplikacji.   |
|   Release Management   |   Wdraża aplikację u klienta.   |
|   Program Management   |   Dba o termin wykonania i spełnienie wymagań produktu.   |
|   Aplikacja   |   System konferencyjny, będący przedmiotem zamówienia.   |      


## 2. Organizacja projektu

| Osoba | Rola |
| :-------------: |:-------------:|
|   Karol Dziedzic   |   User Experience   |
|   Mateusz Marcinkowski   |   Test   |
|   Anna Miłaczewska   |   Development   |
|   Krystian Motawa   |   Test   |
|   Jacek Sandomierski   |   Program Management   |
|   Tomasz Skóra   |   Product Management   |
|   Aleksandra Warzecha   |   Development   |

## 3. Harmonogram

| Faza | Iteracja | Data | Główne cele | Produkty |
| :-------------: |:-------------:| :-------------: |:-------------:| :-------------: |
|1| 3.1-3.2| 11.03. - 6.04.2018|Określenie zakresu prac i wymagań klienta| Dokumentacja: specyfikacja |
|2|3.3|7.04. - 18.04.2018 | Usystematyzowanie use-case'ów| Makiety |
|3|3.4-3.5|19.04-04.05.2018| Przygotowanie bazowego środowiska aplikacji do dalszego rozwoju| System w wersji szkieletowej |
|4|3.6-3.7 |04.05-12.05|Rozszerzenie funkcjonalności aplikacji do poziomu MVP, aktualizacja i uzupełnienie dokumentacji, testy| System + dokumentacja |
|5|3.8||Dodanie bazy recenzentów, możliwości ich wyboru z listy przez edytora i wysyłania powiadomień e-mail z systemu, aktualizacja i uzupełnienie dokumentacji, testy| System + dokumentacja |
|6|3.9-4.1||Dodanie możliwości tworzenia profili użytkowników typu edytor, recenzent i uczestnik oraz zarządzania nimi z poziomu przeglądarki, aktualizacja i uzupełnienie dokumentacji, testy| System + dokumentacja |
|7|4.2||Dodanie kreatora konferencji, pozawalającego na samodzielną modyfikację aplikacji przez klienta na potrzeby kolejnych wydarzeń z użyciem przeglądarki, aktualizacja i uzupełnienie dokumentacji, testy| System + dokumentacja |


### 3.1. Iteracja

Omówienie wymagań z klientem. Przygotowanie wstępnej wersji dokumentacji: specyfikacja wymagań, rejestr ryzyka, słownik pojęć, itp.

### 3.2. Iteracja

Przedstawienie wstępnych założeń klientowi. Ustalenie i opisanie funkcjonalności potrzebnych do uzyskania MVP (Minimum Viable Product).

### 3.3. Iteracja

Przygotowanie makiet.

### 3.4. Iteracja 

Przygotowanie środowiska deweloperskiego.

### 3.5. Iteracja

Development podstawowych funkcjonalności systemu: rejestracja uczestnika, panel edytora.

### 3.6. Iteracja

Rozszerzenie systemu o stronę główną i stronę oceny dla recenzenta. Dodanie styli.

### 3.7. Iteracja

Obsługa dodawania i pobierania plików PDF, rozszerzenie funkcjonalności oceny dla recenzenta.

### 3.8. Iteracja

Dodanie bazy recenzentów, możliwości zarządzania nią i automatycznego wysyłania powiadomień o artykule do recenzji przez edytora. Dodanie opcji importu danych recenzentów z pliku .csv.

### 3.9. Iteracja

Dodanie możliwości tworzenia profilu edytora, logowania i wprowadzania modyfikacji.

### 4.0. Iteracja

Dodanie możliwości tworzenia profilu uczestnika, logowania i wprowadzania modyfikacji.

### 4.1. Iteracja

Dodanie możliwości tworzenia profilu recenzenta, logowania i wprowadzania modyfikacji oraz wybierania zakresu tematycznego. Dodanie opcji wysyłania automatycznych powiadomień do recenzentów o zbliżającym się terminie oceny artykułów.

### 4.2. Iteracja

Dodanie kreatora konferencji, gdzie z pomocą formularza właściciel licencji będzie mógł stworzyć / modyfikować kolejne wydarzenia.

## 4. Plan testów

### 4.1 Wstęp

Etap testowania w naszym projekcie ma na celu wykrycie i usunięcie błędów w aplikacji, oraz ocenić niezawodność oprogramowania, która zostanie przedstawiona na potrzeby wewnętrzne zespołu. Testy mają na celu zapewnienie niezbędnej funkcjonalności programu. Testy powinny być wykonywane zgodnie z procedurami. W sytuacji pojawienia się błędów w programie lub poprawnego zadziałania testowanego obiektu wszystkie występujące stany muszą zostać zapisane. Testy przeprowadzane są od początku powstania projektu, czyli od momentu powstawania pierwszych rozdziałów dokumentacji, powinny być one przeprowadzane zgodnie z przyjętym wcześniej harmonogramem. Stały nadzór i weryfikacja są wymagane w celu wczesnego wykrycia błędów i niepożądanych działań, które miałyby wpływ na końcowy efekt, jakim jest tworzony system, czyli powodzenie naszego przedsięwzięcia (projektu) w dużej mierze zależy od rzetelności przeprowadzonych testów oraz poprawek błędów, które dzięki tym testom zostały wykryte.

Główne założenia procesu testowania, opierają się na wymaganiach funkcjonalnych oraz ich priorytetach (Must, Should, Could, Won’t). Wymagania podzielone zostały według użytkowników. Na tej podstawie zostaną stworzone scenariusze testowe zgodnie z metodologią behavior-driven development (BDD). Poniżej umieszczono wymagania funkcjonalne dla poszczególnych użytkowników:

**Uczestnik konferencji:**

zgłoszenie pracy na konferencję (M) możliwość uaktualnienia pracy po recenzji (S) Formularz (definiowany przez organizatora) dla recenzentów Recenzenci otrzymują do sprawdzenia artykuł zgodne z ich kwalifikacjami Recenzent wypełnia formularz recenzji dla danego artykułu (M) Recenzent może odmówić recenzji artykułu (M) Recenzent ma określony czas na sprawdzenia artykułu, gdy czas dobiega końca aplikacja wysyła powiadomienie mailem.(C)

**Organizator:**

Dodaje maile uczestników własnoręcznie (M), z pliku CSV (C) lub dodawane są automatycznie przy rejestracji uczestników (C). Rozsyła maile do autorów i recenzentów (M) Aplikacja umożliwia stworzenie formularza rejestracji z: Wyborem hotelu (M) Wymaganiami co do posiłków (M) Imprezami dodatkowymi (M)

**Edytor:**

Wysyła zaproszenia do recenzentów (M) Gdy artykuł jest zaakceptowany autor kończy wypełniać formularz rejestracji (M). Aplikacja ma możliwość wydruku wypełnionego formularza (W).

Wymagania niefunkcjonalne (jakościowe) nie są przedmiotem testów.

### 4.2 Cel testów

Celem tego dokumentu jest ułatwienie pracy osobom odpowiedzialnym za testy, zorganizowanie, uporządkowanie procesu testowania i uniknięcie jego przypadkowości lub niepotrzebnej powtarzalności aby w ograniczonym czasie zweryfikować aplikacje maksymalnie efektywnie zgodnie z oczekiwaniami klienta.


### 4.3 Ogólne założenia testów

Razem z kolejnymi krokami realizacji projektu „Konferencja” będą realizowane kolejne etapy testowania, zgodnie z przyjętym harmonogramem. Będzie to miało znaczący wpływ na ostateczną postać naszego projektu. Całe testowanie ma na celu podniesienie niezawodności oprogramowania a co za tym idzie sprostanie wymaganiom klienta i standardów konstrukcji oprogramowania.

W związku z jednorazowym dostarczaniem aplikacji do użytkownika i braku planów jej późniejszego rozwoju zrezygnowano ze stosowania testów automatycznych, które przynoszą rezultaty w długiej perspektywie. Niniejszy plan nie obejmuje również testów jednostkowych, które leżą w gestii osób rozwijających aplikacje. Zakłada się, one na podstawie własnej wiedzy i znajomości kodu będą w stanie najlepiej ocenić kiedy zachodzi potrzeba pokrycia kodu testami jednostkowymi. Testy opierają się na technice „czarnej skrzynki”, która zakłada, że tester reprezentujący użytkownika nie zna struktury, architektury ani szczegółów technicznych kodu i skupia się tylko na końcowej weryfikacji aplikacji pod kątem zgodności z oczekiwaniami.

### 4.4 Zakres i poziomy testów

Testy eksploracyjne wykonywane są bez szczegółowych wytycznych zgodnie z założeniami opisanymi w dokumentacji natomiast testy funkcjonalne i akceptacyjne wykonywane są zgodnie ze scenariuszami testowymi, które są osobnym dokumentem dołączonym do planu testów.

### 4.4.1 Testy exploracyjne

Pierwszym poziomem weryfikacji aplikacji są testy eksploracyjne. Nie podlegają one szczegółowej specyfikacji z założenia mają one się opierać głównie na intuicji testerów manualnych. Testy te mają być na bieżąco wykonywane wraz z dostarczaniem przez zespół developerski poszczególnych komponentów aplikacji. Funkcjonalności, moduły, które działają prawidłowo w trakcie wykonywania testów eksploracyjnych, pozwalają na późniejsze wykonanie test casów z nimi związanych i skupieniu się na elementach, które podczas testów wywołały błędy a tym samym zajęcia się nimi w pierwszej kolejności. Dzięki temu problematyczne elementy aplikacji powinny doprowadzić do aktualizacji scenariuszy testowych co ma poprawić ich skuteczność. Testy eksploracyjne są ograniczone czasem w harmonogramie , który nie może zostać przekroczony. Dopuszcza się odstępstwo od tej reguły tylko w przypadku błędów o najwyższym priorytecie i za zgodą project managera.

### 4.4.2 Testy funkcjonalne

Testy funkcjonalne projektu składają się z trzech oddzielnych kategorii.

Testy funkcjonalności

Test funkcjonalności skupia się na przypadkach, które mogą być użyte oraz biznesowej funkcjonalności. Celem tych testów jest weryfikacja danych, które są poprawnie przyjmowane, przetwarzane oraz uzyskiwane jako wynikowe. Testy cyklu biznesowego Test ten przeprowadza symulacje czynności, jakie będą wykonywane w programie, który tworzymy, przez użytkownika podczas pracy z tym systemem.

Testy cyklu biznesowego

Testowanie interfejsu użytkownika (UI) służy do zweryfikowania graficznej interakcji systemu z użytkownikiem. Celem tego testu jest sprawdzenie, czy (UI) zapewnia użytkownikowi właściwy dostęp do wszystkich funkcji systemu, oraz odpowiednią nawigację przez te funkcje. Dodatkowo dzięki testowi weryfikuje się czy wszystkie obiekty interfejsu są niezbędne i czy odpowiednie do wymogów klienta. Nie ocenia się efektów wizualnych.

### 4.4.3 Testy akceptacyjne użytkownika (UAT)

Testy akceptacyjne to ostatni z etap weryfikacji oprogramowania. Ich celem jest ostateczna walidacja aplikacji pod kątem przyszłej pracy użytkownika. Ten etap testów to działanie mające na celu potwierdzenie, że wszystkie procesy, procedury, czynności, systemy działają w sposób zgodny z wcześniejszymi założeniami. Testy akceptacyjne imitują zachowanie użytkownika zgodnie z wszystkimi przypadkami użycia. Przeprowadzane są przy użyciu sprzętu i systemu z zainstalowanymi wszystkimi komponentami wymaganymi i wymienionymi w specyfikacji (dostęp do PayPal-a, działanie programu z przeglądarek: Chrome, Edge i Safari)

### 4.5 Harmonogram testów

Testy eksploracyjne - Etap ten nie ma ściśle określonej początkowej ramy. Ma on przebiegać wraz w kolejnymi iteracjami z użytkownikiem jak i rozwojem aplikacji. Testy te muszą zostać zakończone przed 8.05.2018 kiedy cały zespół testerski musi skupić się na testach funkcjonalnych i akceptacyjnych. Intuicja i doświadczenie testerów.

Testy funkcjonalne 9-10.05.2018 Scenariusze testowe

Testy akceptacyjne użytkownika 11-12.05.2018 Scenariusze testowe dostępne pod linkiem: [klik!](https://docs.google.com/document/d/1STDkVBDZZG7I1dMHYAlyYq8NDtTudvLiUZPVG_Jx2KI/edit)

### 4.6 Podział zadań 

wzajemne sprawdzenie dodawanych funkcjonalności przez pozostałych członków zespołu

### 4.7 Przygotowanie zasobów potrzebnych do testowania









## 5. Plan akceptacji produktu

Zaprezentowanie klientowi funkcjonalności systemu MVP

Uwzględnienie zmian klienta w zakresie MVP

Przekazanie produktu do klienta