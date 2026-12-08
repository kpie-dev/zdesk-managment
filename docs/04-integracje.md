# Integracje z Sellasist, wFirma, Airtable i pocztą

## 1. Zasady wspólne

- Nowa aplikacja jest źródłem prawdy dla receptur, rezerwacji, stanów, ruchów produkcyjnych i przypisania wyrobów do zamówień.
- Sellasist dostarcza zamówienia i dla uzgodnionych typów płatności potwierdzenia. Biuro ręcznie potwierdza pozostałe.
- wFirma obsługuje fakturowanie i rozliczenia; nie prowadzi kopii stanów i dokumentów magazynowych nowej aplikacji.
- Airtable dostaje wybrane dane analityczne; nie może modyfikować procesów operacyjnych.
- Poczta wysyła zatwierdzone przez biuro zamówienia materiałów; odpowiedź dostawcy nie jest automatycznym potwierdzeniem przyjęcia.
- Wszystkie integracje działają asynchronicznie przez outbox/workera. Awaria zewnętrznego API nie może zgubić zaakceptowanego zdarzenia domenowego.
- Sekrety, tokeny OAuth i klucze API są wyłącznie po stronie serwera, poza repozytorium i PWA.
- Zapis z timeoutem/5xx ma wynik niepewny; najpierw odczyt/uzgodnienie, nigdy ślepe ponowienie.
- Przed zapisem sprawdzamy kontrakt/limity; po zapisie odczytujemy obiekt i porównujemy rezultat z zamierzeniem.

## 2. Sellasist

### 2.1 Zakres i uwierzytelnianie

- Odczyt zamówień z Sellasist i mapowanie po stabilnym wewnętrznym ID Sellasist oraz ID/numerze zamówienia w sklepie.
- Klucz API przechowuje wyłącznie backend/worker. Interfejs przeglądarki nie łączy się bezpośrednio z Sellasist.
- Nowe zamówienia importujemy z paginacją. Zmiany starszych zamówień, statusy, anulowania i scalenia wymagają osobnego wykrywania i obsługi.
- Nie używamy samego rosnącego ID zamówienia jako jedynego mechanizmu synchronizacji, bo nie wykryje późniejszej edycji starszego zamówienia.

### 2.2 Wstępnie potwierdzony kontrakt publicznego API

Publiczna specyfikacja widoczna w dniu przeglądu dokumentacji opisuje m.in.:

- `GET /orders` z paginacją oraz filtrami m.in. `from_id`, `paid` i `payment_status`;
- `GET /orders/{order_id}` dla szczegółów;
- `GET /orders_logs` z operacjami m.in. utworzenia/edycji/statusu/usunięcia/scalenia zamówienia;
- `POST /orders_search` (opisany limitem do 100);
- pola płatności, w tym kwotę `paid` i statusy `paid`, `unpaid`, `excess`, `partial`, `returned`.

To jest dokumentacja dostawcy, nie gwarancja dostępności konkretnego pola/zdarzenia na firmowym koncie. Kontrakt, limity, zakres danych oraz wykrywanie zmian trzeba sprawdzić w środowisku testowym.

### 2.3 Synchronizacja i płatności

- Import jest idempotentny po ID Sellasist. Zmiana zamówienia tworzy nową wersję/obserwację do weryfikacji, jeśli wpływa na zatwierdzony proces.
- Proponowany mechanizm aktualizacji: sprawdzanie dostępnych logów/ostatnich zmian, ponowny odczyt konkretnego zamówienia, deduplikacja oraz okresowe uzgodnienie aktywnych zamówień. Webhook jest opcjonalnym przyspieszeniem po weryfikacji.
- Nieznany symbol/SKU, brak kontrahenta albo niezgodność cen/ilości jest widoczna dla biura i blokuje zwolnienie odpowiedniej części.
- Potwierdzenie kwoty `paid` traktujemy jako obserwację źródłową, nie niezależną wpłatę przy każdym imporcie.
- Polityka przypisuje metodę/typ zamówienia do źródła `SELLASIST` albo `MANUAL_REVIEW`. Nieznany przypadek domyślnie nie jest automatycznie uznany za opłacony.
- Kwota zwrotu/status `returned` nie jest zwykłą nową wpłatą. Wymaga odrębnej reprezentacji i uzgodnienia.

### 2.4 Dane wysyłane do Sellasist

W starszych ustaleniach pojawia się pomysł odsyłania do Sellasist numeru wystawionej faktury oraz wybranych statusów. Zakres pól, uprawnień, możliwość zapisu i ryzyko równoległego wystawienia faktury wymagają potwierdzenia. Nie zmieniamy Sellasist, jeśli nie ma zatwierdzonej reguły synchronizacji i bezpiecznego scenariusza ponowień.

## 3. wFirma

### 3.1 Zakres nowej aplikacji

- Tworzenie/obsługa dokumentów sprzedaży: pro forma, zaliczkowa i zwykła/końcowa zgodnie z uzgodnioną księgowo ścieżką.
- Odczyt numeru dokumentu, kwot, waluty, danych klienta i — jeśli API udostępnia — statusu KSeF/UPO oraz powiązań rozliczenia.
- Podgląd nierozliczonych i częściowo rozliczonych zaliczek; rejestr i eksport dla księgowości.
- Integracja wyłącznie przez adapter workera; nie z widoku użytkownika i nie bezpośrednio z przeglądarki.
- Nie tworzymy wFirma dokumentów PZ, WZ, RW, PW ani MM jako lustrzanej księgi magazynowej nowej aplikacji. Zapas nowej aplikacji nie jest synchronizowany do kartotek magazynowych wFirma.
- Jeżeli dokument ma zawierać towar, trzeba w testach potwierdzić brak ubocznego skutku magazynowego. W starej dokumentacji `warehouse_type=simple` było używane jako wariant bez efektu magazynowego; zachowania tego nie zakładamy bez nowego testu.

### 3.2 Uwierzytelnianie i konfiguracja

- Dokumentacja API wFirma opisuje OAuth 2.0 oraz `company_id`; użycie niewłaściwej firmy może kierować zapytanie do złego kontekstu.
- Secret, tokeny i wskazanie firmy trzymane są w secret managerze albo chronionej konfiguracji serwera. Konto testowe i produkcyjne mają oddzielne konfiguracje.
- Uprawnienia OAuth ograniczamy do potrzebnych odczytów i zapisów. Zmiana zakresów aplikacji może wymagać nowej konfiguracji/ponownej weryfikacji — sprawdzić z dostawcą przed startem.
- Żaden sekret testowy ani produkcyjny nie trafia do .md, przykładowych konfiguracji, testów ani logów.

### 3.3 Wystawianie dokumentu niezawodnie

1. Biuro przygotowuje i zatwierdza dane dokumentu.
2. Backend zapisuje dokument lokalny wraz z zadaniem outbox i stabilnym kluczem idempotencji.
3. Worker wysyła żądanie w granicach limitów i interpretuje status ogólny oraz błędy poszczególnych linii.
4. Worker odczytuje dokument i porównuje wynik (kontrahent, pozycje, kwoty netto/VAT/brutto, waluta, daty, rodzaj i status) z zatwierdzonymi danymi.
5. Dopiero zgodny wynik ustawia lokalny status „potwierdzone w wFirma” i zapisuje zewnętrzny identyfikator/numer.
6. Brak odpowiedzi wymaga wyszukania dokumentu po stabilnym identyfikatorze/tagu albo uzgodnienia przez biuro; nie tworzymy nowego dokumentu w ciemno.

Numer wFirma i status KSeF są oddzielne. „Zadanie w kolejce” nie jest „fakturą wystawioną”, a „faktura wystawiona” nie jest automatycznie „odebrana przez KSeF”.

### 3.4 Dane historyczne wymagające testu

Projekt `zdesk-erp` zawiera starsze, rzeczywiste próby na koncie testowym: tworzenie pro formy i zaliczkowej/końcowej, odczyt płatności, wyszukiwanie dokumentu po znaczniku, sprawdzanie `status.code`, błędów pozycji i odczyt kontrolny. Zapisuje także, że API potrafiło zwracać odpowiedzi sukcesopodobne mimo pominiętego filtra lub niespełnionej operacji.

Notatki o obsłudze zaliczek/końcowych w wFirma są wewnętrznie sprzeczne: część mówi, że API ich nie udostępnia, a późniejsze próby raportują działające wywołania. Nowy adapter ma odtworzyć krytyczne przypadki na koncie testowym i w aktualnym kontrakcie API. Do tego czasu te przypadki są **DO POTWIERDZENIA**, nie pewnym zakresem dostawcy.

Nie przenosimy do nowego systemu dawnej bariery FIFO wFirma, numeracji WZ/WZ–FS i lustrzanych stanów. Nie używamy zewnętrznej rezerwacji wFirma jako blokady naszego zapasu.

## 4. Airtable

- Kierunek: nowa aplikacja → Airtable; Airtable nie jest wejściem do zmiany stanów lub statusów produkcji.
- Eksport obejmuje zatwierdzone dane i wybrane metryki analityczne, nie niezsynchronizowane działania offline.
- Identyfikator ERP jest stabilnym kluczem `upsert`. Powtórzenie eksportu aktualizuje ten sam rekord, nie tworzy duplikatu.
- Proponowane zestawienia: zamówienia, pozycje, czas przejścia etapów, blokady materiałowe, zakupy/dostawy, zużycie i problemy jakości. Dokładne tabele/pola i miary są **DO POTWIERDZENIA**.
- Minimalizujemy dane osobowe: Airtable nie potrzebuje adresu dostawy, telefonu, danych do faktury ani zdjęć klienta, jeśli analiza nie wymaga tych danych.
- Exporter ma trwałą kolejkę, backoff, status ostatniej udanej synchronizacji i możliwość odbudowy projekcji.
- Dokumentacja limitów Airtable przywołana podczas planowania: 5 żądań/s na bazę, dodatkowy limit tokenu/użytkownika oraz miesięczne limity zależne od planu; 429 wymaga odczekania (wskazówka źródła: do 30 sekund). API wspiera paczki do 10 rekordów. Limity i plan trzeba potwierdzić przy konfiguracji.
- Niedostępność Airtable nie blokuje zamówień ani produkcji.

## 5. Poczta do dostawców

- Źródłem e-maila i odbiorcy jest kartoteka dostawcy; nie wysyłamy do nowego lub niezweryfikowanego adresu bez akceptacji biura.
- Biuro zatwierdza treść, dostawcę, ilości i wersję szkicu przed wysłaniem.
- Worker wysyła zatwierdzoną wersję i zapisuje nadawcę, odbiorcę, czas oraz status dostarczenia/odpowiedź providera.
- Status „przyjęte przez SMTP/provider” nie oznacza przyjęcia zamówienia przez dostawcę.
- Wysyłka po niepewnym błędzie nie powinna bezwarunkowo tworzyć kolejnego e-maila; przypadek trafia do widocznego uzgodnienia.
- Odpowiedź dostawcy, potwierdzone ceny, terminy i późniejszy dokument zakupu mogą wymagać ręcznego odnotowania w pierwszej wersji.

## 6. Kolejki, limity i obsługa błędów

- Osobne limity, backoff i obserwowalność dla Sellasist, wFirma, Airtable i poczty.
- Zadania zachowują kolejność tylko tam, gdzie jest ona wymagana przez proces. Błąd jednego dokumentu nie powinien blokować całej integracji.
- Nie wykonujemy nieskończonych ponowień. Błędy trwałe trafiają do biura/kierownika wraz z komunikatem, błędy przejściowe mają termin kolejnej próby.
- Limity wFirma zapisane w starej dokumentacji (w tym limit dokumentów API i limit żądań) mają charakter historyczny. Przed produkcyjnym wdrożeniem wymagają potwierdzenia w aktualnej umowie i planie.
- Widok integracji ma pokazywać stan zadania, dostawcę, ostatni wynik, czas następnej próby i bezpieczną czynność naprawczą; bez ujawniania tokenu lub pełnych danych uwierzytelniających.

