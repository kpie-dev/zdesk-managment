# Hosting, wdrożenie i koszty orientacyjne

## 1. Założenia do porównania

- Jedna stolarnia, do 20 jednoczesnych użytkowników.
- Jedna aplikacja, jedna produkcyjna baza PostgreSQL i worker integracji.
- Bez wymagania pełnej redundancji/automatycznego przełączenia w pierwszej wersji.
- Ceny w tabeli są budżetami orientacyjnymi z planowania 8 grudnia 2026 r., netto miesięcznie — nie ofertą, gwarancją ceny ani kalkulacją dla wybranego regionu.
- Wolumen załączników, danych historycznych, ruch internetowy, wymagany czas odtwarzania i retencja backupów są jeszcze nieznane.

## 2. Porównanie wariantów

| Wariant | Wstępny budżet infrastruktury | Profil |
|---|---:|---|
| **A. VPS**: API, worker i PostgreSQL na jednym Linux VPS | **100–250 zł/mies.** | Najniższy koszt; wymaga administrowania systemem i bazą. |
| **B. Aplikacja + zarządzana baza** | **250–600 zł/mies.** | Kompromis: aplikacja na VPS/PaaS, PostgreSQL zarządzany, oddzielne pliki i backup. |
| **C1. AWS Lightsail** | **300–650 zł/mies.** | AWS z prostszymi, stałymi pakietami. |
| **C2. AWS ECS/Fargate + RDS** | **600–1500 zł/mies.** | Więcej kontroli, skalowania i ustawień sieciowych; więcej pozycji rachunku. |
| **D. Azure Container Apps + PostgreSQL Flexible Server** | **350–1000 zł/mies.** | Dobre dopasowanie do Microsoft/Azure; opłaty rozdzielone między usługi. |

Rzeczywista cena zależy od regionu, konfiguracji, VAT, kursu, przestrzeni, transferu, kopii, logów i wybranego poziomu dostępności. Budżety nie obejmują licencji/abonamentów Sellasist, wFirma, Airtable, poczty, kosztów urządzeń, wdrożenia ani pracy programisty/admina.

## 3. Warianty

### A. VPS: tanio i łatwo przenieść

Jeden Linux VPS uruchamia API i workera jako oddzielne kontenery oraz PostgreSQL. Załączniki i dodatkowe kopie powinny leżeć poza głównym serwerem.

**Zalety:** niski rachunek, przejrzysta infrastruktura, można uruchomić ten sam Docker stack u innego dostawcy.
**Wady:** host jest pojedynczym punktem awarii; trzeba aktualizować Linux/PostgreSQL, monitorować dysk, zabezpieczyć dostęp, robić kopie poza hostem i regularnie testować odtwarzanie.

Punkt odniesienia z oficjalnej strony OVHcloud z dnia planowania: VPS-2, 4 vCPU / 8 GB RAM / 75 GB NVMe, od około **30,77 zł netto/mies.** Cena „od” serwera nie obejmuje pełnej usługi aplikacyjnej ani pracy administratora.

### B. Aplikacja i zarządzana baza

API/worker uruchamiają się na VPS lub platformie kontenerowej; PostgreSQL jest osobną usługą zarządzaną. Pliki są w prywatnym object storage. Backup bazy i plików musi mieć osobną, sprawdzoną politykę.

**Zalety:** część administracji PostgreSQL, patchy i backupu przejmuje dostawca; awaria dysku aplikacyjnego nie oznacza utraty bazy.
**Wady:** baza single-node nadal może być punktem niedostępności; backupy i HA zależą od planu, a nie samej etykiety „managed”.

Punkt odniesienia: publiczna tabela DigitalOcean z dnia planowania wskazywała PostgreSQL 2 GB od **30,45 USD/mies.**, osobno przestrzeń bazy. Do tego dochodzą aplikacja, worker, pliki, backup i monitoring.

**Rekomendacja początkowa** przy braku własnego administratora PostgreSQL: wariant B, bez obietnicy pełnego HA. Najpierw potwierdzić backup/odtwarzanie i region UE dostawcy.

### C1. AWS Lightsail

Prosty układ: serwer dla aplikacji i workera, zarządzany PostgreSQL, object storage, snapshoty/kopie. AWS podawał orientacyjnie: Linux 4 GB RAM — **24 USD/mies.**, szyfrowana baza 2 GB — **30 USD/mies.**; razem 54 USD przed dodatkowymi elementami.

**Zalety:** prostsze pakiety niż pełny AWS, przewidywalniejsza cena, możliwość późniejszego pozostania w AWS.
**Wady:** mniej elastyczna sieć i skalowanie niż ECS/RDS; trzeba sprawdzić lokalizację, kopie i migrację przy zmianie architektury.

W planowaniu odrzucono najtańszą nieszyfrowaną opcję managed DB dla danych klientów.

### C2. AWS ECS/Fargate + RDS

API i worker jako kontenery ECS/Fargate, PostgreSQL w RDS, prywatne S3, sekrety w Secrets Manager, monitoring i infrastruktura deklaratywna.

Do rachunku trzeba doliczyć, zależnie od projektu: load balancer, NAT Gateway/wyjście integracji, adresy IP, transfer, logi, kopie oraz HA. Sieć wychodząca/NAT może mieć koszt znaczący przy małym ruchu. Dlatego cena samego kontenera nie jest ceną całej architektury.

**Zalety:** mocne możliwości izolacji, kontroli dostępu i skalowania.
**Wady:** więcej konfiguracji, obsługi i pozycji na rachunku; na ten etap nie ma uzasadnienia dla Kubernetes/EKS ani Aurora.

### D. Azure

Proponowany zestaw: Container Apps, PostgreSQL Flexible Server, prywatny Blob Storage, Key Vault i Azure Monitor. Entra ID może ułatwić SSO, jeżeli firma korzysta już z Microsoft 365/Azure.

Container Apps rozlicza zasoby zależnie od czasu wykorzystania i skali. API może skalować się do zera, ale worker obsługujący kolejki i synchronizację musi nadal wykonywać pracę — jego kosztu nie należy zakładać jako zerowego.

PostgreSQL, kopie, dysk, logi, registry i sieć są oddzielnymi pozycjami. Plan burstable wymaga kontrolowania CPU i kredytów. HA zależy od konfiguracji i dodatkowej ceny.

**Zalety:** integracja z ekosystemem Microsoft i zarządzane usługi.
**Wady:** rozproszony rachunek; monitoring i konfiguracja prywatnej sieci wymagają doświadczenia.

## 4. Koszt utrzymania aplikacji poza hostingiem

Opłaty chmurowe nie obejmują:

- aktualizacji OS, bibliotek, PostgreSQL i certyfikatów;
- monitorowania działających kolejek i awarii integracji;
- reagowania na zmianę Sellasist/wFirma/Airtable;
- testu i wykonywania odtworzenia backupu;
- obsługi incydentów i wsparcia pracowników;
- rozwoju nowych wymagań.

Wcześniejszy roboczy przedział do rozmowy z wykonawcą: **500–2000 zł netto/mies.** za ograniczone utrzymanie, bez gwarantowanego SLA. To nie jest oferta ani pewna cena. Dyżur 24/7, rozwój, większe awarie i SLA wymagają osobnego zakresu.

PWA offline zwiększa przede wszystkim koszt zaprojektowania, przetestowania i utrzymywania synchronizacji — nie wymaga proporcjonalnie droższego serwera.

## 5. Co wybrać

- Wybierz **VPS**, jeśli najważniejszy jest niski rachunek i dostępny jest administrator odpowiedzialny za system, bazę, backup oraz reakcję na awarie.
- Wybierz **aplikację + zarządzaną bazę**, jeśli ważniejsze jest ograniczenie ręcznej administracji PostgreSQL przy umiarkowanym koszcie.
- Wybierz **AWS/Azure**, jeśli firma już ma kompetencje, umowę, dostawcę IT lub wymaganie integracyjne w danej chmurze. Skala 20 osób sama z siebie nie uzasadnia bardziej rozbudowanej platformy.
- Na tym etapie **nie wybrano dostawcy, regionu ani planu**.

Przed decyzją: zmierzyć historyczny wolumen zamówień i plików, ustalić region UE, backup/retencję, RPO/RTO, dostęp dla tabletów i środowisko testowe. Następnie przeliczyć pełną architekturę oficjalnym kalkulatorem dostawcy i sprawdzić odtwarzanie danych.

## 6. Źródła cen i dokumentacji

Sprawdzone przy planowaniu 8 grudnia 2026 r.; ceny mogą się zmienić:

- OVHcloud VPS: https://www.ovhcloud.com/pl/vps/
- Hetzner Cloud: https://www.hetzner.com/cloud/
- DigitalOcean Managed PostgreSQL: https://www.digitalocean.com/pricing/managed-databases
- DigitalOcean App Platform: https://docs.digitalocean.com/products/app-platform/details/pricing/
- AWS Lightsail: https://aws.amazon.com/lightsail/pricing/
- AWS RDS PostgreSQL: https://aws.amazon.com/rds/postgresql/pricing/
- AWS Pricing Calculator: https://calculator.aws/
- Azure Container Apps: https://azure.microsoft.com/en-us/pricing/details/container-apps/
- Azure PostgreSQL Flexible Server: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
- Azure Pricing Calculator: https://azure.microsoft.com/en-us/pricing/calculator/
