# Wizja

## 1. Wstęp
Celem niniejszego dokumentu jest ogólne nakreślenie i scharakteryzowanie wymagań stawianych systemowi ze względu na jego przeznaczenie i sposób użycia, a także określenie najważniejszych założeń jego realizacji. Wszelkie decyzje implementacyjne nie są tu podejmowane i opisane zostaną w następnych dokumentach.

### 1.1. Słownik

| Pojęcie       | Definicja     |
| :-------------: |:-------------:|
| **Organizator**      | osoba (lub firma) odpowiedzialna bezpośrednio za konferencję-aligned |
| **Edytor**      | osoba przydzielająca artykuły do recenzji      |
| **Recenzent** | osoba dokonująca recenzji artykułów wysłanych na konferencję      |
| **Autor** | osoba zgłaszająca artykuł na konferencję      |
| **Uczestnik** | osoba zgłaszająca udział w konferencji (równieżbez zgłaszania artykułu)      |
| **Użytkownik** | każda osoba (aktor) korzystająca z portalu obsługującego konferencję      |
| **Artykuł** | opis zagadnienie prezentowanego przez autora, przesyłany do oceny recenzentowi w postaci pliku pdf      |

## 2. Opis problemu
Stworzenie aplikacji wspomagającej organizację konferencji naukowej.
### 2.1. Problem
Organizacja konferencji jest złożonym procesem, który wymaga szeregu logicznie powiązanych ze sobą czynności, zarówno ze strony organizatorów, jak i uczestników. Program ma umożliwić szybkie, łatwe i w dużej mierze zautomatyzowane przeprowadzenie wszystkich czynności związanych z konferencją.

### 2.2. Przyczyna
Problem wynika z dużej liczby zależności między uczestnikami, edytorami i recenzentami. Bez harmonizacji procesów zorganizowanie konferencji na większą skalę staje się bardzo trudnym logistycznie przedsięwzięciem.
### 2.3. Rozwiązanie
Stworzenie aplikacji pomagającej w organizacji i zarządzaniu konferencją.
Do klienta zostanie dostarczona skompilowana wersja aplikacji, którą można uruchamiać na serwerach windowsowych, linuksowych lub macOSowych z zainstalowanym środowiskiem uruchomieniowym Javy (min. JRE1.8). Szczegółowe wymagania zawarte są w punkcie 5 dokumentu [SAD](https://github.com/conference-project/ConferenceManager/wiki/SAD).

## 3. Opis użytkownika i zewnętrznych podsystemów

  * **Uczestnik** - zakłada konto w systemie, wypełnia formularz konferencji.
  * **Organizator** - rozsyła e-maile do autorów i recenzentów, tworzy konferencję (wydarzenie) oraz ustala formę formularza rejestracyjnego dla uczestników konferencji.
  * **Edytor** - wysyła zaproszenia do recenzentów i przydziela artykuły do recenzji.
  * **Recenzent** - odpowiada na zaproszenie edytora, określa rodzaj tematyki, wyraża (lub nie) zgodę na recenzję oraz recenzuje artykuł.
  * **Autor** - zakłada konto w systemie, zgłasza artykuł i wypełnia formularz konferencji.



## 4. Opis produktu
### 4.1. Ogólne spojrzenie na produkt
  * Logowanie do systemu
  * Różne typy kont (autor, organizator, edytor)
  * Recenzent nie posiada konta w systemie
  * Jednorazowo obsługujemy jedną konferencje (sprzedajemy produkt dla jednego klienta)
  * Predefiniowane dziedziny zainteresowań użytkowników

### 4.2. Założenia i zależności
  * Możliwość szybkiej modyfikacji CSS-ów (dostosowanie wyglądu strony do klienta)
  * Paypal (nice to have)
  * Double blind review (nice to have)
  * Obsługa przez np. gmaila (nice to have)

## 5. Wymagania funkcjonalne i ich priorytety

**Priorytet: MoSCoW (Must, Should, Could, Won’t)**

Uczestników konferencji:
  * zgłoszenie pracy na konferencję  **(M)**
  * możliwość uaktualnienia pracy po recenzji **(S)**

Formularz (definiowany przez organizatora) dla recenzentów:
  * Recenzenci otrzymują do sprawdzenia artykuł zgodne z ich kwalifikacjami
  * Recenzent wypełnia formularz recenzji dla danego artykułu **(M)**
  * Recenzent może odmówić recenzji artykułu **(M)**
  * Recenzent ma określony czas na sprawdzenia artykułu, gdy czas dobiega końca aplikacja wysyła powiadomienie mailem.**(C)**

Organizator:
  * Dodaje maile uczestników własnoręcznie **(M)**, z pliku CSV **(C)** lub dodawane są automatycznie przy rejestracji uczestników **(C)**.
  * Rozsyła maile do autorów i recenzentów **(M)**
  * Aplikacja umożliwia stworzenie formularza rejestracji z:
    * Wyborem hotelu **(M)**
    * Wymaganiami co do posiłków **(M)**
    * Imprezami dodatkowymi **(M)**

Edytor:
  * Wysyła zaproszenia do recenzentów **(M)**

Inne:
* Gdy artykuł jest zaakceptowany autor kończy wypełniać formularz rejestracji **(M)**.
* Aplikacja ma możliwość wydruku wypełnionego formularza **(W)**.

## 6. Wymagania jakościowe
  * Przejrzysty i prosty interface
  * Szybkie działanie
  * Czytelny wydruk formularza, najlepiej na stronie A4, ze wszystkimi najważniejszymi informacjami: temat pracy, miejsce konferencji, miejsce noclegu, rodzaj posiłków oraz harmonogram spotkań, imię i nazwisko uczestnika
  * Czytelne, automatyczne powiadomienia mailowe
  * Niezawodność
  * Łatwość utrzymania i rozbudowy
  * Struktura ułatwiająca testowanie

## 7. Inne wymagania

### 7.1. Stosowane standardy
  * HTML5
  * Java (Spring, Hibernate)
  * Git
  * Maven

### 7.2. Wymagania systemowe i technologiczne
  * Zapewnienie bezpiecznego przechowywania i przetwarzania danych osobowych
  * Zapewnienie obsługi transakcji za pośrednictwem PayPala
  * Korzystanie z poziomu przeglądarki (Chrome, Edge, Safari)

## 8. Wymagania stawiane dokumentacji

### 8.1. Podręcznik użytkownika
  * Podręcznik powinien być pogrupowany tematycznie
  * Podręcznik powinien posiadać strukturę drzewiastą, która umożliwia szybkie poruszanie się po manualu i znajdowanie opisów określonych funkcjonalności
  * Dokumentacja musi być dostępna w języku angielskim

### 8.2. Podręcznik instalacji i konfiguracji
  * Musi stanowić wstępną część podręcznika użytkownika
  * Powinien umożliwiać prawidłową instalację i konfigurację dla osób bez doświadczenia informatycznego

### 8.3. Dokumentacja techniczna
  * Wykonywana przy pomocy systemów automatycznej generacji dokumentacji (np. Javadoc)
  * Samo-dokumentujący się kod