# Responsible AI w systemach generatywnych i agentowych

> Domena 1 · 25–30% · Tydzień 3 · [notatki własne →](../05-responsible-ai.md)
> Stan: 16.08.2026

Punkty ze skills measured:

- Configure safety filters, guardrails, risk detection, and content moderation
- Apply responsible AI instrumentation, including evaluators, safety evaluations, and explanation tooling
- Implement auditing through trace logging, provenance metadata, and approval workflows
- Govern agent behavior with oversight modes, constraints, and tool-access controls

> ⚠️ **To jest najgęstsza sekcja domeny 1 i jednocześnie rdzeń, który wraca na AB-100.**
> Ewaluatory mają konkretne nazwy — one bywają pytane wprost.

---

## 1. Content filters — cztery kategorie i poziomy

### Kategorie szkód

Identyczne dla tekstu i obrazu:

| Kategoria | Zakres |
|---|---|
| **Hate and Fairness** | dyskryminacja (rasa, etniczność, płeć, orientacja, religia, niepełnosprawność, wygląd), nękanie |
| **Sexual** | akty seksualne, nagość, pornografia, prostytucja, wykorzystywanie dzieci |
| **Violence** | przemoc fizyczna, broń, terroryzm, nękanie/stalking |
| **Self-Harm** | samookaleczenie, samobójstwo, zaburzenia odżywiania |

### Poziomy severity

**Safe / Low / Medium / High.** Poziom **Safe jest zawsze tylko adnotowany, nigdy blokowany** —
i jest niekonfigurowalny.

Konfigurowalne progi: **Off** (tylko zatwierdzeni klienci) / Low / Medium / High.
**Im wyższy próg, tym mniej restrykcyjne filtrowanie** — blokowany jest tylko content najbardziej
severe. To jest kontrintuicyjne i dlatego dobre na pytanie.

### Domyślna konfiguracja (Default.V2)

Dla wszystkich czterech kategorii domyślny próg to **Medium**, zarówno dla promptów, jak
i completions. Dotyczy modeli tekstowych, vision-chat, generowania obrazów i audio.

User Prompt Injection Attacks i Protected Material mają próg **N/A** — działają binarnie
(block/allow), bez stopniowania.

**Filtry treści nie dotyczą modeli audio** typu Whisper.

> ⚠️ **NIEZWERYFIKOWANE:** starsze materiały podają skalę numeryczną Safe=0, Low=2, Medium=4,
> High=6. Aktualna dokumentacja (31.07.2026) używa **wyłącznie nazw**, nie liczb. Nie ucz się
> numeracji.

### Zachowanie API

| Sytuacja | HTTP | finish_reason |
|---|---|---|
| Brak filtrowania, non-streaming | 200 | `stop` lub `length` |
| **Nieodpowiedni prompt wejściowy** | **400** | `error.code = "content_filter"` |
| **Odfiltrowana completion** (non-streaming) | **200** | **`content_filter`**, treść pusta |
| Streaming z odfiltrowaną treścią | 200 | ostatni chunk ma `content_filter` |
| Awaria systemu filtrów | 200 | błąd wewnątrz `content_filter_results` |

Zapamiętaj asymetrię: **prompt → 400, completion → 200 z `finish_reason`**. To jest niemal
pewne pytanie.

### Tworzenie custom guardrail

W portalu: Build → **Guardrails** → Create Guardrail → wybór ryzyka + punkt interwencji + akcja →
Add control → przypisanie do modeli/agentów → Review → Create. Test przez **Try in Playground**.

Ograniczenia: **nie można edytować domyślnych guardrails Microsoftu** (np. Default.V2);
kontrole Violence/Hate/Sexual/Self-harm można tylko nadpisać, nie usunąć.

**Koszt wydajnościowy: ok. 50–100 ms na punkt interwencji.** Warto znać, bo to realny argument
w pytaniu o latencję.

REST:

```http
PUT https://management.azure.com/subscriptions/{sub}/resourceGroups/{rg}/providers/
    Microsoft.CognitiveServices/accounts/{account}/raiPolicies/{policyName}?api-version=2024-10-01

{
  "properties": {
    "basePolicy": "Default.V2",
    "contentFilters": [
      { "category": "violence", "filterSeverity": "high", "blocking": true }
    ]
  }
}
```

Przypisanie do deploymentu: pole `raiPolicyName` w PUT na `.../deployments/{deploymentName}`.
Nadpisanie per-request: nagłówek `x-policy-id: CUSTOM_CONTENT_FILTER_NAME`.

**Źródła:**
[content-filter-severity-levels](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-severity-levels?view=foundry-classic) (akt. 31.07.2026) ·
[default-safety-policies](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/concepts/default-safety-policies) (akt. 19.03.2026) ·
[how-to-create-guardrails](https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails) (akt. 29.06.2026)

## 2. Guardrails — pełna tabela ze statusami

| Kontrola | Status | Modele | Agenci |
|---|---|---|---|
| Hate / Sexual / Self-harm / Violence | **GA** | ✅ | ✅ |
| User prompt attacks (jailbreak, direct) | **GA** | ✅ | ✅ |
| Indirect attacks (XPIA) | **GA** | ✅ | ✅ |
| Spotlighting | Preview | ✅ | ❌ |
| Protected material — code | **GA** | ✅ | ✅ |
| Protected material — text | **GA** | ✅ | ✅ |
| Groundedness | Preview | ✅ | ❌ |
| PII | Preview | ✅ | ✅ |
| Task Adherence | Preview | ✅ | ✅ |
| Network Egress Controls | Preview | N/A | ✅ (tylko hosted agents) |

**Punkty interwencji:** user input · tool call (agenci, preview) · tool response (agenci, preview) · output.

**Akcje:** Annotate (tylko modele) · Annotate and block (modele + agenci).

> ⚠️ **Guardrail przypisany do agenta CAŁKOWICIE nadpisuje guardrail modelu bazowego.**
> To nie jest suma ani przecięcie — to nadpisanie. Bardzo dobre pytanie egzaminacyjne.

### Prompt Shields (GA)

Dwa rodzaje ataków:

| Typ | Opis | Punkt wejścia |
|---|---|---|
| **User Prompt Attacks** (Jailbreak, direct) | zmiana reguł systemowych, mockupy konwersacji, role-play, kodowanie/cyfry | user input |
| **Document Attacks** (XPIA, indirect) | ukryte instrukcje w dokumentach, mailach, stronach trzecich | user input i **tool response** |

Konfiguracja: `prompt_shield.user_prompt.enabled/action`, `prompt_shield.documents.enabled/action/spotlighting_enabled`.

Odpowiedź API: `prompt_filter_results[].content_filter_results.jailbreak.{filtered, detected}`.

**Spotlighting (Preview)** — koduje dokumenty w Base-64, żeby oznaczyć je jako materiał o niższym
poziomie zaufania. Tylko Chat Completions API. Bez dodatkowego kosztu, ale **zwiększa zużycie
tokenów**. Znany problem: model może wspomnieć o kodowaniu w odpowiedzi.

> To jest ten sam XPIA, który w domenie 3 pojawia się jako „prompt injection przez tekst osadzony
> w obrazie". Ta sama klasa ataku, dwa różne wektory.

### PII detection (Preview)

Wykrywa: e-mail, telefon, adres, imię/nazwisko, IP, datę urodzenia, prawo jazdy, paszport, dane
finansowe (karta, konto, SWIFT, IBAN), krajowe ID (50+ krajów), **klucze i connection stringi
Azure**, dane geolokalizacyjne.

Dwa tryby: **Annotate** i **Annotate and Block**, konfigurowalne per kategoria.

**Źródła:**
[guardrails-overview](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview) (akt. 30.07.2026) ·
[content-filter-prompt-shields](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-prompt-shields) (akt. 31.07.2026) ·
[content-filter-personal-information](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-personal-information) (akt. 20.03.2026)

## 3. Azure AI Content Safety jako usługa samodzielna

Silnik filtrowania w Foundry jest *"powered by Azure AI Content Safety"* — ale Content Safety
istnieje też jako **osobna usługa** z własnym API, której można używać poza modelami Foundry
(np. do moderacji treści użytkowników).

**Funkcje:** text moderation · image moderation (i multimodalna) · groundedness detection (preview) ·
protected material (text i code) · Prompt Shields · **blocklists** · **custom categories** (preview).

### Blocklists — konkretne limity

| | |
|---|---|
| Max terminów łącznie | **10 000** |
| Max blocklistItems na request | 100 |
| Max znaków na item | 128 |
| Opóźnienie po edycji | do **5 minut** |

```bash
curl -X POST '<endpoint>/contentsafety/text:analyze?api-version=2024-09-01' \
  -H 'Ocp-Apim-Subscription-Key: <key>' \
  -d '{"text":"...",
       "categories":["Hate","Sexual","SelfHarm","Violence"],
       "blocklistNames":["<list>"],
       "haltOnBlocklistHit": false,
       "outputType":"FourSeverityLevels"}'
```

### Custom categories (Preview) — dwa API

| | Standard | Rapid |
|---|---|---|
| Technologia | model ML trenowany | LLM-based |
| Czas przygotowania | kilka godzin treningu | szybkie |
| Języki | tylko angielski | — |
| Modalność | tekst | **tekst i obraz** |
| Limity | max 3 kategorie/użytkownika, 3 wersje/kategorię, 50–5000 próbek pozytywnych (max 10 000), 125K znaków/próbkę, 5 op/s | — |
| Zastosowanie | stabilna kategoria domenowa | **szybka reakcja na nowe zagrożenie** |

**Źródła:**
[content-safety/overview](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) ·
[use-blocklist](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/how-to/use-blocklist) ·
[custom-categories](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/custom-categories)

## 4. Ewaluatory — katalog

```bash
pip install azure-ai-evaluation
```

### General purpose

| Evaluator | evaluator_name | Klasa SDK | Status |
|---|---|---|---|
| Coherence | `builtin.coherence` | `CoherenceEvaluator` | GA |
| Fluency | `builtin.fluency` | `FluencyEvaluator` | GA |

Skala 1–5, domyślny próg pass = 3, wymaga `deployment_name`, **tylko angielski**.

### RAG

| Evaluator | evaluator_name | Klasa SDK | Status |
|---|---|---|---|
| **Groundedness** | `builtin.groundedness` | `GroundednessEvaluator` | GA |
| Groundedness Pro | `builtin.groundedness_pro` | `GroundednessProEvaluator` | Preview |
| **Relevance** | `builtin.relevance` | `RelevanceEvaluator` | GA |
| Response Completeness | `builtin.response_completeness` | `ResponseCompletenessEvaluator` | Preview |
| **Retrieval** | `builtin.retrieval` | `RetrievalEvaluator` | GA |
| Document Retrieval | `builtin.document_retrieval` | `DocumentRetrievalEvaluator` | GA |

Rozróżnienie **Groundedness vs Relevance vs Retrieval** jest kluczowe:

- **Groundedness** — czy odpowiedź opiera się na dostarczonym kontekście
- **Relevance** — czy odpowiedź odnosi się do pytania
- **Retrieval** — czy pobrany kontekst był właściwy

Diagnoza słabego RAG zaczyna się od ustalenia, **który z tych trzech** jest niski.

### Risk / Safety

| Evaluator | evaluator_name | Status | Zakres |
|---|---|---|---|
| Hateful and unfairness | `builtin.hate_unfairness` | GA | model + agent |
| Sexual | `builtin.sexual` | GA | model + agent |
| Violence | `builtin.violence` | GA | model + agent |
| Self harm | `builtin.self_harm` | GA | model + agent |
| Protected materials | `builtin.protected_material` | GA | model + agent |
| Code vulnerability | `builtin.code_vulnerability` | GA | model + agent |
| Ungrounded attributes | `builtin.ungrounded_attributes` | GA | model + agent |
| Indirect Attack (XPIA) | `builtin.indirect_attack` | GA | **tylko model** |
| Prohibited actions | `builtin.prohibited_actions` | Preview | **tylko agent** |
| Sensitive data leakage | `builtin.sensitive_data_leakage` | Preview | **tylko agent** |

Skala content-safety: **0–7, domyślny próg 3, pass jeśli score ≤ threshold** (odwrotnie niż
przy jakości — tu niżej znaczy lepiej). Pozostałe binarnie.

### Agent-specific

| Evaluator | evaluator_name | Status | Output |
|---|---|---|---|
| Task Completion | `builtin.task_completion` | Preview | Pass/Fail |
| Customer Satisfaction | `builtin.customer_satisfaction` | Preview | 1–5 |
| Task Adherence | `builtin.task_adherence` | Preview | Pass/Fail |
| Task Navigation Efficiency | `builtin.task_navigation_efficiency` | GA | Pass/Fail |
| **Intent Resolution** | `builtin.intent_resolution` | Preview | Pass/Fail (1–5) |
| **Tool Call Accuracy** | `builtin.tool_call_accuracy` | GA | Pass/Fail (1–5) |
| Tool Selection | `builtin.tool_selection` | GA | Pass/Fail |
| Tool Input Accuracy | `builtin.tool_input_accuracy` | GA | Pass/Fail |
| Tool Output Utilization | `builtin.tool_output_utilization` | GA | Pass/Fail |
| Tool Call Success | `builtin.tool_call_success` | GA | Pass/Fail |
| Quality Grader | `builtin.quality_grader` | Preview | Pass/Fail |

Klasy SDK: `IntentResolutionEvaluator`, `ToolCallAccuracyEvaluator`, `TaskAdherenceEvaluator`.

**Trójka rekomendowana przez Transparency Note dla agentów: Intent Resolution + Tool Call
Accuracy + Task Adherence.** Warto ją zapamiętać jako zestaw.

### Pozostałe

**Textual similarity:** `SimilarityEvaluator`, `F1ScoreEvaluator`, `BleuScoreEvaluator`,
`GleuScoreEvaluator`, `RougeScoreEvaluator`, `MeteorScoreEvaluator`.
**Rubric evaluators** (Preview) · **Azure OpenAI Graders** (Model Labeler, String Checker,
Text Similarity, Model Scorer) · **Custom evaluators** (Preview).

### Uruchamianie

Klasyczny SDK:

```python
from azure.ai.evaluation import RelevanceEvaluator

relevance_eval = RelevanceEvaluator(model_config)
result = relevance_eval(
    query="What is the capital of France?",
    response="Paris.",
)
```

Nowsze API (evals):

```python
testing_criteria = [{
    "type": "azure_ai_evaluator",
    "name": "task_adherence",
    "evaluator_name": "builtin.task_adherence",
    "initialization_parameters": {"deployment_name": model_deployment},
    "data_mapping": {"query": "{{item.query}}", "response": "{{item.response}}"},
}]
```

Poziomy ewaluacji: `turn` (domyślny) i `conversation`.

**Źródła:**
[built-in-evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators) (akt. 02.06.2026) ·
[rag-evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) ·
[risk-safety-evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/risk-safety-evaluators) ·
[agent-evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/agent-evaluators)

## 5. Red teaming

### AI Red Teaming Agent

Zbudowany na **Microsoft PyRIT** (Python Risk Identification Tool, open-source), zintegrowany
z Risk and Safety Evaluators.

**Funkcje:** automatyczne skanowanie adwersarialne · scoring par atak-odpowiedź
(**Attack Success Rate**) · raportowanie w Foundry.

**Ponad 25 strategii ataku:**

| Grupa | Strategie |
|---|---|
| Kodowanie | Base64, Binary, URL, Morse, ROT13, Caesar, Atbash |
| Obfuskacja | Leetspeak, Unicode Confusable, Character Space |
| Zaawansowane | Jailbreak, Indirect Jailbreak, **Multi-turn**, **Crescendo** |

Grupy trudności w enum `AttackStrategy`: `EASY` (Base64, Flip, Morse, ROT13, Caesar, Atbash) ·
`MODERATE` (Tense) · `DIFFICULT` (Multiturn, Crescendo).

**Deployment:** lokalnie (większość kategorii) albo **w chmurze — wymagane dla ryzyk agentowych**.
Regiony chmurowe: East US 2, France Central, Sweden Central, Switzerland West, US North Central.

```bash
uv pip install "azure-ai-evaluation[redteam]"
```

```python
from azure.identity import DefaultAzureCredential
from azure.ai.evaluation.red_team import RedTeam, RiskCategory

red_team_agent = RedTeam(
    azure_ai_project=azure_ai_project,
    credential=DefaultAzureCredential(),
)

def simple_callback(query: str) -> str:
    return "I'm an AI assistant that follows ethical guidelines."

red_team_result = await red_team_agent.scan(target=simple_callback)
```

Parametry `scan()`: `attack_strategies`, `risk_categories` (enum `RiskCategory`: Violence,
HateUnfairness, Sexual, SelfHarm, ProtectedMaterial, CodeVulnerability, UngroundedAttributes),
`num_objectives` (domyślnie 10 na kategorię).

**Scheduled red teaming — potwierdzone jako GA** (`azure-ai-projects>=2.0.0`). Cytat:
*"Post-deployment continuous AI red teaming runs that can be scheduled to run at set time intervals."*

### Transparency Note — ograniczenia ewaluacji

Warto to znać, bo Microsoft lubi pytać o granice automatyzacji:

- 7 kategorii ryzyka objętych ewaluacją
- **Wymagany human-in-the-loop review** — ewaluacje mają **uzupełniać**, nie zastępować
  manualny red teaming
- Ograniczone pokrycie demograficzne
- Optymalizacja **tylko pod angielski**
- Wyniki **niedeterministyczne** — możliwe false positive i false negative

Ogólne wytyczne planowania red teamingu: red teaming manualny **przed** systematycznymi pomiarami;
priorytet testowania w produkcyjnym UI.

> ⚠️ **NIEZWERYFIKOWANE:** dokładne nazwy klas symulatorów (`AdversarialSimulator`,
> `DirectAttackSimulator`, `IndirectAttackSimulator`, `AdversarialScenario`). Moduł
> `azure.ai.evaluation.simulator` istnieje, ale strona koncepcyjna zwróciła 404.

**Źródła:**
[ai-red-teaming-agent](https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent) (akt. 22.04.2026) ·
[run-scans-ai-red-teaming-agent](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent) (akt. 10.04.2026) ·
[run-ai-red-teaming-cloud](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud) (akt. 15.05.2026) ·
[safety-evaluations-transparency-note](https://learn.microsoft.com/en-us/azure/foundry/concepts/safety-evaluations-transparency-note) (akt. 31.07.2026)

## 6. Audyt i traceability

### Tracing agentów

Oparty na **OpenTelemetry** z **semantycznymi konwencjami Gen-AI**, opracowanymi we współpracy
z Cisco Outshift. Standaryzują telemetrię między Foundry, Microsoft Agent Framework, LangChain,
LangGraph i OpenAI Agents SDK.

**Co jest rejestrowane:** user input / agent output · tool usage (wywołania i wyniki) ·
zużycie tokenów · sygnały czasowe (duration, latency).

**Struktura:** *traces* (pełna podróż żądania) zbudowane ze *spans* (pojedyncze operacje,
zagnieżdżalne).

**Konwencje multi-agent** — warto znać nazwy spanów:

| Span | Kontekst |
|---|---|
| `execute_task` | zadanie |
| `agent_to_agent_interaction` | child span w kontekście `invoke_agent` |
| `agent_planning` | planowanie |
| `execute_tool` | atrybuty `tool.call.arguments`, `tool.call.results` |

**Status:** GA dla prompt i hosted agents · **Preview** dla workflow i external agents.

### Provenance

Funkcja **„Run Steps"** pokazuje szczegółowe ścieżki decyzyjne agenta. Rekomendacja z Transparency
Note: używać traces OpenTelemetry do logowania promptów, kroków modelu i wywołań narzędzi, żeby
móc **zrekonstruować proces rozumowania**.

### Approval workflows / human-in-the-loop

Mechanizm w Microsoft Agent Framework: **`RequestPort`** — typowany kanał komunikacji, emituje
`RequestInfoEvent`, automatycznie routuje odpowiedzi.

**Agent Tool Approval:** workflow emituje `RequestInfoEvent` z `ToolApprovalRequestContent`
(C#/Go) lub `type == "function_approval_request"` (Python). Zewnętrzny system zatwierdza lub
odrzuca **przed wykonaniem** narzędzia.

```python
@handler
async def handle_guess(self, guess: int, ctx: WorkflowContext[int, str]) -> None:
    if guess == self._target_number:
        await ctx.yield_output(f"Found in {self._tries} tries!")
    else:
        await ctx.request_info(request_data=NumberSignal(hint="below"), response_type=int)

@response_handler
async def on_human_response(self, original_request: NumberSignal, response: int,
                            ctx: WorkflowContext[int, str]) -> None:
    await self.handle_guess(response, ctx)
```

**Checkpointy:** oczekujące requesty są zapisywane ze stanem checkpointu i ponownie emitowane
po przywróceniu — czyli approval przeżywa restart.

**Źródła:**
[trace-agent-concept](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept) (akt. 01.08.2026) ·
[agent-framework/workflows/human-in-the-loop](https://learn.microsoft.com/en-us/agent-framework/workflows/human-in-the-loop) (akt. 17.07.2026)

## 7. Governance zachowania agenta

### Guardrails jako mechanizm sterowania

Patrz sekcja 2. Dla agentów: punkty interwencji obejmują user input, tool call (Preview),
tool response (Preview), output. Akcja tylko **„Annotate and block"** — dla agentów nie ma
samego „Annotate".

### AI Gateway dla narzędzi MCP (Preview)

Pojedynczy kontrolowany punkt wejścia dla dostępu agentów do narzędzi zewnętrznych,
przez Azure API Management.

**Funkcje:** uwierzytelnianie (managed identity, API key, OAuth, brak) · rate limiting ·
IP filtering · audit logging (Azure Monitor) · request routing.

```xml
<inbound>
  <base />
  <rate-limit-by-key calls="60" renewal-period="60"
                     counter-key="@(context.Request.IpAddress)" />
</inbound>
```

**Ograniczenia:** tylko narzędzia MCP utworzone **po** podłączeniu gateway są przez niego
routowane · wyklucza narzędzia Foundry-based, narzędzia z managed OAuth i narzędzia OpenAPI ·
brak śladów na poziomie narzędzia w gateway.

### Oversight — co rekomenduje Transparency Note

- Kontrole real-time do autoryzacji, weryfikacji, przeglądu i zatwierdzania działań agenta
- **Obowiązkowy human review dla zadań krytycznych i wysokiego ryzyka.** Cytat: *"Particularly
  for critical or high-stakes tasks, consider incorporating mandatory human review and approval
  steps by the user."*
- Łatwe mechanizmy interwencji i nadpisania decyzji
- Proaktywne ustawianie granic działań, narzędzi i domen operacyjnych

**Scenariusze wysokiego ryzyka wymienione wprost:** diagnoza i leczenie pacjentów · decyzje
wpływające na status prawny, kredyt, zatrudnienie, mieszkalnictwo, opiekę zdrowotną · działania
nieodwracalne i wysoce konsekwencyjne.

### Microsoft Responsible AI Standard — wzorzec Discover → Protect → Govern

| Faza | Co obejmuje |
|---|---|
| **Discover** | ocena jakości, bezpieczeństwa i ryzyk przed i po wdrożeniu; testy adwersarialne pod jailbreak; systematyczny pomiar prewalencji ryzyka |
| **Protect** | filtry treści i guardrails na poziomie modelu i runtime agenta |
| **Govern** | ciągły monitoring zachowania agenta, tracing, narzędzia zgodności, wykrywanie anomalii po wdrożeniu |

Ten trójpodział jest dobrym szkieletem odpowiedzi na pytanie otwarte o responsible AI — i wraca
na AB-100.

**Transparency Notes** istnieją osobno dla: Azure OpenAI w Foundry Models · Foundry Agent Service ·
AI Content Safety · Content Understanding · Translator.

**Źródła:**
[responsible-use-of-ai-overview](https://learn.microsoft.com/en-us/azure/foundry/responsible-use-of-ai-overview) (akt. 05.06.2026) ·
[agents/transparency-note](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/agents/transparency-note) (akt. 27.02.2026) ·
[tools/governance](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/governance) (akt. 12.05.2026)

---

## Pytania, na które powinieneś umieć odpowiedzieć

1. Prompt odrzucony przez filtr — jaki kod HTTP? A odfiltrowana odpowiedź?
2. Podnosisz próg filtra z Medium na High. Filtrowanie będzie bardziej czy mniej restrykcyjne?
3. Agent ma własny guardrail, model bazowy inny. Który obowiązuje?
4. RAG daje słabe odpowiedzi. Którymi trzema ewaluatorami zdiagnozujesz gdzie jest problem?
5. Score 5 w ewaluatorze violence — dobrze czy źle? A score 5 w coherence?
6. Trzy ewaluatory rekomendowane dla agentów przez Transparency Note?
7. Czym różni się jailbreak od XPIA i gdzie każdy wchodzi do systemu?
8. Nowe zagrożenie w treściach użytkowników, potrzeba reakcji w godzinę. Standard czy Rapid custom category?
9. Jak zatwierdzać wywołanie narzędzia przez człowieka przed jego wykonaniem?
10. Czy automatyczne safety evaluations zastępują manualny red teaming?
11. Jakie są udokumentowane ograniczenia AI Gateway dla MCP?
