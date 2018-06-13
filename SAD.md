# Architektura systemu (SAD)

## 1. Wstęp

Celem niniejszego dokumentu jest prezentacja założeń podstawowych elementów architektury systemu.

Ogólny model systemu:

![sad-1](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=531&tok=ffc24d&media=wzorzec_projektu:organizacja_konferencji.jpg)

W pierwszej kolejności postanowiono dostarczyć funkcjonalności związanych z obiegiem dokumentów tj. możliwość dodawania pliku pdf przez uczestnika konferencji zgłaszającego artykuł, wyświetlanie i ocena tego pliku przez recenzenta. Istotnym również było umożliwienie edytorowi wyświetlenia listy uczestników oraz listy artykułów z informacją o zaakceptowaniu lub nie przez recenzenta. W oparciu o te informacje edytor może wysłać link z nieocenionym artykułem do recenzenta.

## 2. Założenia i cele architekturalne

System został oparty na wzorcu architektonicznym Model-Widok-Kontroler (MVC), wykorzystującym framework Spring z z wykorzystaniem narzędzia SpringBoot do szybkiej inicjalizacji projektu. Jest to jedna z pierwszych i dobrze rozwinięta platforma micro-serwisów, która zyskała ogromną popularność i posiada szerokie zaplecze technologiczne. Spring ułatwia dostęp do bazy danych, przy czym pozostawia duże możliwości w zarządzaniu transakcjami oraz upraszcza integracje z innymi frameworkami Javy (Hibernate ORM). Umożliwia także proste zastosowanie silnika generowania widoku 'Thymeleaf'. Framework Spring tworzony jest przez społeczeństwo programistów dla programistów, więc można być pewnym, że rozwiązuje on typowe problemy z jakimi programista spotyka się w codziennej pracy z kodem, dodatkowo - w przypadku wystąpienia problemów - można liczyć na pomoc w znalezieniu rozwiązania.
Odpowiedni podział odpowiedzialności zapewnia łatwość w rozwijaniu systemu, upraszcza pracę grupową, poprawia czytelność oraz usprawnia reużywalność kodu. Ze względu na niewielkie rozmiary systemu zdecydowano się na użycie bazy danych zapisywanej do pliku i przechowywanej na serwerze. Warstwa dostępu do danych realizowana jest przy pomocy frameworku Hibernate.
Dostęp do bazy zrealizowany jest poprzez pojedynczą instancję obiektu klasy DatabaseConnector, która realizuje wzorzec projektowy Singleton. Pozwala to uniknąć niepotrzebnego zapisu wielu obiektów w pamięci i zapewnia jednowątkowość połączenia w przypadku próby użycia wielu wątków dzielących to samo połączenie.

Sytem do zarządzania konferencją ConferenceMenager jest aplikacją webowa opartą o klasycznej architekturze z modelem warstwowym.

Warstwa prezentacji została zrealizowana za pomocą html-a (generowanego z wykorzystaniem Thymeleaf) z zastosowaniem klasycznego modelu pełnego przeładowania strony. Każda akcja użytkownika wymagająca komunikacji przeglądarki z serwerem powoduje przesłanie z serwera www kompletnego kodu html całej strony. Jest to proste rozwiązanie zapewniające niezawodność i wymagające mniejszych nakładów pracy, co przekłada się na możliwość terminowego dostarczenia gotowego produktu. Wybór takiego modelu prezentacji widoku podyktowany był posiadaniem przez zespół kompetencji w tym zakresie.

## 3. Model logiczny

Na model systemu składają się:
  - obiekty kontrolne,
  - obiekty interfejsu użytkownika,
  - obiekty konfiguracyjne: parametry, konfiguracje

Podstawowym składnikiem modelu danych są klasy ściśle odpowiadające dziedzinie
systemu tzn. reprezentujące uczestniczące w systemie osoby lub rzeczy wykorzystywane w procesach systemu. Identyfikację analizę przypadków użycia.
Poniżej zaprezentowano zidentyfikowane klasy dziedziny systemu.

model - zawiera informacje o encjach przechowywanych w bazie danych

  * **Participant** - każdy rejestrujący się na konferencje uczestnik (jego dane),
  * **Article** - artykuł załączany przez uczestnika-autora i oceniany przez recenzenta. Pozytywna ocena umożliwia udział w konferencji w roli autora
  * (**Reviewer** - w planach - reprezentuje dane recenzenta)

## 4. Model implementacji

Perspektywa implementacyjna zajmuje się podziałem Systemu na składowe realizujące
poszczególne jego zadania, które grupują w sobie części systemu ściśle ze sobą
powiązane. 

**Komponent systemu**   &    **metody:**
  - model - modelujący encje z bazy danych
  - persistence - zapewniający dostęp do danych,  umożliwiający konfiguracje systemu i łączenie z baza danych
     * w tym DatabaseConnector oparty o wzorzec singletonu zawierający następujące metody:
       * addArticle(Article, String)
       * addParticipant(Participant)
       * commentForArticle(String, String)
       * deleteArticle(String)
       * deleteParticipant(String)
       * getArticle(String)
       * getArticles()
       * getParticipant(String)
       * getParticipants()
       * rateArticle(String, int)
       * teardown()
       * updateArticle(String, String, String, String)
       * updateParticipant(String, String, String, String, String)
  - web.app - odpowiada za uruchomienia aplikacji
  - controllers - zapewniający obsługę danych wprowadzanych przez użytkownika systemu oraz budowę modeli
     * ArticleController - obsługujący akcje związane z dodawaniem, usuwaniem, edytowaniem artykułu
     * LoginController  - obsługujący logowanie użytkowników sytemu
     * MainController  - obsługujący akcje związane wyświetlaniem strony startowej o konferencji i menu nawigacyjnego 
     * ParticipantsController  - obsługujący akcje związane z dodawaniem, usuwaniem, edytowaniem uczestnika
     * RevisionController  - obsługujący akcje związane z ocenianiem artykułu

**Diagram klas**

![sad-3](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=380&tok=74bbb0&media=doc_gr3:cd.png)
  
## 5. Model wdrożenia
Do uruchomienia aplikacji wymagane jest następujące oprogramowanie:
- System operacyjny: Windows, macOS albo Linux
- Java 1.8 

Po stronie klienta do obsługi aplikacji wymagana jest przeglądarka internetowa: Chrome, Edge, Firefox lub Safari.

Skompilowana aplikacja, gotowa do uruchomienia na maszynie wirtualnej Javy wymaga środowiska uruchomieniowego (min. JRE1.8) oraz połączenia z bazą danych (obecnie SQLite). Użycie ograniczone jest do zapisanych w licencji ilości maszyn, na których klient może korzystać z dostarczonego oprogramowania oraz czasu trwania wydarzenia, na potrzeby którego została przygotowana aplikacja. Wszelkie modyfikacje i przedłużenie licencji pozostają obszarem do dalszych negocjacji. Nie wchodzi w grę sprzedaż kodu źródłowego wraz z przeniesieniem majątkowych praw autorskich.
  
Wdrożenie ograniczone zostanie do przeszkolenia użytkowników z możliwości systemu.