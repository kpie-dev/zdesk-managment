# Dokumentacja wymagań i architektury

Dokumentacja opisuje nową aplikację do zarządzania zamówieniami i produkcją w stolarni. Powstała na podstawie ustaleń rozmowy z 8 grudnia 2026 r. oraz przeglądu dokumentacji projektu `zdesk-erp`.

## Spis dokumentów

| Plik | Zakres |
|---|---|
| [01-wymagania-funkcjonalne.md](01-wymagania-funkcjonalne.md) | Proces zamówienia, role, płatności, podmioty publiczne, produkty, magazyn, zakupy, produkcja, kontrola i faktury. |
| [02-architektura-techniczna.md](02-architektura-techniczna.md) | Rekomendowany stos technologiczny, moduły, model danych, bezpieczeństwo, utrzymanie i testy. |
| [03-wymagania-offline-pwa.md](03-wymagania-offline-pwa.md) | Zachowanie PWA bez internetu, kolejka działań, synchronizacja, konflikty i ograniczenia trybu offline. |
| [04-integracje.md](04-integracje.md) | Sellasist, wFirma, Airtable, poczta oraz reguły niezawodności integracji. |
| [05-hosting-i-koszty.md](05-hosting-i-koszty.md) | Porównanie VPS, zarządzanej bazy, AWS i Azure; budżety orientacyjne i koszty utrzymania. |
| [06-wnioski-z-zdesk-erp.md](06-wnioski-z-zdesk-erp.md) | Co wynika ze starego projektu, co zachować, co zmienić i które dane historyczne ponownie zweryfikować. |

## Jak czytać wymagania

- **USTALONE** — wymaganie podane lub potwierdzone przez użytkownika.
- **REKOMENDACJA** — rozwiązanie zaproponowane w planie i zatwierdzone jako kierunek planowania; nie oznacza jeszcze wyboru usługodawcy ani gotowej specyfikacji implementacyjnej.
- **DO POTWIERDZENIA** — decyzja biznesowa, księgowa, integracyjna lub wdrożeniowa, której nie należy zgadywać.
- **ŹRÓDŁO HISTORYCZNE** — ustalenie albo wynik testu ze starego `zdesk-erp`. Wykorzystujemy jako wiedzę i materiał do testów, ale nie zakładamy, że automatycznie obowiązuje w nowej aplikacji.

## Granice obecnego zakresu

- `zdesk-managment` jest nową, samodzielną aplikacją. `zdesk-erp` służy za źródło doświadczeń i wymagań, nie jako baza do kopiowania kodu lub migracji.
- Jedno przedsiębiorstwo, jedna stolarnia, do 20 równoczesnych użytkowników.
- Aplikacja działa w chmurze. PWA ma przyjmować działania offline, ale ich wspólny skutek jest potwierdzany przez serwer po synchronizacji.
- Magazyn, rezerwacje i produkcja są prowadzone w nowej aplikacji. wFirma ma obsługiwać faktury i rozliczenia, a nie być lustrzaną kartoteką magazynową.
- Airtable jest jednokierunkowym odbiorcą danych analitycznych.
- Nie zatwierdzono nazwy dostawcy hostingu ani wszystkich reguł podatkowych i etykiet.

## Zasada rozstrzygania rozbieżności

Ustalenia oznaczone jako **USTALONE** w nowych dokumentach mają pierwszeństwo dla nowej aplikacji przed historycznymi planami `zdesk-erp`. Jeżeli szczegół nie został potwierdzony, oznaczamy go jako otwarty i rozstrzygamy przed implementacją zależnego procesu.

