# Wymagania offline dla PWA

**USTALONE:** aplikacja działa w chmurze, ale po utracie internetu ma pozwolić użytkownikowi pracować na PWA i lokalnie zapisać działania. Nie ma lokalnego serwera w zakładzie. Pełny efekt wspólny widoczny dla wszystkich stanowisk następuje po synchronizacji z serwerem.

## 1. Co pracownik zobaczy

- PWA musi uruchamiać się bez sieci, jeśli została wcześniej załadowana i urządzenie ma lokalny pakiet aplikacji.
- Widoczne dane są kopią pobraną podczas wcześniejszego połączenia, nie aktualnym stanem całej firmy.
- Akcja offline najpierw zapisuje się trwale w lokalnej bazie przeglądarki (IndexedDB). Tylko wtedy UI może pokazać **„zapisano na tym urządzeniu — oczekuje na synchronizację”**.
- Ekran stale pokazuje stan sieci, wiek danych, liczbę komend oczekujących, konflikty oraz to, czy zmiana została przyjęta przez serwer.
- „Zapisano lokalnie” nigdy nie oznacza „zatwierdzono dla firmy”, „zarezerwowano globalnie”, „faktura wystawiona” ani „e-mail wysłany”.
- Pracownik może zapisywać działania dostępne w pobranych zleceniach, dla których jego urządzenie ma przyznany zakres dostępu.
- Zamówienia i dane, których urządzenie wcześniej nie pobrało, nie stają się dostępne tylko dlatego, że wpisze się ich numer offline.

## 2. Lokalne dane i kolejka komend

PWA przechowuje dane w IndexedDB. Cache plików/service workera służy uruchomieniu i statycznym zasobom; sam cache HTTP nie jest kolejką biznesową.

Każda komenda ma co najmniej:

- UUID `command_id` (idempotencja);
- nazwę działania i wersję schematu;
- ID zamówienia, pozycji, zlecenia/partii lub ruchu;
- ID urządzenia, lokalną sekwencję i zależności od wcześniejszych komend;
- wersję obiektu, na której pracownik działał;
- dane akcji oraz czas lokalny jako informację pomocniczą.

Tożsamość i uprawnienia potwierdza serwerowa sesja/przydzielony dostęp. Nie wolno uznać arbitralnego `user_id` z treści żądania za autora operacji. Po synchronizacji serwer zapisuje osobno swój czas przyjęcia.

## 3. Przebieg synchronizacji

1. Przy łączności urządzenie pobiera dozwolone zamówienia, przydzielone zlecenia, specyfikacje/receptury i inne potrzebne dane.
2. Pracownik wykonuje akcję offline; najpierw zapis lokalny, potem aktualizacja lokalnego widoku jako „oczekującego”.
3. Klient wysyła oczekujące komendy przy odzyskaniu połączenia, uruchomieniu aplikacji i na żądanie użytkownika.
4. Serwer sprawdza aktualną tożsamość, uprawnienia, zależności, wersję danych i wszystkie reguły domenowe.
5. Jeśli operacja może zostać przyjęta, serwer zapisuje skutek, audyt i ewentualne zadanie integracji w jednej transakcji.
6. Komenda otrzymuje trwały wynik: przyjęta, już wcześniej przyjęta, oczekuje na zależność, konflikt albo odrzucona z powodem.
7. PWA pobiera zatwierdzone zmiany z serwera i aktualizuje lokalną projekcję.

W utracie odpowiedzi po zapisaniu operacji klient może wysłać ponownie tę samą komendę. Unikalny UUID powoduje zwrot poprzedniego wyniku, a nie drugi skutek.

Kolejność czasowa urządzeń nie jest autorytatywna. Komenda, która zależy od poprzednika, czeka na niego; nie wykonuje się po cichu, gdy poprzednik został odrzucony. Konflikt jednej komendy nie powinien blokować synchronizacji niezależnych zamówień.

## 4. Konflikty magazynu i fizycznych działań

- Dwa urządzenia mogą offline wykorzystać/odłożyć ten sam zapas. Bez lokalnego serwera aplikacja nie może zapobiec temu konfliktowi, jeśli urządzenia nie komunikują się z chmurą.
- Serwer nie stosuje strategii „ostatni zapis wygrywa” dla ilości, zużycia, własności produktu ani etapów produkcji.
- Gdy dwa polecenia roszczą sobie te same zasoby, serwer zatwierdza tylko zgodny zakres, a resztę pozostawia jako konflikt do rozstrzygnięcia przez kierownika.
- Rezerwacja offline jest lokalnym zamiarem, nie globalną rezerwacją widoczną dla innych urządzeń.
- Jeśli pracownik już fizycznie wykonał operację, której serwer nie może zaakceptować, aplikacja zachowuje lokalny ślad i kieruje go do wyjaśnienia/korekty. Nie udaje, że fizyczne działanie można cofnąć.
- Przydzielenie zadań i wcześniejsze pobranie przydzielonego zapasu ograniczają ryzyko, lecz nie gwarantują braku konfliktu.

## 5. Operacje, których nie wolno potwierdzić lokalnie jako wykonanych

- Wystawienie dokumentu w wFirma, numer faktury i status KSeF.
- Wysłanie wiadomości do dostawcy lub potwierdzenie, że dostawca ją otrzymał/przyjął.
- Zewnętrzny eksport do Airtable albo Sellasist.
- Wspólna rezerwacja materiału, końcowa zgoda na dostępność dla wszystkich stanowisk i potwierdzenie fakturowania.
- Pobranie nowego zamówienia, nieznanych danych lub plików, których nie ma lokalnie.

Można offline utworzyć polecenie „wystaw dokument” albo „wyślij zatwierdzony e-mail”, lecz pozostaje ono zamiarem do przyjęcia przez serwer. Worker wykona zewnętrzny skutek dopiero po synchronizacji i walidacji.

## 6. Ograniczenia przeglądarki i zabezpieczenia

- IndexedDB nie jest backupem: użytkownik, system operacyjny lub przeglądarka mogą wyczyścić dane. Aplikacja prosi o persistent storage, monitoruje miejsce i blokuje fałszywe potwierdzenie, jeżeli zapis się nie uda.
- Service worker służy do obsługi offline, ale obsługa Background Sync różni się między przeglądarkami. Synchronizacja musi działać także przez ponowienie przy otwarciu aplikacji i przycisk ręczny.
- Migracja lokalnej bazy, wylogowanie i aktualizacja PWA nie mogą po cichu skasować oczekujących komend. Wylogowanie z niesynchronizowaną kolejką wymaga wyraźnego komunikatu i kontrolowanej procedury.
- Dane klienta, ceny oraz załączniki pobieramy tylko wtedy, gdy są potrzebne i uprawnione. Współdzielony tablet nie może ujawniać danych poprzedniego pracownika.
- Dostęp offline ma ograniczony zakres/czas. Odebranie uprawnienia w chmurze nie dociera do urządzenia odłączonego od sieci natychmiast; to ograniczenie musi być zaakceptowane i ujęte w polityce bezpieczeństwa.
- Starsze urządzenie może wrócić po aktualizacji aplikacji. API musi obsługiwać wersje komend albo bezpiecznie odrzucić starą komendę z czytelnym powodem, bez utraty jej lokalnego śladu.

## 7. Wymagane scenariusze testowe

1. Utrata internetu, zapis etapu/problemu, zamknięcie i ponowne uruchomienie PWA — komenda jest nadal w kolejce.
2. Pełna baza lokalna lub błąd zapisu — PWA nie zgłasza sukcesu i pokazuje konkretną instrukcję.
3. Serwer przyjął polecenie, ale odpowiedź zaginęła — ponowienie tej samej komendy nie dubluje skutku.
4. Drugie urządzenie wykorzystało zapas w trakcie offline — konflikt jest jawny, zatwierdzony stan nie jest nadpisany.
5. Dwa polecenia zależne dochodzą w odwrotnej kolejności — drugie czeka.
6. Jedno zamówienie jest w konflikcie, a niezależne komendy z innych zamówień synchronizują się normalnie.
7. Rola użytkownika została zmieniona/odebrana w chmurze przed synchronizacją — serwer odrzuca lub wstrzymuje operację; PWA zachowuje jej ślad.
8. Aktualizacja service workera i schematu IndexedDB nie gubi kolejki.
9. Utrata urządzenia przed powrotem internetu — ryzyko utraty działań jest jasno opisane; urządzenie/backup nie jest mylnie przedstawiany jako zsynchronizowany.
10. Skumulowana synchronizacja wielu tabletów nie przeciąża API i poprawnie obsługuje limity integracji.

