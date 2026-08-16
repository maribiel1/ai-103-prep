# Infrastruktura Azure, deployment i CI/CD

> Domena 1 · 25–30% · Tydzień 2 · [notatki własne →](../02-infrastruktura-deployment.md)
> Stan: 16.08.2026

Punkty ze skills measured:

- Design Azure infrastructure for AI apps and agent-based solutions
- Choose appropriate deployment options
- Configure model and agent deployments
- Integrate Foundry projects with CI/CD pipelines

---

## 1. Model zasobów: resource, project, hub

### Aktualny model

```
Foundry Resource            ← Microsoft.CognitiveServices/accounts (kind: AIServices)
  │                           granica governance: RBAC, sieć, deploymenty modeli, connections
  ├─ Project 1              ← Microsoft.CognitiveServices/accounts/projects
  └─ Project 2                granica pracy: pliki, agenci, ewaluacje

Connected resources         ← osobne granice governance
  Storage · Key Vault · Azure AI Search · Cosmos DB
```

**Foundry resource** — jeden zasób Azure, „unified management grouping" dla agentów, modeli
i narzędzi. Wspólny RBAC, sieć, polityki, tracing, monitoring, evaluations.

**Foundry project** — subresource wewnątrz zasobu. Wiele projektów może współdzielić jeden
zasób (izolacja zespołowa przy wspólnym dostępie do modeli).

### Default project — nieoczywisty haczyk

**Pierwszy projekt** utworzony w zasobie staje się **default project** i ma rozszerzone
możliwości niedostępne w pozostałych projektach:

- OpenAI Batch
- fine-tuning
- stored completions
- Speech fine-tuning

Po usunięciu default project rolę tę przejmuje kolejny utworzony projekt.

To jest bardzo dobry materiał na pytanie typu „fine-tuning nie działa w projekcie X, dlaczego".

### Co się zmieniło względem modelu classic

| Aspekt | Classic | Obecny |
|---|---|---|
| Model zasobów | Hub + Azure OpenAI + Azure AI Services (wiele zasobów) | jeden Foundry resource + projekty |
| Portal | Foundry (classic) | Foundry (ai.azure.com) |
| API agentów | Assistants API | **Responses API** |
| SDK | wiele pakietów, 5+ endpointów | zunifikowany `azure-ai-projects` 2.x, jeden endpoint projektu |

Hub-based projects są dostępne **wyłącznie** w portalu classic. Nowe inwestycje idą w model
resource + project. Istnieje udokumentowana ścieżka migracji.

**Źródła:**
[what-is-foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) (akt. 20.07.2026) ·
[architecture](https://learn.microsoft.com/en-us/azure/foundry/concepts/architecture) (akt. 16.04.2026) ·
[create-projects](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects) ·
[migrate-project](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/migrate-project)

## 2. Architektura — jakie zasoby towarzyszące

Kluczowe rozróżnienie: **Basic setup** vs **Standard setup** dla Foundry Agent Service.

| Zasób | Basic setup | Standard setup (BYO) | Do czego |
|---|---|---|---|
| Azure Cosmos DB for NoSQL | zarządzany przez Microsoft | **wymagany, Twój** | wątki (threads), wiadomości, historia, metadane agenta |
| Azure Storage | zarządzany przez Microsoft | **wymagany, Twój** | pliki wgrywane przez użytkowników |
| Azure AI Search | zarządzany przez Microsoft | **wymagany, Twój** | vector stores tworzone przez agenta |
| Azure Key Vault | — | **wymagany, Twój** | connection strings i sekrety agenta |
| Application Insights | opcjonalny | opcjonalny | monitoring, tracing |

W Basic setup te zasoby są multitenant i **niewidoczne w Twojej subskrypcji** — nie musisz ich
provisionować, ale tracisz kontrolę i data sovereignty. To jest oś typowego pytania
scenariuszowego o wymogi zgodności.

**Cosmos DB w Standard setup — konkretne liczby:** minimum **3000 RU/s** (1000 RU/s na kontener),
tworzone jest **5 kontenerów**: `thread-message-store`, `system-thread-message-store`,
`agent-entity-store`, `agent-definitions-v1`, `run-state-v1`.

### Architektura referencyjna aplikacji czatowej

**Basic:** Azure App Service (UI/API) + Foundry + AI Search (RAG) + Application Insights + Azure Monitor.

**Baseline (produkcyjna)** dokłada: Private Link / izolację sieciową, redundancję wielostrefową
(App Service Premium 3+ instancje, AI Search Standard+ 3+ repliki), **Provisioned Throughput
zamiast Global Standard**.

### Szyfrowanie

Domyślnie klucze zarządzane przez Microsoft (AES-256, FIPS 140-2). Opcjonalnie CMK z Key Vault
— szczegóły w [`03-security.md`](03-security.md).

> ⚠️ **Niespójność w dokumentacji:** strona `concepts/architecture` wymienia jako connected
> resources tylko Storage, Key Vault i AI Search — **bez Cosmos DB**. Cosmos DB pojawia się
> dopiero na stronie Agent Service Standard setup i w architekturze referencyjnej. Czytaj
> kontekst pytania: „architektura Foundry" ≠ „architektura Agent Service".

**Źródła:**
[standard-agent-setup](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/standard-agent-setup) (akt. 09.07.2026) ·
[basic-microsoft-foundry-chat](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/basic-microsoft-foundry-chat) (akt. 04.08.2026) ·
[baseline-microsoft-foundry-chat](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)

## 3. Typy deploymentu — pełna tabela

To jest najbardziej „tabelkowa" część domeny 1 i najbardziej prawdopodobna jako źródło pytań.

| Typ | SKU code | Przetwarzanie danych | Rozliczenie | Kompromis |
|---|---|---|---|---|
| **Global Standard** | `GlobalStandard` | dowolny region Azure | per token | najniższa cena, najwyższy quota, **pierwszy dostęp do nowych modeli**; zmienna latencja; brak gwarancji rezydencji |
| **Global Provisioned** | `GlobalProvisionedManaged` | dowolny region | PTU | gwarantowany throughput, stabilna latencja; wyższy koszt, brak rezydencji |
| **Global Batch** | `GlobalBatch` | dowolny region | **50% taniej** niż Global Standard | osobny quota, cel 24 h; brak SLA real-time |
| **Data Zone Standard** | `DataZoneStandard` | strefa danych (US / EU / APAC) | per token | zgodność rezydencji, wyższy quota niż single-region |
| **Data Zone Provisioned** | `DataZoneProvisionedManaged` | strefa danych | PTU | zgodność + przewidywalny throughput; najwyższy koszt |
| **Data Zone Batch** | `DataZoneBatch` | strefa danych | 50% taniej | jw. + zgodność strefy |
| **Standard** (regionalny) | `Standard` | pojedynczy region | per token | **najściślejsza rezydencja**; ograniczona dostępność modeli, **ostatni dostęp do nowych modeli** |
| **Regional Provisioned** | `ProvisionedManaged` | pojedynczy region | PTU | gwarantowany throughput regionalnie; ryzyko outage bez failover |
| **Developer** | `DeveloperTier` | dowolny region | per token, najtaniej | **brak SLA, brak gwarancji rezydencji, sztywne 24 h życia (auto-delete)** — tylko do ewaluacji modeli fine-tuned, nie do produkcji |

### Zasada, którą warto zapamiętać

**Kolejność udostępniania nowych modeli: Global → Data Zone → Single Region.**

Single-region może pojawić się z opóźnieniem i **bez gwarantowanej daty**. To jest realny
trade-off architektoniczny: im ściślejsza rezydencja danych, tym później dostajesz nowe modele.

**Źródło:** [deployment-types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)

## 4. Konfiguracja deploymentów modeli i agentów

### Model

Deployment tworzony w portalu lub przez REST/ARM na
`Microsoft.CognitiveServices/accounts/deployments`. Konfigurujesz: `model.name`, `model.version`,
`sku` oraz `versionUpgradeOption` (patrz sekcja 7).

### Agent — cykl życia w 9 krokach

1. Wybór typu agenta (prompt-based / hosted)
2. Tworzenie i testowanie
3. Dodanie narzędzi i danych
4. Zapis zmian jako wersji
5. Debugowanie (tracing)
6. Ewaluacja jakości i bezpieczeństwa
7. Optymalizacja hosted agents (preview)
8. Publikacja i integracja
9. Monitorowanie i iteracja

### Wersjonowanie agentów

- Każda zapisana wersja jest **niemutowalna** — zmiana wymaga zapisania nowej wersji
- Referencja: `<agent_name>:<version>`
- **Draft state** (niezapisane zmiany) jest tymczasowy — **tracony przy opuszczeniu portalu**
- Porównywanie wersji: konfiguracja setupu, output czatu, definicja YAML
- Możliwy rollback do konkretnej wersji
- Wzorzec **get-or-create**: cache'uj ID agenta, przy starcie szukaj po nazwie, twórz tylko
  przy 404 — inaczej dorobisz duplikaty przy każdym restarcie aplikacji

### Publikacja — pułapka uprawnień

> ⚠️ **Uprawnienia tożsamości projektu NIE przenoszą się automatycznie na opublikowaną aplikację
> agenta.** Publikacja tworzy odrębną tożsamość (service principal), której trzeba **nadać role
> od nowa**. Szczegóły w [`03-security.md`](03-security.md), sekcja 6.

To jest klasyczny scenariusz „agent działał w playground, po publikacji przestał".

**Źródła:**
[development-lifecycle](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/development-lifecycle) (akt. 30.07.2026) ·
[deploy-hosted-agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent)

## 5. CI/CD

Główna udokumentowana droga: **Azure Developer CLI (`azd`)** z rozszerzeniem `microsoft.foundry`.
IaC: **Bicep** w katalogu `infra/`.

### Dwa kroki pipeline'u

```
azd provision   # tworzy/aktualizuje infrastrukturę z Bicep
azd deploy      # buduje kontener, push do ACR, tworzy nową wersję hosted agenta
```

To odzwierciedla lokalne `azd up`.

### GitHub Actions

`azd pipeline config` generuje `.github/workflows/azure-dev.yml`:

```yaml
permissions:
  id-token: write          # wymagane dla OIDC
  contents: read

steps:
  - uses: Azure/setup-azd@v2
  - run: azd ext install microsoft.foundry
  - run: azd auth login --client-id ${{ vars.AZURE_CLIENT_ID }} \
           --federated-credential-provider github \
           --tenant-id ${{ vars.AZURE_TENANT_ID }}
  - run: azd up --no-prompt
```

Uwierzytelnianie przez **federated credentials (OIDC)** — bez sekretów w repo. To samo polecenie
generuje `azure-pipelines.yml` dla Azure DevOps.

### Promocja środowisk

```bash
azd env new staging
azd env set AZURE_LOCATION westeurope
```

Trigger po branchu (main → prod, develop → staging), izolacja zasobów per środowisko.

**Flagi przydatne w CI:** `--no-prompt`, `--output json` (dla `agent invoke`: `--output raw`),
`--project-endpoint` / `-p` do pinowania endpointu, `--debug`.
Kontekst projektu: zmienna `FOUNDRY_PROJECT_ENDPOINT` lub `azd ai project set`.

### Terraform jako alternatywa

| Provider | Zakres |
|---|---|
| **AzAPI** | pełny control plane, w tym funkcje preview — `Microsoft.CognitiveServices/accounts@2025-06-01`, `.../deployments@2023-05-01`, `.../projects@2025-06-01` |
| **AzureRM** | `azurerm_cognitive_account` — ograniczone, podstawowe zarządzanie |

Jeśli pytanie brzmi „Terraform i funkcje preview" — odpowiedzią jest **AzAPI**.

### Ewaluacja w pipeline

Istnieje osobna dokumentacja
[evaluation-github-action](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluation-github-action)
— ewaluacja jako bramka jakości w CI. To dobra odpowiedź na pytanie „jak nie dopuścić regresji
jakości agenta na produkcję".

> ⚠️ **NIEZWERYFIKOWANE:** nie znaleziono dedykowanej strony „GenAIOps for Foundry" w bieżącej
> dokumentacji. Istnieje moduł szkoleniowy o CI/CD dla systemów multi-agent, ale nie potwierdzono,
> czy „GenAIOps" to oficjalna terminologia Microsoftu dla Foundry.

**Źródła:**
[set-up-ci-cd-cli](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/set-up-ci-cd-cli) ·
[create-resource-terraform](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-terraform) (akt. 20.05.2026)

## 6. Jak aplikacja łączy się z projektem

### Pakiet i klasa

```bash
pip install "azure-ai-projects>=2.3.0"     # w dokumentacji SDK widoczna już wersja 2.4.0
```

**API 2.x jest niekompatybilne z 1.x.** Dokumentacja 1.x została w wersji classic.

### Format endpointu — uwaga, sprzeczne źródła

```
https://<resource-name>.services.ai.azure.com/api/projects/<project-name>
```

Ten format jest potwierdzony wprost w dokumentacji SDK: *"Confirm that your project endpoint has
this format: `https://<resource-name>.services.ai.azure.com/api/projects/<project-name>`"*
([sdk-overview](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview)).

> ⚠️ Część stron dokumentacji podaje wariant **bez** segmentu `services` —
> `https://<resource>.ai.azure.com/api/projects/<project>`. Nie ucz się tego z pamięci:
> **skopiuj endpoint z portalu Foundry**, nie konstruuj go ręcznie. Na egzaminie, jeśli pojawi
> się pytanie o format, wariant z `services.ai.azure.com` jest ten potwierdzony w SDK docs.

Zmienna środowiskowa: `AZURE_AI_PROJECT_ENDPOINT`.

### Połączenie — endpoint + credential, nie connection string

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(
    endpoint=PROJECT_ENDPOINT,
    credential=DefaultAzureCredential(),
)

# klient zgodny z OpenAI, komunikacja przez Responses API
client = project.get_openai_client()

# albo w kontekście konkretnego agenta
client = project.get_openai_client(agent_name=AGENT_NAME)
```

Do definicji agentów: klasa `PromptAgentDefinition` (moduł `azure.ai.projects`).

### Wywołanie modelu bez warstwy projektu

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)

client = OpenAI(
    base_url="https://<resource>.openai.azure.com/openai/v1/",
    api_key=token_provider,
)
```

### Connections

Projekt/zasób łączy się z zasobami zewnętrznymi (Storage, Key Vault, AI Search) jako
*connected resources* — osobne granice governance. Szczegóły przechowywania poświadczeń
w [`03-security.md`](03-security.md), sekcja 5.

## 7. Zmiany pakietów — musisz to znać

To jest obszar, w którym starsze materiały wprowadzą Cię w błąd.

| Stare | Nowe | Data wycofania |
|---|---|---|
| `azure-ai-inference` (beta SDK), `ChatCompletionsClient` | pakiet `openai`, klasa `OpenAI` | patrz uwaga niżej |
| endpoint `.../services.ai.azure.com/models` | `.../openai.azure.com/openai/v1/` | — |
| scope `cognitiveservices.azure.com/.default` | **`ai.azure.com/.default`** | — |
| **Assistants API** | **Foundry Agent Service / Responses API** | **26.08.2026** |

Przy migracji na pakiet `openai` parametr `model` (nazwa deploymentu) staje się **wymagany**.

**Mapowanie pojęć Assistants → Agents:**

| Assistants API | Foundry Agent Service |
|---|---|
| Threads | **Conversations** |
| Runs | **Responses** |
| Assistants | **Agents** |

Pakiety po migracji: `azure-ai-projects>=2.3.0` (Python), `@azure/ai-projects>=2.4.0` (JS),
`azure-ai-agents>=2.2.0` (Java), `Azure.AI.Extensions.OpenAI` (C#).

> ⚠️ **Rozbieżność w źródłach:** data retirement pakietu `azure-ai-inference` pojawia się
> raz jako 30.05.2026, raz jako 26.08.2026 (ta druga to potwierdzona data sunsetu Assistants API).
> Strona migracyjna nie podaje daty wprost. Nie ucz się tej konkretnej daty — pewna jest tylko
> **26.08.2026 dla Assistants API**.

**Źródła:**
[get-started-code](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code) (akt. 19.06.2026) ·
[endpoints](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/endpoints) (akt. 01.08.2026) ·
[model-inference-to-openai-migration](https://learn.microsoft.com/en-us/azure/foundry/how-to/model-inference-to-openai-migration) (akt. 11.06.2026) ·
[agents/how-to/migrate](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate) (akt. 07.08.2026)

## 8. Cykl życia wersji modelu

### Pięć etapów

`Preview → Generally Available (GA) → Legacy → Deprecated → Retired`

Po retirement wywołanie zwraca **HTTP 410 Gone**.

### versionUpgradeOption — dotyczy TYLKO typów Standard

| Wartość | Zachowanie |
|---|---|
| `NoAutoUpgrade` | brak auto-upgrade; **wdrożenie przestaje działać w dniu retirement** |
| `OnceNewDefaultVersionAvailable` | aktualizacja gdy pojawi się nowa wersja domyślna |
| `OnceCurrentVersionExpired` | aktualizacja dopiero w momencie wygaśnięcia bieżącej wersji |

Auto-upgrade przebiega **rolling, region po regionie**, wg wcześniej opublikowanego harmonogramu.

### Provisioned (PTU) — BRAK auto-upgrade

Wymagana ręczna migracja, dwie opcje:

- **In-place** — Azure migruje ruch w 20–30 min bez przestoju
- **Side-by-side** — nowe wdrożenie → test → przełączenie ruchu → usunięcie starego

To jest bardzo dobre pytanie egzaminacyjne: *„PTU deployment i zbliżający się retirement modelu —
co się stanie?"* Odpowiedź: **nic automatycznego, musisz działać sam.**

### Powiadomienia i harmonogram

| | |
|---|---|
| GA — wyprzedzenie | **≥60 dni** |
| Preview — wyprzedzenie | **≥30 dni** |
| Kanały | e-mail, Azure Service Health, Models API (`lifecycleStatus`, `deprecation.inference`, `deprecation.fineTune`, per-SKU `deprecationDate`) |
| Cykl GA | ~18 miesięcy od launchu do retirement |
| Deprecated | ~12 miesięcy (tylko istniejący klienci) |
| Replacement w Global Standard | ~90 dni przed retirement |
| Replacement w regionach provisioned | ~30 dni przed |

**Zasady:** brak przedłużeń dat retirement · możliwe „emergency retirements" ze skróconym
powiadomieniem przy problemach bezpieczeństwa · auto-upgrade dla Standard automatycznie przenosi
quota, dla Provisioned musisz sam zapewnić dostępność · modele fine-tuned mają **dwufazowy**
retirement (osobno trening, osobno inferencja).

> ⚠️ Nie myl **zmiany wersji domyślnej** (min. 2 tygodnie wyprzedzenia) z **retirement**
> (60/30 dni). To dwie różne rzeczy opisane na dwóch różnych stronach.

**Źródła:**
[model-retirements](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements) (akt. 24.07.2026) ·
[model-versions](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-versions) (akt. 10.03.2026)

---

## Pytania, na które powinieneś umieć odpowiedzieć

1. Fine-tuning nie działa w nowo utworzonym projekcie, choć w innym działa. Dlaczego?
2. Wymóg: dane wyłącznie w UE + najnowsze modele natychmiast po premierze. Da się spełnić oba?
3. PTU deployment, retirement modelu za 30 dni, `versionUpgradeOption` nieustawione. Co się stanie?
4. Agent działał w playground, po publikacji zwraca błędy uprawnień. Dlaczego?
5. Czym różni się Basic setup od Standard setup agenta i kiedy Standard jest wymuszony?
6. Jaki jest aktualny scope tokenu i jaki był poprzednio?
7. Terraform, potrzebna funkcja w preview — który provider?
8. Aplikacja tworzy nowego agenta przy każdym restarcie. Jaki wzorzec to naprawia?
