# Specyfikacja wymagań

## 1. Wstęp

### Wymagania uzytkownika:

### Wymagania funkcjonalne

**Priorytet: MoSCoW (Must, Should, Could, Won’t)**
  * Autor zgłasza pracę na konferencję. **(M)**
  * Edytor przekazuje recenzentowi artykuł do recenzji. **(M)**
  * Recenzent wypełnia formularz recenzji. **(M)**
  * Po zaakceptowaniu artykułu, autor wypełnia formularz rejestracji. **(S)**
  * Uczestnik zgłasza udział w konferencji bez zgłaszania artykułu. **(S)**
  * Autor uaktualnia pracę po otrzymaniu recenzji. **(S)**
  * Organizator rozsyła maile do uczestników i recenzentów. **(C)**
  * Organizator tworzy bazę e-maili wpisując je ręcznie, importując z pliku CSV lub z danych rejestracyjnych uczestników. **(C)**
  * Recenzent wybiera tematykę, z której chce otrzymywać artykuły do recenzji. **(C)** 
  * Recenzent odmawia recenzji artykułu. **(C)** 
  * Edytor wysyła zaproszenia do recenzentów. **(C)**
  * System po pewnym czasie przypomina recenzentowi o obowiązku recenzji. **(W)** 
  * Organizator definiuje formularz rejestracji. **(W)**
  * Użytkownik drukuje wypełniony formularz. **(W)**

### Wymagania niefunkcjonalne

  * Przejrzysty i prosty interface
  * Szybkie działanie
  * Niezawodność
  * Łatwość utrzymania i rozbudowy
  * Struktura ułatwiająca testowanie

### 1.1. Słownik

|   **Pojęcie**   |   Definicja   |
| :------: | :------: |
|   **Organizator**   |   osoba (lub firma) odpowiedzialna bezpośrednio za konferencję   |
|   **Edytor**   |   osoba przydzielająca artykuły do recenzji   |
|   **Recenzent**  |   osoba dokonująca recenzji artykułów wysłanych na konferencję   |
|   **Autor**   |   osoba zgłaszająca artykuł na konferencję   |
|   **Uczestnik**   |   osoba zgłaszająca udział w konferencji (bez zgłaszania artykułu)   |
|   **Użytkownik**   |   każda osoba (aktor) korzystająca z portalu obsługującego konferencję   |

## 2. Aktor
   

### 2.1. Diagram przypadków użycia

**Pierwotny plan:**

![ucd](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=746&h=682&tok=8bef45&media=doc_gr3:mwo-3-ucd_1_.png)

**Minimal Viable Product (MVP)**

![ucd mvp](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=723&h=453&tok=23ca8d&media=doc_gr3:mwo-3-ucd-mvp.png)

### 2.2. Przypadki użycia

**Wypełnienie formularza rejestracyjnego i zgłoszenie pracy**

Aktorzy: Uczestnik

  - Uczestnik-autor klika przycisk rejestracja z menu. SYSTEM wyświetla formularz rejestracyjny

![uc1-1](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=77fa57&media=doc_gr3:1.jpg)

  - Uczestnik-autor uzupełnia pola formularza wpisując swoje imię, nazwisko, afiliację i adres e-mail.
  - JEŚLI Uczestnik nie zgłasza artykułu, to klika "Zgłoś swój udział"

![uc1-2](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=616b05&media=doc_gr3:2.jpg)

  - W PRZECIWNYM RAZIE (uczestnik chce zgłosić artykuł):
     * Uczestnik-autor zaznacza pole: “chcę zgłosić artykuł”
     * SYSTEM wyświetla formularz do wprowadzenia tytułu, tematu oraz załączenia pliku.
     * JEŚLI Uczestnik-autor wypełnia pol formularza, załaduje plik i kliknie: "Zatwierdź artykuł"

![uc1-3](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=9faae0&media=doc_gr3:4.jpg)

     * SYSTEM wprowadza dane do bazy i wyświetla okienko z informacją o poprawnym przebiegu zgłoszenia i przyciskiem umożliwiającym powrót do strony głównej

![uc1-4](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=a49cbe&media=doc_gr3:3.jpg)

     * JEŚLI Uczestnik nie załaduje pliku i kliknie przycisk "Zatwierdź artykuł"
     * SYSTEM wyświetla okienko z informacją o nieprawidłowym przebiegu zgłoszenia i przyciskiem umożliwiającym powrót do rejestracji

![uc1-5](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=1fa783&media=doc_gr3:3b.jpg)

**Wypełnienie formularza recenzji**

Aktorzy: Recenzent
  - Recenzent odbiera wiadomość z hiperłączem do ‘Panelu Recenzenta’ z konkretnym artykułem do oceny.
  - SYSTEM wyświetla formularz oceny oraz artykuł.

![uc2-1](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=104fcb&media=doc_gr3:r1.jpg)

  - Recenzent wybiera ocenę klikając na konkretną gwiazdkę w skali od 1 do 5 i wpisuje komentarz. Na końcu klika na przycisk "Prześlij ocenę"

![uc2-2](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=c09a05&media=doc_gr3:r2.jpg)

  - SYSTEM wprowadza dane do bazy i wyświetla w okienku podziękowania za przesłanie oceny oraz przycisk przekierowujący do strony głównej konferencji

![uc2-3](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=ec250a&media=doc_gr3:r3.jpg)

  - JEŚLI Recenzent pozytywnie ocenił artykuł (>=3) i ponownie otworzy link i prześle ocenę - system wyświetli informacje o braku możliwości zmiany oceny dla zaakceptowanego artykułu

**Przydzielenie artykułu do recenzji**

Aktorzy: Edytor
  - Edytor klika: "logowanie" i SYSTEM wyświetla pola do wprowadzenia loginu i hasła oraz przycisk "zaloguj się"

![uc3-1](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=7335a8&media=doc_gr3:e1.jpg)

  - Edytor loguje się do systemu wpisując w formularzu swój login oraz hasło i zatwierdzając je przy pomocy przycisku “Zaloguj się”.

![uc3-2](hhttps://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=e0a47b&media=doc_gr3:e2.jpg)

  - JEŚLI login i/lub hasło są nieprawidłowe, SYSTEM wyświetla powiadomienie o błędnych danych logowania. Edytor naciska przycisk “Spróbuj ponownie” i wraca do punktu 1.

![uc3-3](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=26c5e3&media=doc_gr3:e3.jpg)

  - JEŚLI login i hasło są prawidłowe, SYSTEM wyświetla wykaz uczestników i artykułów w postaci tabeli. Edytor kopiuje hiperłącza przyporządkowane jeszcze nieocenionym artykułom (mającym 0 w kolumnie “ocena”) i wysyła je wybranym recenzentom.

![uc3-4](https://jagular.iisg.agh.edu.pl/~olekb/mpp/lib/exe/fetch.php?cache=&w=900&h=671&tok=c515aa&media=doc_gr3:e4.jpg)