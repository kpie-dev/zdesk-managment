# Wymagania funkcjonalne

**Stan dokumentu:** zebrane wymagania nowej aplikacji; szczegóły otwarte oznaczono jako **DO POTWIERDZENIA**.
**Źródła:** rozmowa z 8 grudnia 2026 r. i dokumentacja projektu `zdesk-erp`, zestawiona w [06-wnioski-z-zdesk-erp.md](06-wnioski-z-zdesk-erp.md).

## 1. Cel i użytkownicy

Aplikacja ma prowadzić zamówienie od importu z Sellasist przez weryfikację, materiały i produkcję aż do kontroli, faktury i gotowości do wydania. Ma być użyteczna dla biura, magazynu, operatorów pięciu stanowisk produkcyjnych, kontroli jakości i kierownika.

**USTALONE:**

- Jeden zakład stolarski, maksymalnie około 20 osób pracujących jednocześnie.
- Wspólny system dla komputera biurowego, tabletów i innych obsługiwanych stanowisk.
- Zamówienia są widoczne na liście po imporcie; brak mapowania produktu, danych lub dokumentów oznacza stan „do wyjaśnienia”, nie pominięcie zamówienia.
- Role stanowiskowe ograniczają dostęp i czynności. Magazynier/operator nie widzi cen ani danych finansowych, jeżeli nie są potrzebne do pracy.
- Działania i ich autorstwo muszą pozostawiać historię audytową.

## 2. Zamówienia i weryfikacja biura

### 2.1 Import i karta zamówienia

- Źródłem zamówień jest Sellasist. Nowa aplikacja ma przechowywać jego zewnętrzny identyfikator oraz czytelny numer zamówienia.
- Lista zamówień umożliwia wyszukiwanie i filtrowanie co najmniej po numerze, kliencie, statusie procesu, statusie płatności, brakach dokumentów, materiałach i produkcji.
- Karta zamówienia pokazuje pozycje, ilości, specyfikację, dokumenty, potwierdzenia płatności, materiały, przypisane zlecenia produkcyjne, problemy oraz historię zmian.
- Zmiana pozycji lub specyfikacji po rozpoczęciu procesu musi być jawnie obsłużona jako zmiana do weryfikacji. Nie może po cichu nadpisywać zatwierdzonej wersji lub snapshotu receptury.
- Anulowanie nie usuwa dokumentów, zużycia materiałów, operacji offline ani historii. Anulowanie w Sellasist, które koliduje z produkcją, rezerwacją lub dokumentem, trafia do obsługi przez pracownika.

### 2.2 Dokumentacja i zgoda na produkcję

- Biuro sprawdza zamówienie i wymagane dokumenty. System musi pokazywać, czego brakuje i kto/ kiedy dokonał sprawdzenia.
- Dopiero po pozytywnej weryfikacji biura zamówienie może zostać skierowane do produkcji.
- **Decyzja o skierowaniu do produkcji należy do biura.** Nie jest automatycznym skutkiem samej wpłaty, osiągnięcia domyślnego procentu płatności ani zmiany statusu w Sellasist.
- Aplikacja zapisuje autora, czas, zatwierdzoną wersję zamówienia i ewentualny komentarz do decyzji.
- Dopuszczenie części zamówienia do produkcji pomimo braków materiałowych wymaga odrębnej, jawnej reguły. Na start bramka dostępności dotyczy całego zatwierdzanego zamówienia.

## 3. Płatności, faktury zaliczkowe i podmioty publiczne

### 3.1 Płatności

- Zamówienie może mieć stan: niepotwierdzona wpłata, brak wpłaty, wpłata częściowa/zaliczka, opłacone, nadpłata, zwrot lub rozbieżność.
- Dla części metod i typów zamówień Sellasist dostarcza automatyczne potwierdzenie płatności. Dla innych przypadków wpłatę sprawdza i zapisuje pracownik biura.
- Ręcznie potwierdzona wpłata zawiera co najmniej kwotę, walutę, datę, autora oraz dostępny numer referencyjny lub dowód.
- Powtórne odczytanie kwoty zbiorczej „opłacono” z integracji nie może tworzyć kolejnej kopii tej samej wpłaty.
- Jedna wpłata widoczna w dwóch źródłach jest uzgadniana, nie sumowana dwukrotnie. Rozbieżność kwoty/statusu ma być widoczna na karcie.
- Status częściowej płatności z Sellasist sam w sobie nie jest wystarczającym dowodem do wystawienia faktury zaliczkowej bez potwierdzonej kwoty i daty.
- Wpłata i rozliczenie zaliczki są różnymi pojęciami. System przechowuje przypisanie kwoty do zamówienia/dokumentu i kwotę pozostałą do rozliczenia.

### 3.2 Pro forma i faktury

- Pro forma jest przygotowywana przed wpłatą, jeżeli zamówienie wymaga wcześniejszej płatności.
- System ma obsługiwać faktury zaliczkowe oraz fakturę końcową po realizacji. Biuro inicjuje lub zatwierdza wystawienie dokumentu.
- Faktura nie może być uznana za wystawioną tylko dlatego, że polecenie wysyłki do wFirma zostało utworzone. Potrzebne jest potwierdzenie dokumentu i odczyt kontrolny.
- Statusy wystawienia dokumentu, status KSeF, płatność, gotowość zamówienia i fizyczne wydanie są odrębnymi informacjami.
- Rejestr faktur powinien umożliwiać wyszukiwanie, filtrowanie, sortowanie i eksport przynajmniej po numerze, numerze zamówienia, kliencie/NIP, rodzaju, kwocie, dacie, statusie płatności, statusie KSeF i stanie synchronizacji. Zaliczki muszą mieć stany: nierozliczona, rozliczona częściowo i rozliczona.
- Eksport rejestru dla księgowości jest wymagany; format i kolumny finalne **DO POTWIERDZENIA** z księgowością.
- Szczegółowe reguły momentu wystawienia, dat sprzedaży, zaliczek, korekt i rozliczenia końcowego muszą być potwierdzone przez księgową. Wymagania aplikacyjne nie zastępują interpretacji księgowej.

### 3.3 Podmioty publiczne

- **USTALONE:** podmioty publiczne nie wpłacają zaliczek i powinny mieć odrębny workflow.
- System sugeruje, że klient może być podmiotem publicznym, korzystając z potwierdzonej kartoteki i danych zamówienia. Sugestia nie zatwierdza klasyfikacji automatycznie.
- Biuro potwierdza lub poprawia typ klienta i zatwierdza właściwy przebieg bez zaliczki.
- Przepływ powinien dopuszczać akceptację oferty/zamówienia, produkcję bez oczekiwania na zaliczkę, fakturę z uzgodnionym terminem płatności i późniejsze rozliczenie.
- Kartoteka może rozdzielać nabywcę, odbiorcę, płatnika oraz jednostkę nadrzędną/podrzędną. Wymagane pola faktury zależą od typu kontrahenta i muszą być potwierdzone przez księgowość oraz możliwości API wFirma.
- Nie zakładamy, że każdy klient publiczny ma identyczny tryb prawny lub te same dane do faktury.

## 4. Produkty, receptury i konfiguracja

- Produkt magazynowy jest prosty albo złożony:
  - **prosty** nie składa się w aplikacji z innych produktów (np. nóżka);
  - **złożony** składa się z produktów prostych lub innych złożonych (np. kontenerek, biurko z blatem, stelażem i kontenerkiem).
- Typ prosty/złożony jest niezależny od klasyfikacji materiał/produkt gotowy/usługa/pozycja kosztowa.
- Produkt złożony może mieć wielopoziomową listę składników (BOM/recepturę) z ilością i jednostką. Nie może zawierać cyklicznej zależności.
- Stała receptura produktu katalogowego jest wersjonowana. Indywidualna receptura produktu na wymiar jest tworzona przez człowieka dla zamówienia.
- Przy uruchomieniu produkcji utrwala się wersję specyfikacji i składników. Aktualizacja katalogu później nie zmienia rozpoczętych zleceń.
- Zmiana zatwierdzonej receptury nie może po cichu zmienić wcześniejszego zlecenia. Sposób numerowania wersji/SKU w nowej aplikacji nie musi powtarzać ograniczenia starej integracji wFirma.
- Jednostki materiałów, przeliczniki, naddatki i dopuszczalne ilości muszą być jawne. Obliczenia pieniężne nie mogą używać zmiennoprzecinkowego `float`.
- Konfigurator parametryczny i automatyczne wyliczanie receptury z wymiarów nie są wymagane w pierwszej wersji; receptury przygotowuje człowiek.

## 5. Materiały, zapas i przypisanie produktów

- Przed rozpoczęciem produkcji aplikacja rozwija zatwierdzoną recepturę i sprawdza wymagane składniki.
- Dostępny zapas to potwierdzone ilości nadające się do użycia, pomniejszone o aktywne rezerwacje i ilości już zużyte. Zapas zamówiony, w drodze, uszkodzony lub w kwarantannie nie jest materiałem dostępnym.
- Rezerwacja materiału jest czymś innym niż fizyczne zużycie. Zużycie jest odrębnym ruchem przypisanym do zlecenia produkcyjnego.
- Rezerwacja wielu pozycji i aktualizacja dostępności wymagają atomowej operacji; równoległe zamówienia nie mogą przydzielić tej samej sztuki/zapasowej ilości dwa razy.
- Historia przyjęć, zużyć, przesunięć, odpadów, wydań i korekt jest zachowywana. Błędne zdarzenie koryguje się nowym wpisem, a nie usunięciem zatwierdzonego zdarzenia.
- **USTALONE — brak automatycznego przejmowania wyrobów między zamówieniami:** złożony produkt wytwarza się domyślnie dla konkretnego zamówienia. Odkładanie go do fizycznego magazynu nie czyni go automatycznie dostępnym dla innego zamówienia.
- Jeśli klient zrezygnuje, kierownik sprawdza gotowy produkt, jawnie zwalnia przypisanie, a następnie jawnie i osobno przypisuje produkt do innego zamówienia. Obie czynności mają autora, czas i przyczynę.
- Gotowa część zamówienia A nie może automatycznie zasilić zamówienia B tylko dlatego, że inne pozycje A wciąż są w produkcji.
- Zależności między komponentem złożonym i produktem nadrzędnym są jawne. Półprodukt musi być wykonany i przyjęty przed etapem, który go zużywa.

**DO POTWIERDZENIA:** dokładne nazwy magazynów/lokalizacji, reguły wad/odpadów, moment księgowania kosztu pracy i materiału oraz ewentualne częściowe rezerwacje. Historyczne nazwy magazynów (m.in. płyty, okleiny, stelaże, akcesoria) są przykładowym punktem wyjścia.

## 6. Zakupy i dostawcy

- Kartoteka dostawcy zawiera dane kontaktowe i e-mail dla zamówień. Materiał może mieć więcej niż jednego dostawcę, inny indeks zewnętrzny, opakowanie, jednostkę, minimalne zamówienie i czas dostawy.
- Brak materiału z zatwierdzonego zapotrzebowania tworzy widoczną propozycję zamówienia zakupu, powiązaną z zapotrzebowaniem i zamówieniami klientów.
- System może grupować materiały do jednego szkicu zamówienia dla dostawcy, zachowując alokacje ilości do poszczególnych zleceń.
- **USTALONE:** aplikacja przygotowuje zamówienie materiałów; biuro przed wysyłką sprawdza i zatwierdza konkretnego odbiorcę, ilości oraz treść e-maila.
- Wysłanie e-maila nie oznacza, że dostawca przyjął zamówienie. Przyjęcie zamówienia przez dostawcę i fizyczna dostawa mają osobne statusy.
- Ponowne przeliczenie braków nie może wysłać duplikatu zamówienia. Przy wysyłce z niepewnym wynikiem aplikacja sprawdza, czy poprzednia operacja się powiodła, lub zwraca sprawę do biura.
- Przyjęcie dostawy potwierdza wyłącznie faktycznie odebraną i rozpoznaną ilość. Dostawa częściowa nie może być oznaczona jako pełna.
- Usługi i pozycje kosztowe otrzymane razem z materiałami mogą być widoczne przy zakupie, ale sposób księgowania i przypisania kosztu do produktu wymaga zatwierdzenia księgowego.

## 7. Produkcja, role stanowisk i kontrola

- Produkcja składa się z pięciu następujących po sobie etapów. Nazwy etapów są konfigurowalne i **DO POTWIERDZENIA**.
- Każdy etap ma przypisaną rolę. Pracownik widzi kolejkę właściwą dla swojego stanowiska, może wybrać lub zeskanować właściwe zlecenie, rozpocząć/zakończyć dozwoloną pracę, wprowadzić ilość i zgłosić problem.
- Etapów nie wolno w standardowym przebiegu pomijać. Awaryjne odblokowanie lub poprawka muszą być osobną, uprawnioną i audytowaną czynnością.
- Pozycje lub partie w jednym zamówieniu mogą być na różnych etapach. Zamówienie nadrzędne pokazuje postęp całości.
- Zadanie etapu wiąże się z konkretną pozycją/partią. Zeskanowanie numeru zamówienia z wieloma zleceniami wymaga wyboru właściwego zadania.
- Zgłoszenie problemu może mieć typ, opis, zdjęcie, odpowiedzialną rolę/osobę i status rozwiązania. Problem zatrzymuje właściwy zakres procesu i pozostaje w historii.
- Poprawka nie usuwa poprzedniej próby. Nowa próba jest osobnym zdarzeniem/zadaniem.
- Po wykonaniu wymaganych ilości następuje kontrola końcowa. Negatywna kontrola blokuje gotowość do pakowania/wydania i tworzy problem lub poprawkę.
- Rozmiar, wygląd i rodzaj etykiety, drukarka, format kodu i ewentualna etykieta przewoźnika **nie są teraz wymaganiem rozstrzygniętym**. System powinien pozostawić miejsce na obsługę paczek i zadanie wydruku.
- Oznaczenie QR/kreskowe jest identyfikatorem, nie uprawnieniem. Każdą akcję i tak weryfikuje backend.

## 8. Statusy oraz gotowość

Statusy procesu, płatności, dokumentów, materiałów, produkcji, fakturowania i synchronizacji są odrębnymi osiami. Nie wolno używać pojedynczego statusu, który myli np. „gotowe do wydania”, „wystawiono fakturę” i „opłacono”.

Minimalny zakres informacji do wyświetlenia:

- obsługa zamówienia: nowe/do weryfikacji/zatwierdzone/w realizacji/gotowe/wydane/anulowane;
- płatność: niepotwierdzona/nieopłacone/częściowo/opłacone/nadpłata/zwrot/rozbieżność;
- dokumentacja: braki/do sprawdzenia/zatwierdzona;
- materiały: nierozliczone/brakujące/zarezerwowane/wydane do produkcji;
- produkcja: etap, ilość, blokada, kontrola/poprawka/zakończone;
- fakturowanie: do przygotowania/w kolejce/wystawione/błąd lub wynik niepewny;
- PWA offline: zapisane lokalnie/oczekujące/przyjęte/konflikt/odrzucone.

„Gotowe” wylicza się z wymaganych ilości i pozycji, a nie z pojedynczego kliknięcia. Gotowość do wydania, fizyczne wydanie, wystawienie faktury i opłacenie są różnymi zdarzeniami.

## 9. Przykładowe przepływy klientów ze starego projektu

`zdesk-erp/docs/typy-klientow-i-przeplywy.md` opisuje historyczne scenariusze:

- osoba fizyczna z płatnością z góry;
- firma z płatnością online lub przelewem;
- firma z pro formą i zaliczką;
- zamówienie po zaakceptowaniu oferty;
- stały klient z terminem płatności;
- jednostka publiczna z akceptacją oferty i bez zaliczki.

Są to użyteczne **szablony do uzgodnienia**, a nie ostateczna tabela automatycznych blokad nowej aplikacji. Ustalona reguła nadrzędna brzmi: biuro podejmuje decyzję o produkcji, a podmioty publiczne mają osobny przebieg bez zaliczki.
