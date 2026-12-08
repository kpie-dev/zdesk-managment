# Architektura techniczna i wymagania jakościowe

**Kierunek rekomendowany:** React PWA + NestJS + PostgreSQL w postaci modułowego monolitu. Jeden kod domenowy, jedna baza operacyjna, osobny proces API i worker zadań w tle.

## 1. Wymagania techniczne wynikające z procesu

- Aplikacja musi obsługiwać pracę offline i późniejszą synchronizację, a więc potrzebuje klienta utrzymującego własną, trwałą kolejkę działań.
- Rezerwacje, zużycie materiałów, własność wyrobów i kolejność produkcji wymagają transakcyjnej bazy oraz ochrony przed równoległym przydziałem.
- Integracje zewnętrzne nie mogą być wywoływane w transakcji biznesowej ani opóźniać kliknięcia pracownika.
- Ponowienie tego samego polecenia lub brak odpowiedzi po zapisie nie może tworzyć drugiego zamówienia, ruchu, maila lub faktury.
- Tablet hali ma prosty interfejs dotykowy; biuro ma widoki list/rejestrów i kartę zamówienia.
- Współbieżność: do około 20 osób. Wydajność hostingu ustalamy po testach ze zbliżonym wolumenem historii i synchronizacji.

## 2. Rekomendowany stos

| Obszar | Technologia |
|---|---|
| Frontend | React + TypeScript + Vite. |
| PWA | Service worker przez Workbox lub `vite-plugin-pwa`; trwałe dane i polecenia w IndexedDB (np. Dexie). |
| Widoki i zapytania | Wspólny system komponentów dopasowany do tabletu/desktopu, TanStack Query dla odczytów i cache online. |
| Backend | NestJS + TypeScript, na wspieranym wydaniu Node.js LTS. |
| API | REST, dokumentacja OpenAPI; jawna wersja kontraktu poleceń offline. |
| Walidacja | Zod lub równoważne schematy walidujące dane w czasie wykonania, współdzielone gdzie bezpieczne. |
| Baza | PostgreSQL, transakcje, constraints, indeksy, jawne blokady dla operacji krytycznych. |
| Dostęp do bazy | Drizzle lub zbliżone narzędzie; jawny SQL dla krytycznych transakcji, migracji i współbieżności. |
| Zadania | Tabela transactional outbox/inbox i worker z trwałym leasingiem. Bez brokera zewnętrznego na start. |
| Sesje | Konta imienne, sprawdzona biblioteka uwierzytelniania, sesje serwerowe; backend autoryzuje każdą operację. |
| Pliki | Prywatny magazyn obiektowy S3-compatible; adapter do Azure Blob, jeśli zostanie wybrane Azure. |
| Wdrożenie | Linux, obrazy Docker; Docker Compose na VPS lub kontenery zarządzane w chmurze. |
| Testy | Vitest/Jest, PostgreSQL integracyjny, Playwright, testy kontraktów API i CI. |

Wersje zależności i biblioteki sesji trzeba zatwierdzić w zadaniu inicjującym po sprawdzeniu utrzymania, licencji, zgodności z wymaganiami i aktualnego bezpieczeństwa.

### Dlaczego nie stos starego planu?

`zdesk-erp` używa PostgreSQL, Django/Python i htmx. To dobry wariant dla aplikacji serwerowej online, ale pierwotny projekt wykluczał zapisy tabletu offline. Nowe wymaganie PWA z trwałą kolejką wymaga rozbudowanego klienta; dlatego rekomendowany jest React PWA. NestJS pozwala współdzielić TypeScript i typowane kontrakty między klientem i API. React + Django pozostaje wykonalną alternatywą, ale nie wybranym kierunkiem planu.

Technologia zmiany nie znosi sprawdzonych wymagań: PostgreSQL, ograniczenia w bazie, testy współbieżności, jawny dziennik, kolejka asynchroniczna oraz readback integracji pozostają właściwe.

## 3. Komponenty logiczne

```text
Przeglądarka / tablet
  React PWA
  IndexedDB: pobrane dane + kolejka poleceń + outbox lokalny
                 |
            HTTPS / REST
                 |
  NestJS API (modułowy monolit)
       |                |
       |         PostgreSQL
       |     domena, wersje, ruchy,
       |    audyt, inbox/outbox, feed
       |
  osobny worker integracyjny
    | Sellasist | wFirma | Airtable | poczta
                 |
         prywatne pliki obiektowe
```

W jednej aplikacji serwerowej są logiczne moduły: identity, zamówienia, klienci, płatności, katalog/BOM, magazyn, zakupy, produkcja, jakość/pakowanie, fakturowanie, synchronizacja i analityka. Nie rozdzielamy ich na mikroserwisy bez mierzalnej potrzeby.

Worker jest osobnym procesem ze względu na dostęp do sekretów i długotrwałe ponowienia. Korzysta ze wspólnych operacji domenowych, nie z kopii reguł biznesowych. API nie przechowuje sekretów integracji i nie wysyła dokumentów z procesu żądania użytkownika.

## 4. Wymagania dla bazy i modelu

- Zamówienia/pozycje, ich wersje i mapowania do ID Sellasist.
- Klienci i jawna klasyfikacja workflow; osobne dane nabywcy, odbiorcy i płatnika.
- Potwierdzenia/obserwacje płatności oraz ich alokacje do dokumentów.
- Produkty proste/złożone, jednostki, wersje BOM i snapshoty zatwierdzonych zleceń.
- Zlecenia produkcyjne dla pozycji/partii, zależności półproduktów, przebiegi etapów i problemy.
- Partie/zapasy/lokalizacje/ruchy/rezerwacje oraz jawne przypisania wyrobów do zamówień.
- Dostawcy, mapowania ich kodów, zamówienia zakupu, pozycje i alokacje do zapotrzebowań.
- Dokumenty sprzedaży, linie, alokacje zaliczek, zewnętrzne identyfikatory i stan integracji.
- Polecenia offline, ich idempotency key, urządzenie, wersja danych, zależności, wynik serwera i konflikt.
- Inbox/outbox z unikalnymi kluczami idempotencji, stanami, próbami, leasingiem i terminem ponowienia.
- Niezmienny dziennik audytowy i pochodzenie zmian.

Wartości pieniężne przechowujemy jako precyzyjne typy dziesiętne w zadeklarowanej walucie. Nie obliczamy kwot w binarnym `float`. Ilości mają precyzję właściwą dla jednostki i ograniczenia przeciw wartościom niedozwolonym.

Niezmienniki krytyczne dla zapasu i własności egzekwują transakcje i ograniczenia bazy, a nie wyłącznie UI. Zatwierdzone ruchy i dokumenty nie są kasowane; korekta jest kolejnym zdarzeniem z powodem.

**Ważna różnica względem starej bazy:** dokument zakupu może pokrywać zapotrzebowanie wielu zamówień, a zamówienie klienta może mieć kilka zamówień zakupowych/dostaw. Zależność wyraża się przez pozycje, zapotrzebowania i alokacje, nie przez wymuszenie jednego nadrzędnego zamówienia na cały dokument dostawcy.

## 5. Transakcje, zdarzenia i integracje

- Przyjęcie nowej komendy, walidacja reguł, zapis stanu domeny, audyt i utworzenie zadania outbox następują atomowo.
- Wywołanie sieci jest poza transakcją. Worker pobiera zadanie krótką transakcją, wysyła żądanie, sprawdza wynik i zapisuje rezultat.
- `command_id` i klucze zewnętrzne mają unikalność w bazie; powtórzenie zwraca zapisany rezultat zamiast ponownie wykonać skutek.
- Integracje mają stany co najmniej: oczekuje, w toku, potwierdzone, błąd, wynik niepewny, wymaga ręcznego wyjaśnienia.
- Odpowiedź HTTP 200 bez prawidłowej treści biznesowej nie jest sukcesem. Sprawdzamy status API, błędy pozycji i stan po zapisie.
- Ponowienie stosuje backoff, jitter i respektuje `Retry-After`, limity dostawcy oraz ograniczoną liczbę prób.
- Wynik zapisu z timeoutem lub zerwanym połączeniem jest niepewny: najpierw sprawdza się, czy obiekt już powstał. Bez jednoznacznego odczytu operacja wymaga widocznego wyjaśnienia.
- Niedostępność jednego dostawcy nie blokuje lokalnej obsługi innych zamówień.

## 6. Uwierzytelnianie i uprawnienia

- Konta osobiste, role nadawane przez administratora/kierownika i brak współdzielonego „użytkownika stanowiska” jako autora wpisów.
- Backend sprawdza rolę, przypisanie etapu, zakres zamówienia oraz status komendy. Parametr `user_id` pochodzący z przeglądarki nie jest dowodem tożsamości.
- Dostępność uprawnień offline ma ograniczony zakres i czas. Serwer po synchronizacji ponownie sprawdza aktualny dostęp.
- Magazynier i operator widzą minimum potrzebnych danych; ceny/faktury są odrębnie chronione na poziomie API.
- Sekrety API/OAuth nie trafiają do frontendu, repozytorium, logów, plików błędów ani danych PWA.
- HTTPS, bezpieczne cookies, CSRF, limity prób logowania, prywatne pliki z krótkotrwałym dostępem, MFA dla administratorów/biura — szczegóły polityki do doprecyzowania w zadaniu uwierzytelniania.

## 7. Niezawodność, monitoring i kopie

- Monitorujemy API, bazę, worker, kolejki integracji, wiek nierozwiązanych poleceń offline, ostatni import Sellasist, konflikty oraz stan Airtable.
- Biuro widzi treść błędu i kolejną dozwoloną czynność. Operator nie dostaje technicznego stack trace ani fałszywego sukcesu.
- Kopie zapasowe obejmują PostgreSQL i magazyn plików, są odseparowane od konta/hosta produkcyjnego i okresowo odtwarzane testowo.
- Retencja kopii/logów, dopuszczalny czas przerwy (RTO) i maksymalna utrata danych (RPO) są **DO POTWIERDZENIA** przed wyborem planu hostingu.
- Alerty limitu kosztowego oraz błędów dostawców; plan awaryjny dla niedostępnego wFirma i powrotu integracji.
- Aktualizacje i migracje muszą być kompatybilne z PWA wracającym po dłuższym offline. Migracja frontu nie może wyczyścić niezsynchronizowanych komend.

## 8. Testy odbiorowe techniczne

- Testy integracyjne na PostgreSQL obejmują dwóch równoległych pracowników rezerwujących zapas i próbę przypisania wyrobu do cudzego zamówienia.
- Testy poleceń offline: restart przeglądarki, powtórna wysyłka, utrata odpowiedzi po commicie, nieaktualna wersja, brak zależności, wygaśnięcie uprawnień i konflikt.
- Testy API wFirma używają wyłącznie środowiska/kontrahentów testowych, weryfikują odczyt po zapisie i brak zmiany magazynu.
- Testy Sellasist obejmują paginację, nowe oraz zmienione starsze zamówienie, anulowanie/scalenie i nieznany SKU.
- Testy PWA wykonujemy na faktycznie wspieranych tabletach/przeglądarkach Android i Windows; **modele urządzeń do potwierdzenia**.
- Test obciążeniowy dla około 20 jednoczesnych użytkowników oraz skumulowanej synchronizacji po awarii sieci.
- Test odtworzenia bazy i załączników na osobnym środowisku przed startem produkcyjnym.

