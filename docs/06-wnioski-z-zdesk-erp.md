# Wnioski ze starego projektu `zdesk-erp`

**Cel:** wykorzystać rozwiązane problemy i ważne wymagania z repozytorium `zdesk-erp`, nie zakładając, że jego technologia lub wszystkie decyzje obowiązują nową aplikację.

## 1. Zakres przeglądu

Przejrzano między innymi:

- `README.md`, `CLAUDE.md`;
- `docs/00-kontekst-i-sposob-pracy.md`, `docs/mapa-procesu.md`;
- `docs/typy-klientow-i-przeplywy.md`, `docs/ustalenia-zakupy-przyjecie-2026-11-19.md`;
- `docs/szkic-bazy-danych-v1.md`, `docs/wfirma-zasady-kluczowe.md`;
- `docs/produkcja-receptury-wiedza-2026-11-21.md`, `docs/backlog-ryzyka.md`;
- `docs/sprzedaz-z-przechowaniem.md`, `docs/wymagania-rejestr-faktur.md`, `docs/pytania-do-ksiegowej.md`;
- `docs/wfirma-kryteria-go-no-go.md`, `docs/decyzje/0027-fs-i-wz-w-wfirma.md`;
- plany/specyfikacje w `docs/superpowers/plans/` i `docs/superpowers/specs/`;
- `integracja/wfirma/README.md` i notatki `research_notes/Niezależność od wFirma/architektura_i_migracja.md`;
- analizy zakupów i faktur użyte w procesie klasyfikacji kartotek.

To jest przegląd dokumentacji istotnej dla nowej aplikacji, nie audyt każdego pliku/kodu ani niezależna weryfikacja konta dostawcy.

## 2. Co warto zachować

### 2.1 Własny system jest bramkarzem

Stare repo jasno rozdzielało ERP jako miejsce reguł i źródeł prawdy od dostawcy zewnętrznego. Zachowujemy tę zasadę:

- stany, rezerwacje, przypisanie wyrobu i role kontroluje nowa aplikacja;
- integracja asynchronicznie wykonuje zatwierdzone skutki zewnętrzne;
- brak odpowiedzi API nie jest sukcesem ani automatyczną zgodą na ponowienie.

### 2.2 Relacje i ślad audytowy

- Dokumenty, ich pozycje, zamówienie i alokacje materiałów muszą być powiązane na poziomie linii, nie tylko całego dokumentu.
- Jedno zamówienie klienta może wymagać wielu zakupów/dostaw; zakup zbiorczy może pokrywać potrzeby kilku zamówień. W nowej aplikacji zachowujemy pochodzenie przez alokacje pozycji.
- Zatwierdzone operacje nie znikają z historii. Korekty, zwolnienie wyrobu z zamówienia i przepięcie do innego są nowymi audytowanymi zdarzeniami.
- Dziennik audytowy powinien zapisać kto, kiedy i dlaczego dokonał zmiany.

### 2.3 Materiały, wersjonowanie i kontrola

- Stary projekt słusznie wymagał constraintów w PostgreSQL oraz testów ograniczeń przed kodem.
- Zachowujemy testy rzeczywistych transakcji dla równoległej rezerwacji, braku materiału, podwójnego kliknięcia i idempotencji.
- Receptura zatwierdzona dla zlecenia musi być stabilna. W nowej aplikacji używamy wersji i snapshotów, nie przymusu nowego SKU tylko po to, aby ominąć ograniczenie magazynu wFirma.
- Brak SKU, niejednoznaczna jednostka, różnica ilości/ceny i niezgodność zakupu blokują dany przepływ z czytelnym zadaniem dla biura.

### 2.4 Doświadczenie z API

README konektora wFirma oraz `wfirma-zasady-kluczowe.md` opisują wartościowe zabezpieczenia:

- sprawdzaj status biznesowy odpowiedzi i błędy każdej pozycji;
- weryfikuj filtr/odczyt, nie ufaj samemu HTTP 200;
- wykonaj readback po zapisie;
- użyj stabilnego znacznika/idempotencji;
- nie ponawiaj zapisu bez sprawdzenia, czy pierwszy request już zadziałał;
- ogranicz tempo, loguj wynik bez sekretów i wystawiaj błąd biuru.

To podejście dotyczy również Sellasist, Airtable i poczty.

## 3. Co nowa aplikacja świadomie zmienia

| Temat w `zdesk-erp` | Nowy kierunek |
|---|---|
| Django + Python + htmx, działa online | React PWA + NestJS + TypeScript, lokalne zapisy offline z synchronizacją. |
| Internet/Wi-Fi wymagane dla pracy tabletu; offline odrzucone | Offline jest wymagany, ale bez serwera lokalnego. Serwer po odzyskaniu sieci zatwierdza działania i rozstrzyga konflikt. |
| wFirma jako odzwierciedlenie zapasów, PZ/WZ/RW/PW/MM wysyłane do wFirma | Nowa aplikacja jest jedynym operacyjnym magazynem i produkcją; wFirma tylko faktury i rozliczenia. |
| Jedno zamówienie jako korzeń dla dokumentów i pozycji | Zachowujemy powiązanie pozycji z zamówieniem, ale zakupy/dostawy mogą łączyć wiele zamówień przez alokacje. |
| Zamówienia i płatności odłożone na później | Import Sellasist, mieszane potwierdzenia płatności i publiczny workflow w zakresie nowej aplikacji. |
| Receptura zmieniona wymaga nowego SKU w wFirma | Wersjonowany BOM/snapshot w aplikacji; SKU można ustalić według tożsamości handlowej i traceability, niezależnie od magazynu wFirma. |
| WZ → FS, FIFO wFirma i szczególne ograniczenia dokumentów | Zachowujemy kontrolę powiązań dokumentów, ale nie przenosimy zależności od stanu/FIFO wFirma. |
| Wybór pracownika „Kim jesteś?” w prototypie i jedno tabletowe konto | Produkcyjna chmura wymaga kont imiennych i autoryzacji każdego polecenia, także offline. |
| Właściciel/biuro może mieć szerokie uprawnienia | Role minimalne per obszar/etap; szerokie uprawnienia jawne i audytowane. |
| Znane magazyny i dokumenty testowe wFirma | Nowy schemat i nowy zestaw danych; nie kopiujemy identyfikatorów dostawcy ani migracji bez osobnej decyzji. |

## 4. Historyczne przebiegi klienta do wykorzystania jako przypadki testowe

`docs/typy-klientow-i-przeplywy.md` dzieli klientów na przykłady:

1. Osoba fizyczna płacąca całość z góry.
2. Firma z płatnością online.
3. Firma z przelewem sprawdzanym przez biuro.
4. Firma z ofertą/pro formą i zaliczką częściową.
5. Stały klient działający na zaufaniu/terminie płatności.
6. JSFP/podmiot publiczny po akceptacji oferty, bez zaliczki.

W nowej aplikacji są to przykłady workflow i testów, nie twarde automatyczne blokady. Użytkownik potwierdził, że decyzję o zwolnieniu do produkcji podejmuje biuro, podmioty publiczne nie wpłacają zaliczek, a źródło płatności miesza potwierdzenia Sellasist i ręczną weryfikację.

## 5. Produkcja i płyty: nie przenosić niedokończonych założeń jako faktów

Stare `docs/produkcja-receptury-wiedza-2026-11-21.md` określało trudny temat jako zaparkowany:

- meble na wymiar mogą wymagać indywidualnej receptury;
- płyty mogą być kupowane jako m² i przyjeżdżać jako nieoznaczone formatki;
- jeden zakup/rozkroj może dotyczyć wielu klientów i produktów na stan;
- koszt odpadu, relacja formatka–zamówienie i wykorzystanie półproduktów wymagają reguł produkcji.

Nowe wymaganie użytkownika rozstrzyga ogólną regułę własności: złożone wyroby tworzymy pod zamówienie i nie przejmujemy ich automatycznie dla innego klienta. Nie rozstrzyga natomiast alokacji surowych płyt, anonimowych formatek, odpadu ani kalkulacji kosztu. Tych szczegółów nie należy „dziedziczyć” z propozycji starego repo; wymagają rozmowy z produkcją i zatwierdzenia procesu.

## 6. wFirma: jak czytać zapisaną wiedzę

### Stabilne wnioski do zachowania

- wFirma ma specyficzne zachowanie API i ograniczenia, których nie wolno pomylić z regułami domeny nowej aplikacji.
- Starsze testy na koncie testowym raportowały m.in. nieskuteczne lub po cichu ignorowane operacje, problemy z `find`, automatyczne skutki magazynowe faktur towarowych i różne zachowanie zaliczek/końcowych.
- W nowej aplikacji faktura to osobny proces od dostępności magazynu. Dokumenty towarowe muszą być sprawdzone, aby wystawienie nie robiło niezamierzonego skutku magazynowego.
- Pro forma przed wpłatą, faktura zaliczkowa i końcowa wymagają testu aktualnego API i uzgodnienia księgowego. Historyczne wyniki są specyfikacją testów, nie gwarancją bieżącej obsługi dostawcy.

### Historyczne ryzyka, które trzeba ponownie sprawdzić

- Dokumentacja/stare ustalenia są sprzeczne co do API faktur zaliczkowych i końcowych: w późniejszych próbach zapisano, że operacje te działają, wcześniej zaś odnotowano brak udokumentowanej obsługi.
- `warehouse_type=simple` był używany w starym systemie jako faktura bez skutku magazynowego. Nowa wersja musi potwierdzić to w bieżącym koncie testowym.
- Limity zapytań/dokumentów, zachowanie OAuth i czas weryfikacji aplikacji mogą się zmienić.
- Jedna seria, daty dokumentów, rozliczenia i dane JSFP wymagają aktualnego zatwierdzenia księgowego.

Nowa aplikacja nie dziedziczy starych zabezpieczeń, które dotyczyły wyłącznie dwóch kopii stanu magazynowego (np. FIFO wFirma, WZ do faktury). Zachowuje natomiast idempotencję, ograniczenia, testy i weryfikację rezultatu.

## 7. Księgowe pytania starego repo a zakres nowej aplikacji

`docs/pytania-do-ksiegowej.md`, `docs/sprzedaz-z-przechowaniem.md` i `docs/wymagania-rejestr-faktur.md` zawierają nadal istotne pytania:

- termin i dokumentowanie otrzymania zaliczki oraz jej rozliczenie;
- faktura zwykła, zaliczkowa, końcowa, korekta i stan KSeF;
- podmioty publiczne: nabywca, odbiorca, płatnik i dokumentacja odbioru;
- zaliczki nierozliczone/rozliczone częściowo, stan na wskazany dzień i eksport dla księgowej;
- wydanie w ratach, faktura przed fizycznym wyjazdem i sprzedaż z przechowaniem;
- korekty okresu zamkniętego, retencja i eksport danych.

Stare propozycje, takie jak „sprzedaż z przechowaniem” z transferem własności, depozyt, data WZ/Faktury lub koszt w okresie, nie są decyzją nowego projektu i muszą być potwierdzone przez księgową oraz umowę z klientem.

## 8. Wolumen, limity i ryzyka historyczne

- W `docs/backlog-ryzyka.md` zapisano około 150 zamówień miesięcznie oraz ryzyko limitu 1000 dokumentów wFirma miesięcznie. To wartości historyczne z 2026 r.; należy potwierdzić aktualny wolumen firmy, plan i limit przed oszacowaniem kosztu fakturowania.
- Stary projekt wskazywał również limity zapytań API i potrzebę throttlingu. Przed wdrożeniem sprawdzić aktualny regulamin i monitoring konsumpcji.
- Ważne historyczne ryzyko: testowa faktura może trafić do prawdziwego KSeF, jeśli środowisko jest źle skonfigurowane. Przed jakimkolwiek testem z fakturą trzeba sprawdzić właściwe środowisko KSeF oraz używać testowych danych.
- Zmiana zakresów OAuth może wymagać zmiany kluczy/weryfikacji. Nie zmieniać zakresów bez zatwierdzonego okna i planu.
- Sekrety nigdy nie zapisują się w tym repo ani w publicznych plikach dokumentacji.

## 9. Materiały do dalszego przeglądu/uzgodnienia

- `docs/wfirma-kryteria-go-no-go.md`: historyczne testy i ograniczenia API.
- `docs/wfirma-zasady-kluczowe.md`: reguły kosztów, danych dokumentu i historii w starym modelu; przydatne, ale część dotyczy synchronizacji magazynu, której nowy projekt nie ma.
- `docs/typy-klientow-i-przeplywy.md`: przykłady bramek i kategorii klientów.
- `docs/produkcja-receptury-wiedza-2026-11-21.md`: tematy receptur, rozkroju i półproduktów wymagające decyzji operacyjnych.
- `docs/ustalenia-zakupy-przyjecie-2026-11-19.md`: aktorzy, zakupy, klasyfikacja koszt/magazyn, jednostki i przyjęcia.
- `docs/sprzedaz-z-przechowaniem.md`: propozycje dla faktury przed wydaniem; nie wdrażać bez akceptacji księgowej.
- `docs/wymagania-rejestr-faktur.md`: filtr/eksport i nierozliczone zaliczki.
- `docs/pytania-do-ksiegowej.md`: otwarte decyzje, których system nie może wymyślić.

