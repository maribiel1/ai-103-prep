# Dobór usług Foundry i modeli do zadania

> Domena 1 · 25–30% · Tydzień 1 · [notatki własne →](../01-wybor-uslug-i-modeli.md)
> Stan: 16.08.2026

Punkty ze skills measured pokrywane przez ten materiał:

- Choose an appropriate model for each task, including LLMs, small language models, multimodal models, and Foundry Tools
- Choose the appropriate Foundry services for generative tasks, grounding, vector search, agent workflows, or multimodal processing
- Choose an appropriate method for retrieval and indexing
- Choose appropriate memory, tool, and knowledge integration services for agent solutions

---

## 1. Katalog modeli — jak jest zorganizowany

Katalog dzieli się na **dwie kategorie sprzedażowe** i to rozróżnienie ma realne konsekwencje
prawne i operacyjne — dlatego jest dobrym materiałem na pytanie egzaminacyjne.

| | Foundry Models **sold by Azure** | Foundry Models **from partners and community** |
|---|---|---|
| Hosting | Azure | Azure, ale produkt firmy trzeciej |
| Rozliczenie | subskrypcja Azure | Azure Marketplace (SaaS subscription) |
| SLA | Azure SLA | wg dostawcy |
| Wsparcie | Microsoft | dostawca modelu |
| Status prawny | produkt Microsoft | *"Non-Microsoft Products under the Product Terms"* |
| Przykłady | wszystkie Azure OpenAI, Phi, MAI, część Cohere/DeepSeek/Meta | Anthropic Claude, Mistral, Meta Llama, Cohere embeddings |

**Kategorie typów modeli** (cytat z dokumentacji): *"foundation models, reasoning models, small
language models, multimodal models, domain-specific models, and industry models"*. Dochodzą
jeszcze embeddings models i audio generation models.

**Filtry w katalogu** — warto je znać, bo to de facto lista kryteriów wyboru: collection (dostawca),
region availability, deployment options (managed compute / serverless), lifecycle status
(Preview / GA / Deprecated), industry specialization, supported features (reasoning, tool calling),
inference task type (chat completion, embeddings, audio generation).

> ⚠️ **NIEZWERYFIKOWANE:** dokumentacja podaje sprzeczne liczby modeli w katalogu — jedna strona
> mówi „ponad 1 900", inna „ponad 10 000". Nie wiadomo, czy to różne zakresy (featured vs pełny
> katalog z wariantami). Nie ucz się żadnej z tych liczb.

**Źródła:**
[foundry-models-overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview) (akt. 28.07.2026) ·
[models-sold-directly-by-azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) ·
[models-from-partners](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-from-partners)

## 2. Typy modeli — jak wybierać

> ⚠️ **Ważna luka:** dokumentacja Microsoftu **nie ma jednej strony** z formalnymi definicjami
> LLM vs SLM vs multimodal vs reasoning i jawnymi kryteriami wyboru. Kategorie są wymieniane
> nazewniczo, ale bez tabeli decyzyjnej. Poniższe zestawienie jest zrekonstruowane z kart
> konkretnych modeli i stron benchmarków — traktuj je jako pomoc w myśleniu, nie jako cytat
> z dokumentacji.

| Typ | Przykłady potwierdzone w dokumentacji | Kiedy rozważać |
|---|---|---|
| Reasoning | seria O (o1, o1-mini, o3, o3-mini, o3-pro), GPT-5.x | zadania wieloetapowe, planowanie, matematyka/kod; kosztowne — reasoning tokens zjadają budżet kontekstu |
| Foundation / general LLM | GPT-4o, GPT-5.x | szeroki zakres zadań językowych |
| Small language model (SLM) | Phi-4-mini-instruct, Phi-4-reasoning | zadania wąskie i powtarzalne, presja na koszt i latencję |
| Multimodal | Claude (*"text, image, and code input/output"*), Llama-4-Scout (*"text and image input, 128K tokens"*) | wejście obrazowe/mieszane |
| Embeddings | text-embedding-3-large/small, ada-002, Cohere-embed-v3 | budowa indeksu wektorowego |

### Budżet kontekstu — nieoczywisty szczegół

Dokumentacja mówi wprost: *"Input tokens, generated output tokens, and reasoning tokens share the
available context budget. More input leaves fewer tokens for generation."*

I dalej — **deklarowane context window nie równa się efektywnemu**. Przykład z dokumentacji:
GPT-5.5 ma nominalnie 1 050 000 tokenów, ale przy Responses API efektywny budżet
prompt + generacja to około 922 000.

To jest dobry materiał na pytanie typu „dlaczego aplikacja zwraca obcięte odpowiedzi mimo
mieszczenia się w context window".

### Model benchmarks — cztery wymiary porównania

Foundry ma wbudowane leaderboardy. Wymiary:

| Wymiar | Co mierzy |
|---|---|
| **Quality** | Quality Index 0–1 (BIG-Bench Hard, MMLU-Pro, GPQA, MATH, MBPP+/BigCodeBench) |
| **Safety** | Attack Success Rate, F1 dla ToxiGen, WMDP accuracy |
| **Performance** | latencja (mean/P50/P90/P95/P99), throughput (GTPS, TTPS, TTFT) |
| **Cost** | rzeczywisty koszt USD za przebieg benchmarku, wg faktycznie zużytych tokenów |

Modele embeddingowe mają osobne, wyłącznie jakościowe benchmarki (Information Retrieval,
Document Clustering, Summarization — Accuracy, F1, MAP, NDCG, Precision, Spearman, V-measure).

Modele multimodalne i reasoning są **wyłączone** ze standardowych leaderboardów tekstowych.

Rekomendacja Microsoftu: leaderboardy do wstępnego zawężenia, potem **ewaluacja na własnych danych**.
To jest prawdopodobna poprawna odpowiedź w pytaniu o dobór modelu — nie „wybierz najwyżej
notowany", tylko „zawęź, potem zewaluuj na swoich danych".

**Źródło:** [model-benchmarks](https://learn.microsoft.com/en-us/azure/foundry/concepts/model-benchmarks) (akt. 31.07.2026)

## 3. Foundry Tools — co to właściwie jest

**Foundry Tools** to nowa nazwa tego, co było **Azure AI Services** (a wcześniej Cognitive Services).
Typ zasobu API to nadal `AIServices`.

Usługi wchodzące w skład zasobu Foundry:

| Usługa | Do czego |
|---|---|
| Foundry Agent Service | agenci — modele + narzędzia + dostęp do danych |
| Azure Model Inference | inferencja dla flagowych modeli katalogu |
| Azure OpenAI | zadania językowe |
| Content Safety | wykrywanie niepożądanych treści |
| Document Intelligence | konwersja dokumentów na dane (dawniej Form Recognizer) |
| Language | rozumienie języka naturalnego |
| Speech | STT, TTS, tłumaczenie, rozpoznawanie mówcy |
| Translator | tłumaczenie 100+ języków |

Definicja zasobu Foundry z dokumentacji: *"The Microsoft Foundry resource is the primary Azure
resource type for building, deploying, and managing generative AI models, applications, and agents.
It provides an Azure-managed boundary for identity, access control, networking, security, billing,
and monitoring."*

**Źródło:** [multi-service-resource](https://learn.microsoft.com/en-us/azure/ai-services/multi-service-resource) (akt. 10.07.2026)

## 4. Która usługa do jakiego zadania

To jest sedno tego podtematu. Tabela odwzorowuje wprost punkty ze skills measured.

| Zadanie ze skills measured | Usługa | Uwagi |
|---|---|---|
| **Generative tasks** | Foundry Models (Azure OpenAI / partnerskie) | deployment przez Serverless API lub Managed Compute |
| **Grounding** | Grounding with Bing Search (dane publiczne) · Azure AI Search tool (dane własne, z cytowaniami inline) | dwa różne narzędzia do dwóch różnych źródeł — częsty punkt pomyłki |
| **Vector search** | Azure AI Search (vector index / vector store) | |
| **Agent workflows** | Foundry Agent Service | |
| **Multimodal processing** | Azure Content Understanding · Azure Document Intelligence | wybór — patrz niżej |

### Content Understanding vs Document Intelligence vs własny LLM

Microsoft ma na to dedykowaną stronę decyzyjną, co oznacza, że temat jest ważny.

| Scenariusz | Wybór |
|---|---|
| Tylko OCR / layout | CU: `prebuilt-read` lub `prebuilt-layout` |
| Analiza multimodalna, preprocessing pod RAG | analizatory CU |
| Standardowe formularze (faktury, paragony, dowody) | DI prebuilt model |
| Nieustrukturyzowane umowy | CU `prebuilt-contract` |
| Ekstrakcja **bez** danych etykietowanych | CU custom analyzer (zero-shot, pola opisane językiem naturalnym) |
| Ekstrakcja **z** danymi etykietowanymi | DI custom model (neural training od 5 próbek) |
| **On-premises / air-gapped** | **wyłącznie DI containers** |
| Pełna kontrola nad modelem, promptami, infrastrukturą | Azure-hosted LLM (Foundry Models) |

Skrót do zapamiętania: **CU = zmienne layouty i multimodalność bez etykiet; DI = powtarzalne
struktury, wysoka dokładność, niska latencja, jedyna opcja on-prem.**

**Źródło:** [choosing-right-ai-tool](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool) (akt. 02.06.2026)

## 5. Retrieval i indeksowanie

### Cztery tryby retrieval

Keyword search · semantic search · vector search · hybrid search (keyword + vector, opcjonalnie
z semantic ranking).

Dokumentacja wprost nazywa Azure AI Search *"a recommended index store for RAG scenarios"*.

### Vector index w Azure AI Search

- Pola wektorowe współistnieją z niewektorowymi w tym samym indeksie
- Algorytmy: **HNSW** lub **exhaustive KNN**, konfigurowane w *vector search profile*
- Dwie drogi zasilania wektorów:
  - **Precomputed embeddings** — wypychasz gotowe wektory
  - **Integrated vectorization** — Search sam generuje embeddingi podczas indeksowania

### Classic RAG vs Agentic RAG

Cytat: *"Traditional RAG patterns often use a single query to retrieve information from your data."*
Agentic RAG jest opisany jako *"an evolution in retrieval architecture"* — rozkłada pytanie na
podzapytania i wykonuje je równolegle. Dokumentacja **rekomenduje agentic retrieval** jako
podejście nowoczesne.

### Foundry IQ — Knowledge Base i Knowledge Sources

To jest nowsza warstwa, którą łatwo przeoczyć, a jest wprost związana z punktem
„memory, tool, and knowledge integration services".

Cytat: *"With Foundry IQ, you can create a configurable, multi-source knowledge base that provides
agents with permission-aware responses based on your organization's data."*

**Knowledge Base** — zasób nadrzędny orkiestrujący agentic retrieval. Definiuje, które knowledge
sources odpytać. Parametr **retrieval reasoning effort**: `minimal` / `low` / `medium`. Jedna
knowledge base może obsługiwać wielu agentów.

**Knowledge Sources** — *"Connections to indexed or remote content"*:

| Indexed | Remote (odpytywane w czasie zapytania, nigdy nie ładowane do indeksu) |
|---|---|
| Search Index | Remote SharePoint (preview) |
| Azure Blob | Fabric Data Agent (preview) |
| Azure SQL (preview) | Fabric Ontology (preview) |
| File (preview) | MCP Server (preview) |
| OneLake | Work IQ (preview) |
| Indexed SharePoint (preview) | Web (dane Bing w czasie rzeczywistym) |

Silnik retrieval: *"Decomposes complex questions into subqueries, executes them in parallel,
semantically reranks results, and returns unified responses."* Opcjonalnie używa LLM do planowania
zapytań.

Dodatkowo — istotne dla pytań o bezpieczeństwo: egzekwowanie uprawnień w czasie zapytania
(Microsoft Entra identity), synchronizacja ACL, honorowanie etykiet wrażliwości Microsoft Purview.

> **Uwaga dla Ciebie:** OneLake jako knowledge source to bezpośredni pomost z DP-700.
> Fabric Data Agent i Fabric Ontology też. Warto to zapamiętać jako punkt styku obu certyfikacji.

**Źródła:**
[what-is-foundry-iq](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq) (akt. 01.08.2026) ·
[agentic-knowledge-source-overview](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview) (akt. 30.07.2026) ·
[vector-store](https://learn.microsoft.com/en-us/azure/search/vector-store)

## 6. Memory, tools i knowledge dla agentów

Każdy agent w Foundry Agent Service składa się z trzech elementów: **Model** (rozumowanie) +
**Instructions** (cele, ograniczenia, zachowanie) + **Tools** (dostęp do danych i akcji).

Dwa tryby budowy agenta:

- **Prompt Agents** — w pełni zarządzane, konfiguracja bez kodu runtime
- **Hosted Agents** — własny kod jako kontenery, skalowanie zarządzane przez Foundry

### Memory (Preview)

Trzyfazowy proces: **Extraction** (wyciąganie preferencji, faktów, kontekstu z konwersacji) →
**Consolidation** (LLM scala podobne tematy, rozwiązuje konflikty) → **Retrieval** (wyszukiwanie
istotnych wspomnień na żądanie agenta).

Trzy typy pamięci:

| Typ | Co przechowuje | Kiedy pobierane |
|---|---|---|
| **User Profile Memory** | trwałe preferencje, kontekst osobisty | na początku konwersacji |
| **Chat Summary Memory** | podsumowania wcześniejszych wątków | per tura |
| **Procedural Memory** | powtarzalne wzorce i procedury | gdy użytkownik pyta o rutynowy workflow |

**Źródło:** [what-is-memory](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-memory) (akt. 02.06.2026, **Preview**)

### Tool Catalog

Cytat: *"Foundry Agent Service groups tools into two categories: built-in tools that are ready to
use after basic configuration, and custom tools that let you bring your own capabilities."*

**Built-in:** Web search · Code Interpreter · Custom Code Interpreter (preview) · File Search ·
Azure AI Search · Azure Functions · Function calling · Image Generation (preview) ·
Browser Automation (preview) · Computer Use (preview) · Microsoft Fabric (preview) · SharePoint (preview)

**Custom:** **MCP (Model Context Protocol)** · OpenAPI tool · **A2A (Agent-to-Agent)** (preview) ·
Toolbox (bundlowanie wielu narzędzi w jeden endpoint MCP)

> ⚠️ MCP i A2A to jednocześnie **rdzeń AB-100**. Ta sekcja wróci na egzaminie Expert —
> zanotuj ją porządnie.

**Źródło:** [tool-catalog](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/tool-catalog) (akt. 31.07.2026)

## 7. Deployment a dobór modelu

Wybór modelu i wybór sposobu wdrożenia są sprzężone — nie każdy model da się wdrożyć każdą metodą.

| Ścieżka | Dla czego | Charakterystyka |
|---|---|---|
| **Serverless API** | preferowana, najszerszy katalog | wiele typów SKU, rozliczenie per token lub PTU |
| **Managed Compute** (preview) | modele open-source, partnerskie, własne | GPU PaaS: A100 80GB, H100 80GB, MI300X 192GB; runtime vLLM / SGLang / NVIDIA NIM; rozliczenie godzinowe per akcelerator; **scale-to-zero** |
| **Instant Access** (preview) | szybki test | bez deploymentu, wywołanie modelu po nazwie |

Kryteria wyboru wg dokumentacji:

| Kryterium | Serverless | Managed Compute |
|---|---|---|
| Koszt | per token lub PTU | godzinowo per akcelerator, scale-to-zero |
| Latencja | provisioned throughput daje przewidywalną | sizing pod latencję |
| Throughput | — | continuous batching, tensor parallelism |
| **Data residency** | regionalne / data zone / globalne | **obecnie tylko globalne** |
| Dostępność modeli | najszerszy katalog | tylko open-source / partner / custom |
| Kontrola infrastruktury | w pełni zarządzane | zarządzany GPU PaaS z auto-scalingiem |
| Filtrowanie treści | wbudowane | **brak na etapie preview** |

Dwa fakty warte zapamiętania, bo są nieoczywiste i dobrze nadają się na pytanie:
**Managed Compute w preview nie ma filtrowania treści i nie daje kontroli nad rezydencją danych.**

Dodatkowo modele sold-by-Azure mają wymóg **quota tier eligibility** (np. GPT-5.6 wymaga Tier 5+),
a modele w statusie Preview nie są rekomendowane do produkcji.

**Źródło:** [deployments-overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)

---

## Pytania, na które powinieneś umieć odpowiedzieć

1. Klient wymaga, by dane nie opuszczały UE. Które typy deploymentu odpadają i dlaczego?
2. Kiedy Content Understanding, a kiedy Document Intelligence? Jeden scenariusz, w którym DI
   jest jedyną możliwą odpowiedzią.
3. Czym różni się grounding przez Bing od groundingu przez Azure AI Search? Kiedy które?
4. Co to jest retrieval reasoning effort i jakie ma wartości?
5. Aplikacja mieści się w context window, a mimo to dostaje obcięte odpowiedzi. Dlaczego?
6. Trzy typy pamięci agenta — czym się różnią momentem pobrania?
7. Model ma najwyższy Quality Index w leaderboardzie. Czy to wystarczający argument, żeby go wybrać?
