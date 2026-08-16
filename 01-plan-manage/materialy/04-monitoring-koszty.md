# Monitoring, quoty, skalowanie i koszty

> Domena 1 · 25–30% · Tydzień 2 · [notatki własne →](../04-monitoring-koszty.md)
> Stan: 16.08.2026

Punkty ze skills measured:

- Manage quotas, scaling, rate limits, and cost footprints for model and agent workloads
- Monitor model performance, drift, safety events, and grounding quality
- Monitor data ingestion quality, search index health, and relevance performance

---

## 1. Quoty i rate limits

### Jak działa przydział

Quota jest przydzielana **na poziomie subskrypcji Azure** (nie tenanta), per region,
per model, per typ deploymentu, w jednostkach **TPM**. Zarządzanie na poziomie subskrypcji
obowiązuje **od 07.05.2026**.

| Typ deploymentu | Pool quoty |
|---|---|
| Global Standard | jeden pool per model/wersja **we wszystkich regionach** subskrypcji |
| Data Zone Standard | jeden pool per data zone (US, EU…) |

Przykład: mając 240 000 TPM dla GPT-4o w East US możesz zrobić jeden deployment 240K TPM
albo kilka sumujących się do mniej niż 240K.

### TPM ↔ RPM — nie ma jednej reguły

> ⚠️ To jest pułapka. **Nie ma uniwersalnego stosunku TPM:RPM** — zależy od modelu i wersji.

| Model / wersja | Relacja |
|---|---|
| `gpt-chat-latest` 2026-05-05, 05-28, 06-24 | 10 RPM na 1000 TPM |
| `gpt-chat-latest` 2026-08-06 | 1 RPM na 1000 TPM |
| starsze modele czatu | 1 jednostka = 6 RPM / 1000 TPM |
| o1, o1-preview | 1 RPM / 6000 TPM |
| o3, o4-mini | 1 RPM / 1000 TPM |
| o3-mini, o1-mini, o3-pro | 1 RPM / 10 000 TPM |

Jeśli na egzaminie pojawi się pytanie o stosunek — właściwa odpowiedź to **„zależy od modelu"**,
a nie konkretna liczba.

### Quota tiers

**Free Tier + Tiers 1–6** (Tier 6 = najwyższe limity). Przydział zależy od wzorców użycia,
typu umowy (EA/MCA-E → wyższe tiery) i historii płatności.

Istnieje **auto-upgrade** quoty wraz z użyciem. Można go wyłączyć: `tierUpgradePolicy` =
`NoAutoUpgrade` przez control plane API.

Przykładowe wartości Tier 1: gpt-4o (DataZoneStandard) 300 RPM/10s + 300 000 TPM ·
gpt-4o-mini (GlobalStandard) 20 000 RPM + 2 000 000 TPM · gpt-5 (GlobalStandard) 10 000 RPM +
1 000 000 TPM · text-embedding-3-large 1000 RPM/10s + 1 000 000 TPM.

Modele obrazkowe mają limit **tylko w RPM**, bez TPM (gpt-image-1: 9 RPM, gpt-image-2: 6 RPM).

### Limity zasobów

| | |
|---|---|
| Zasoby Azure OpenAI | max 30 na subskrypcję na region |
| Standardowe deploymenty | max 32 na zasób |
| Fine-tuned deploymenty | max 10 na zasób |

### Przekroczenie limitu

**HTTP 429.** Nagłówki dostępne w odpowiedzi:

```
x-ratelimit-limit-requests
x-ratelimit-limit-tokens
x-ratelimit-remaining-requests
x-ratelimit-remaining-tokens
x-ratelimit-reset-requests
x-ratelimit-reset-tokens
retry-after-ms              ← przy 429
```

**Nieoczywisty fakt z dokumentacji:** przy dużym obciążeniu latencja może wzrosnąć **2× lub
więcej**, czasem nawet gdy metryki tokenów wyglądają na poniżej limitu. Dobry materiał na
pytanie diagnostyczne „aplikacja zwolniła, a nie widzę 429".

Zmiany quoty propagują się do **15 minut**.

### Batch quota (enqueued tokens)

| Typ umowy | gpt-4.1 Global | gpt-4.1 Data Zone |
|---|---|---|
| Enterprise / MCA-E | 5 mld | 500 mln |
| Default | 200 mln | 30 mln |
| Credit Card | 50 mln | 30 mln |
| MSDN | 90 tys. | — |

Limity plików batch: max 500 plików bez wygasania / 10 000 z wygasaniem · max 200 MB na plik
(1 GB z BYOS) · max 100 000 requestów na plik.

**Źródła:**
[quotas-limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits) (akt. 27.05.2026) ·
[how-to/quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota) (akt. 04.05.2026)

## 2. Skalowanie — Provisioned Throughput (PTU)

### Czym jest PTU

Stała jednostka mocy przetwarzania, **niezależna od modelu** — ta sama quota PTU wdraża dowolny
wspierany model. Ale ilość TPM dostarczana przez 1 PTU **zależy od modelu**: cięższe modele
wymagają więcej PTU dla tej samej przepustowości. Każdy model ma minimalny wymóg PTU.

Pojemność jest dedykowana **niezależnie od faktycznego ruchu** — płacisz za rezerwację, nie
za zużycie.

### Sizing — trzy czynniki

1. **Kształt żądań** — RPM, średni rozmiar promptu, średni rozmiar odpowiedzi
2. **Stosunek output-to-input** — tokeny wyjściowe wymagają więcej mocy niż wejściowe;
   wskaźniki podawane per model
3. **Cache rate** — **tokeny obsłużone z cache promptu NIE zużywają pojemności PTU**

Metodologia: przelicz wolumen tokenów na znormalizowane TPM, podziel przez „Input TPM per PTU"
dla danego modelu.

**Kalkulator PTU** jest w portalu Foundry.

### Spillover

Opcjonalna konfiguracja przekierowująca nadmiar żądań z w pełni wykorzystanego deploymentu
provisioned do odpowiadającego deploymentu **standard w tym samym zasobie Foundry**.

- Uruchamia się, gdy provisioned zwraca odpowiedź inną niż 200 (np. 429 przy wyczerpaniu PTU)
- Konfiguracja globalnie na deployment albo per-request nagłówkiem `x-ms-spillover-deployment`
- **Niewspierane** przez Azure DeepSeek i Meta Llama

To jest dobra odpowiedź na pytanie *„jak zapewnić przewidywalną latencję, ale przetrwać szczyty
bez błędów"*.

### Standard vs Provisioned

| | Standard | Provisioned |
|---|---|---|
| Rozliczenie | per token | per PTU/godz. lub Azure Reservations |
| Pojemność | współdzielona, zmienna z popytem | dedykowana |
| Latencja | brak SLA | zdefiniowany target per model |
| Commitment | brak | minimalny, zależny od modelu |
| Spillover | — | wspierany |
| Auto-upgrade wersji modelu | tak (`versionUpgradeOption`) | **nie — migracja ręczna** |

**Źródła:**
[provisioned-throughput](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput) (akt. 15.07.2026) ·
[provisioned-throughput-sizing](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)

## 3. Koszty

### Prompt caching

| | |
|---|---|
| Minimalna długość promptu | **1024 tokeny** — pierwsze 1024 tokeny muszą być identyczne między żądaniami |
| Rabat na PTU | **do 100%** na tokeny wejściowe z cache |
| Rabat na Standard | zniżka na cenę tokenów wejściowych — ⚠️ **dokładny % nieudokumentowany** |
| TTL in-memory | czyszczony po 5–10 min bezczynności, zawsze usuwany po max 1 h |
| Extended retention | do 24 h (GPT-5.5/5.4/5.3-codex/5.2/5.1/5/5-codex/4.1) |
| Parametr | `prompt_cache_options.ttl` dla GPT-5.6+, domyślnie i jedynie `30m` |

**Haczyk:** od GPT-5.6 **cache writes są dodatkowo rozliczane**, poza zniżkowanym cache read.
Wcześniejsze modele nie miały opłaty za zapis cache.

Praktyczna konsekwencja projektowa: układaj prompt tak, by **stała część (system message,
instrukcje, few-shot) była na początku** — wtedy trafia do cache. Zmienna część na końcu.

### Batch

**50% taniej** niż Global Standard. Cel przetwarzania: 24 h — ale to nie jest twardy termin.
Zadania nie wygasają, można anulować i płaci się tylko za wykonaną pracę.

### Cost Management

- Cost Analysis w portalu Foundry i Azure portal, scoping na subskrypcję / resource group / zasób
- **Tag `project` (Preview)** — każdy projekt Foundry jest automatycznie tagowany, co umożliwia
  chargeback. Obecnie dla „Models sold by Azure" (w tym Azure OpenAI)
- Własne tagi deploymentów
- Modele rozliczeń: Pay-as-you-go (Serverless) · Commitment Tiers · Fine-tuned (osobno training,
  hosting, inference)

**Ostrzeżenie z dokumentacji:** koszty **hostingu modeli fine-tuned naliczają się nawet przy
znikomym użyciu**. To jest typowa niespodzianka na rachunku i dobry materiał na pytanie.

### Oficjalne rekomendacje optymalizacji

Ze strony „Optimize model cost and performance": identyfikacja tańszych modeli o podobnej jakości ·
usuwanie starych deploymentów po migracji · śledzenie groundedness / relevance / coherence /
latency / cost-per-token · **minimum 7 dni danych** do analizy trendu.

Wymagane role do tej analizy: **Cost Management Reader** + **Log Analytics Reader** na Application Insights.

> Uwaga: ta konkretna strona **nie wymienia** cachingu, PTU vs standard, batcha ani autoscalingu.
> Te tematy są opisane gdzie indziej (wyżej). Jeśli pytanie odwołuje się do „dokumentowanych
> rekomendacji optymalizacji", chodzi prawdopodobnie o tę wąską listę.

**Źródła:**
[prompt-caching](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching) (akt. 11.08.2026) ·
[batch](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/batch) (akt. 13.05.2026) ·
[manage-costs](https://learn.microsoft.com/en-us/azure/foundry/concepts/manage-costs) (akt. 14.05.2026) ·
[how-to-optimize-cost-performance](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-optimize-cost-performance) (akt. 12.05.2026)

## 4. Metryki Azure Monitor

| Kategoria | Metryki |
|---|---|
| **HTTP Requests** | `AzureOpenAIRequests`, `AzureOpenAIAvailabilityRate` |
| **Latency** | `AzureOpenAITimeToResponse`, `AzureOpenAINormalizedTBTInMS`, `AzureOpenAITTLTInMS`, `AzureOpenAINormalizedTTFTInMS`, `AzureOpenAITokenPerSecond` |
| **Usage** | `ActiveTokens`, `GeneratedTokens`, `ProcessedPromptTokens`, `TokenTransaction`, `AzureOpenAIProvisionedManagedUtilizationV2`, `AzureOpenAIContextTokensCacheMatchRate`, `FineTunedTrainingHours` |
| **Content Safety** | `RAIRejectedRequests`, `RAIHarmfulRequests`, `RAISystemEvent`, `RAITotalRequests` |

Dwie metryki warte szczególnej uwagi:
**`AzureOpenAIProvisionedManagedUtilizationV2`** (wykorzystanie PTU — sygnał do skalowania lub
włączenia spillover) i **`AzureOpenAIContextTokensCacheMatchRate`** (skuteczność cache — sygnał,
czy prompt jest dobrze ułożony).

**Kategorie logów** (diagnostic settings): Audit Logs · Azure OpenAI Request Usage ·
Managed Network Events · Request and Response Logs · Trace Logs.

**Wymiary:** ApiName, ModelDeploymentName, ModelName, ModelVersion, Region, StatusCode,
StreamType, OperationName, UsageChannel.

> Dokumentacja ostrzega: **nie używaj starej metryki `Latency`** z „Cognitive Services – HTTP
> Requests". Używaj metryk specyficznych dla Azure OpenAI.

### A co z „drift"?

> ⚠️ **NIEZWERYFIKOWANE.** Strona monitorowania Azure OpenAI **nie wspomina o driftcie**.
> Termin pojawia się wyłącznie przy **Scheduled evaluation** („detect system drift") — patrz
> sekcja 5 — oraz osobno w Azure Machine Learning (`azureml.datadrift`), co jest **innym
> produktem**. Nie ma udokumentowanego mechanizmu „model drift monitoring" dla Foundry Models.
>
> Jeśli pytanie egzaminacyjne dotyczy wykrywania driftu, najbezpieczniejsza odpowiedź to
> **scheduled/continuous evaluation**, nie metryki Azure Monitor.

**Źródło:** [monitor-openai-reference](https://learn.microsoft.com/en-us/azure/foundry/openai/monitor-openai-reference) (akt. 19.05.2026)

## 5. Observability aplikacji generatywnej

### Trzy filary

| Filar | Co obejmuje |
|---|---|
| **Evaluation** | jakość, bezpieczeństwo, niezawodność |
| **Monitoring** | dashboardy produkcyjne |
| **Tracing** | widoczność wykonania |

### Tracing

Oparty na **OpenTelemetry**, zintegrowany z Application Insights. Distributed tracing obejmuje
wywołania LLM, wywołania narzędzi, decyzje agenta i zależności między usługami.

Wspierane frameworki: **LangChain, LangGraph, OpenAI Agents SDK, Microsoft Agent Framework**.

### Continuous evaluation — istnieje i jest udokumentowane

| Funkcja | Do czego |
|---|---|
| **Continuous evaluation** | ewaluacja jakości i bezpieczeństwa **próbkowanego ruchu produkcyjnego** |
| **Scheduled evaluation** | zaplanowana ewaluacja na datasetach testowych — służy do **„detect system drift"** |
| **Scheduled red teaming** | zaplanowane testy adwersarialne |

Alerty Azure Monitor przy niespełnieniu progów jakości.

```python
evaluation_rules.create_or_update(
    ...,
    ContinuousEvaluationRuleAction(eval_id=..., max_hourly_runs=100),
)
```

### Agent Monitoring Dashboard

Pokazuje: token usage, latency, run success rate, wyniki ewaluatorów, wyniki red teamingu.

**Progi podane wprost w dokumentacji — warte zapamiętania:**

- **latencja > 10 s** → możliwy throttling
- **run success rate < 95%** → wymaga zbadania

Wymaga podłączonego Application Insights do projektu oraz roli `Log Analytics Reader`
(lub `Privileged Monitoring Data Reader` dla chronionych tabel).

**Źródła:**
[observability](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability) (akt. 31.07.2026) ·
[how-to-monitor-agents-dashboard](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard) (akt. 08.08.2026)

## 6. Safety events

### Content filtering — co widać

Sygnalizacja przefiltrowanej treści:

| Sytuacja | Zachowanie |
|---|---|
| Prompt odrzucony | **HTTP 400** |
| Completion odfiltrowana (non-streaming) | `finish_reason = content_filter` |
| Streaming | strumień zatrzymuje się z tym samym `finish_reason` |

Szczegóły w [`05-responsible-ai.md`](05-responsible-ai.md).

**Nie ma dedykowanego widoku logów content filtering.** Informacje są w `content_filter_results`
w odpowiedzi API, a zagregowane dane w metrykach `RAI*` w Azure Monitor (sekcja 4).

Dokumentacja stwierdza wprost: *"We don't store prompts or completions for the purposes of content
filtering. We don't use prompts or completions to train, retrain, or improve the content filtering
system without user consent."*

### Abuse monitoring

Zbierane: prompty i completions, sygnały klasyfikacji szkodliwości, wzorce użycia do wykrywania
powtarzającego się nadużycia.

Domyślnie: automatyczny przegląd przez modele AI. Dane **nie są przechowywane po przeglądzie**
ani używane do trenowania modeli. Przegląd ludzki tylko gdy automatyczny nie daje pewności —
przez Secure Access Workstations z Just-In-Time approval. Dla modeli wdrożonych w EEA
**recenzenci muszą znajdować się w EEA**.

**Opt-out (Modified abuse monitoring)** — dostępny dla klientów przetwarzających wysoce wrażliwe
dane lub sprzeciwiających się weryfikacji ludzkiej. Wymaga spełnienia kryteriów **Limited Access**
i aplikacji przez formularz. Po zatwierdzeniu: brak przeglądu ludzkiego, dane nieprzechowywane
w tym celu, ale **obniżona dokładność wykrywania**.

### Customer Copyright Commitment

Ochrona CCC wymaga spełnienia konkretnych warunków:

**Uniwersalne:** metaprompt (system message anty-plagiatowy, wymóg od 01.12.2023) +
Testing & Evaluation Report (red teaming, wyniki muszą być przechowywane).

| Typ generacji | Wymagane mitygacje |
|---|---|
| Code | Protected Material **Code** w trybie annotate/filter (ON) + Prompt Shields w trybie filter (ON) |
| Text | Protected Material **Text** w trybie filter (ON) + Prompt Shields filter (ON) |
| Image / transcription | brak dodatkowych wymagań |

**Ważne zastrzeżenie:** filtr asynchroniczny (od 21.05.2024) — treść oflagowana retrospektywnie
**nie jest objęta CCC**. Brak opt-outów: niespełnienie wymagań unieważnia ochronę.

**Źródła:**
[abuse-monitoring](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/abuse-monitoring) (akt. 19.05.2026) ·
[customer-copyright-commitment](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/openai/customer-copyright-commitment?view=foundry-classic) (akt. 20.03.2026)

## 7. Monitoring Azure AI Search

To jest ten fragment domeny 1, który **najbardziej pokrywa się z Twoim doświadczeniem** —
to jest monitoring pipeline'u danych, tylko wyjściem jest indeks.

### Trzy typy danych

| Typ | Konfiguracja |
|---|---|
| **Resource Logs** | przez diagnostic settings → Azure Monitor Logs |
| **Activity Log** | operacje control-plane (tworzenie usługi, zarządzanie kluczami) |
| **Platform Metrics** | zbierane automatycznie, bez konfiguracji, near-real-time alerting |

### Metryki

**Search Latency** (średni czas odpowiedzi zapytania) · **Throttled Search Queries Percentage** ·
metryki Storage/Compute Usage (filtrowane po nazwie indeksu/operacji).

**Wydajność:** Query Latency · QPS/QPM · Indexing Operations Per Minute (OPM) ·
**HTTP 503** (query throttling) · **HTTP 207** (partial indexing failures).

> Uwaga: strona o analizie wydajności **jawnie nie obejmuje** relevance scoring ani jakości
> wyszukiwania — dotyczy wyłącznie wydajności infrastruktury. Jakość wyszukiwania mierzy się
> ewaluatorami (retrieval, document retrieval) — patrz [`05-responsible-ai.md`](05-responsible-ai.md).

### Monitoring indekserów — jakość ingestu

| Status | Znaczenie |
|---|---|
| In Progress | trwa |
| **Success** | **nawet z błędami dokumentów**, jeśli poniżej progu Max Failed Items |
| Failed | błędy przekroczyły próg |
| Reset | zresetowany |

To rozróżnienie jest istotne: **„Success" nie znaczy „wszystko się zaindeksowało"**. Trzeba
patrzeć na Documents Processed, Documents Succeeded, Failed Items i próg Max Failed Items.

Ostrzeżenia (np. dokumenty bez tekstu w PDF/obrazach) są raportowane **osobno od błędów**.

Sposoby sprawdzania: portal Azure (do 50 ostatnich uruchomień, eksport CSV) · Azure Monitor
Metrics (Document processed count, Skill execution invocation count) ·
REST `GET .../indexers/{name}/status` · .NET SDK `GetIndexerStatus`.

> ⚠️ **NIEZWERYFIKOWANE:** „Search traffic analytics" istnieje jako strona, ale pod ścieżką
> `previous-versions/`, co sugeruje wycofanie funkcji. Nie opieraj się na niej.

**Źródła:**
[monitor-azure-cognitive-search](https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search) (akt. 02.06.2026) ·
[search-monitor-indexers](https://learn.microsoft.com/en-us/azure/search/search-monitor-indexers) (akt. 17.03.2026) ·
[search-performance-analysis](https://learn.microsoft.com/en-us/azure/search/search-performance-analysis) (akt. 22.01.2026)

---

## Pytania, na które powinieneś umieć odpowiedzieć

1. Aplikacja zwolniła 2×, w logach brak 429. Co się może dziać?
2. Jaki jest stosunek TPM do RPM? (uwaga na sformułowanie odpowiedzi)
3. PTU wyczerpane w szczycie, nie chcesz błędów ani przepłacać. Co konfigurujesz?
4. Jak ułożyć prompt, żeby maksymalnie wykorzystać cache? Od którego modelu dochodzi opłata za zapis?
5. Rachunek rośnie mimo znikomego ruchu. Pierwsza hipoteza?
6. Którą metryką sprawdzisz, czy warto zwiększyć PTU?
7. Indexer raportuje Success, a dokumentów w indeksie brakuje. Dlaczego to możliwe?
8. Jak Foundry wykrywa drift? (uwaga — pytanie podchwytliwe)
9. Klient nie zgadza się na przegląd ludzki swoich promptów. Jakie ma opcje i jaki jest koszt?
10. Kiedy tracisz ochronę Customer Copyright Commitment?
