# AI-103 — Developing AI Apps and Agents on Azure

Folder przygotowawczy. Plan 8-tygodniowy, ~8–10 h/tydzień.
Kontekst ścieżki: [`../certyfikacje-fabric-azure-ai-notatka-startowa.md`](../certyfikacje-fabric-azure-ai-notatka-startowa.md)
Poprzedni etap: [`../dp-700-prep/`](../dp-700-prep/)

> **Zakres zweryfikowany 16.08.2026** na oficjalnym study guide.
> Skills measured obowiązujące **od 16.04.2026**, strona ostatnio aktualizowana **14.04.2026**.
> Certyfikat **nie jest już w statusie beta**. Sprawdź datę ponownie przed startem nauki —
> jeśli się zmieniła, przejrzyj różnice w skills measured.

## Fakty egzaminacyjne

| | |
|---|---|
| Pełna nazwa | Developing AI Apps and Agents on Azure |
| Certyfikat | Microsoft Certified: Azure AI Apps and Agents Developer Associate |
| Poziom | Associate |
| Czas | 120 min |
| Próg zaliczenia | 700/1000 |
| Koszt | zależny od kraju — sprawdzić przy rezerwacji (orientacyjnie ~$165) |
| Prerekwizyty formalne | Brak |
| Zalecane | Python, znajomość generative AI i usług Azure |
| Ważność | 1 rok, darmowe odnowienie online |
| Practice assessment | ✅ Dostępny (AI Skills Navigator) — patrz `resources/links.md` |

**Kontekst:** AI-102 wygasł 30.06.2026. AI-103 to jego następca, ale **nie jest to ta sama
treść w nowym opakowaniu** — egzamin jest zorganizowany wokół Microsoft Foundry jako jednolitej
platformy, a nie usługa-po-usłudze jak AI-102. Materiały do AI-102 są tylko częściowo przydatne.

**Po co ten egzamin w Twojej ścieżce:** AI-103 jest na liście certyfikatów Associate
odblokowujących **AB-100** (Expert). To jedyny prerekwizyt, jakiego potrzebujesz.

## Wagi domen

| Domena | Waga | Katalog |
|---|---|---|
| 1. Plan and manage an Azure AI solution | 25–30% | [`01-plan-manage/`](01-plan-manage/) · 📘 [opracowanie](01-plan-manage/materialy/) |
| 2. Implement generative AI and agentic solutions | 30–35% | [`02-genai-agents/`](02-genai-agents/) |
| 3. Implement computer vision solutions | 10–15% | [`03-computer-vision/`](03-computer-vision/) |
| 4. Implement text analysis solutions | 10–15% | [`04-text-analysis/`](04-text-analysis/) |
| 5. Implement information extraction solutions | 10–15% | [`05-information-extraction/`](05-information-extraction/) |

**Domeny 1 + 2 to 55–65% egzaminu.** Tam idzie większość czasu. Domeny 3–5 są mniejsze,
ale każda ma po 10–15% — razem 30–45%, więc nie da się ich pominąć.

## Jak ten egzamin różni się od DP-700

Warto to sobie uświadomić przed startem, bo strategia nauki jest inna.

| | DP-700 | AI-103 |
|---|---|---|
| Twoje tło | duże pokrycie (data engineering) | małe pokrycie — obszar nowy |
| Charakter pytań | wybór narzędzia w scenariuszu | wybór narzędzia **+ realna znajomość SDK i kodu** |
| Python | prawie nieobecny | zalecany explicite, obecny w pytaniach |
| Dokumentacja na egzaminie | tak (split-screen) | zweryfikować przy rezerwacji |
| Ryzyko | pułapki Fabric vs Synapse | całe obszary bez punktu zaczepienia (vision, speech) |

Konsekwencja: **więcej czasu na kod, mniej na czytanie**. Notatka „wiem, że Foundry to potrafi"
nie wystarczy — trzeba wiedzieć, jak to wywołać.

## Struktura folderu

```
ai-103-prep/
├── README.md                    ← plan, harmonogram, checklisty
├── 01-plan-manage/              ← dobór usług, infrastruktura, security, responsible AI
├── 02-genai-agents/             ← RAG, agenci, multi-agent, ewaluacja, observability
├── 03-computer-vision/          ← generowanie obrazu/wideo, multimodal understanding
├── 04-text-analysis/            ← analiza tekstu, tłumaczenie, speech
├── 05-information-extraction/   ← retrieval, grounding, Content Understanding, OCR
├── labs/                        ← hands-on w Foundry, kod w Pythonie
├── notes/                       ← słownik Foundry, pułapki, cheatsheet
├── questions/                   ← bank pytań per domena
└── resources/                   ← linki, śledzenie postępu
```

## Harmonogram 8-tygodniowy

Daty zakładają start **05.10.2026** — czyli po oknie egzaminacyjnym DP-700.
Jeśli DP-700 przesunie się w czasie, przesuń cały blok.

Dlaczego 8 tygodni, a nie 6 jak przy DP-700: ten obszar nie ma pokrycia w Twoim
dotychczasowym doświadczeniu, a domeny 3–5 (vision, speech, extraction) to materiał
budowany od zera.

### Tydzień 1 (05.10 – 11.10) — Foundry: model pojęciowy

**Cel:** rozumiesz, czym jest Foundry jako platforma i jak się w niej poruszać.

- [ ] Subskrypcja Azure gotowa, limity i budżet ustawione (⚠️ patrz sekcja „Koszty" niżej)
- [ ] Foundry: projekt, hub, deploymenty, katalog modeli — model pojęciowy całości
- [ ] Foundry SDK w Pythonie: instalacja, uwierzytelnienie, pierwsze wywołanie modelu
- [ ] Dobór modelu do zadania: LLM vs small language model vs multimodal vs Foundry Tools
- [ ] `01-plan-manage/01-wybor-uslug-i-modeli.md`
- [ ] **Lab L1:** projekt Foundry + deployment modelu + wywołanie z Pythona

### Tydzień 2 (12.10 – 18.10) — Domena 1: infrastruktura, bezpieczeństwo, koszty

**Cel:** umiesz zaprojektować i zabezpieczyć środowisko, nie tylko wywołać model.

- [ ] Projektowanie infrastruktury Azure pod AI, opcje deploymentu
- [ ] Integracja projektów Foundry z CI/CD
- [ ] Security: managed identity, private networking, keyless credentials, role policies
- [ ] Quoty, skalowanie, rate limits, koszt — model rozliczeniowy
- [ ] Monitoring: wydajność modelu, drift, safety events, jakość groundingu
- [ ] `01-plan-manage/02-infrastruktura-deployment.md`, `03-security.md`, `04-monitoring-koszty.md`
- [ ] **Lab L2:** managed identity zamiast klucza API — uwierzytelnienie bez sekretu w kodzie

### Tydzień 3 (19.10 – 25.10) — Domena 1 domknięcie: Responsible AI

**Cel:** responsible AI jako konfiguracja i instrumentacja, nie jako deklaracja.

- [ ] Safety filters, guardrails, wykrywanie ryzyka, moderacja treści
- [ ] Ewaluatory, safety evaluations, narzędzia wyjaśniające
- [ ] Audyt: trace logging, provenance metadata, approval workflows
- [ ] Governance zachowania agenta: oversight modes, constraints, tool-access controls
- [ ] `01-plan-manage/05-responsible-ai.md`
- [ ] **Lab L3:** filtr bezpieczeństwa + ewaluator na własnym prompcie
- [ ] ✅ **Checkpoint:** `questions/domain-1.md`

### Tydzień 4 (26.10 – 01.11) — Domena 2, część 1: generative AI i RAG

**Cel:** RAG od zera, bez kopiowania cudzego notebooka.

- [ ] Deployment i konsumpcja modeli: LLM, small, code, multimodal
- [ ] RAG w aplikacji — pełny przepływ, nie tylko koncept
- [ ] Workflow z narzędziami, multistep reasoning
- [ ] Ewaluacja modeli i aplikacji: fabrykacje, relevance, jakość, bezpieczeństwo
- [ ] Integracja przez Foundry SDK i konektory
- [ ] `02-genai-agents/01-generative-apps.md`, `02-rag.md`
- [ ] **Lab L4:** RAG end-to-end na własnym zbiorze dokumentów

### Tydzień 5 (02.11 – 08.11) — Domena 2, część 2: agenci

**Cel:** największa i najważniejsza część egzaminu — i pomost do AB-100.

- [ ] Definicja agenta: role, cele, conversation tracking, schematy narzędzi
- [ ] Function calling, pamięć konwersacji, integracja retrieval
- [ ] Narzędzia agenta: API, knowledge stores, search, Content Understanding, własne funkcje
- [ ] **Multi-agent orchestration** — kluczowe, wraca na AB-100
- [ ] Workflow autonomiczne i semi-autonomiczne, safeguardy, approval flow
- [ ] Monitoring agentów, ewaluacja zachowania, analiza błędów
- [ ] `02-genai-agents/03-agenci-podstawy.md` → `05-agent-observability.md`
- [ ] **Lab L5:** agent z function calling · **Lab L6:** rozwinięcie do multi-agent

### Tydzień 6 (09.11 – 15.11) — Domena 2 domknięcie + Domena 5

**Cel:** optymalizacja generacji i pipeline'y groundingu.

- [ ] Prompt engineering, parametry modelu, reflection, self-critique, chain-of-thought eval
- [ ] Observability: tracing, token analytics, safety signals, latency breakdown
- [ ] Orkiestracja wielu modeli i przepływów hybrydowych (LLM + reguły)
- [ ] Ingest i indeksowanie treści: dokumenty, obrazy, audio, wideo
- [ ] Semantic / hybrid / vector search do groundingu
- [ ] Enrichment: skille wbudowane i własne
- [ ] Content Understanding: analizatory, wyjścia strukturalne i markdown
- [ ] `02-genai-agents/06-optymalizacja-observability.md`, cały `05-information-extraction/`
- [ ] **Lab L7:** pipeline OCR → indeks → RAG
- [ ] ✅ **Checkpoint:** `questions/domain-2.md`

### Tydzień 7 (16.11 – 22.11) — Domeny 3 i 4: vision, text, speech

**Cel:** obszary bez punktu zaczepienia w Twoim doświadczeniu — dlatego osobny tydzień.

- [ ] Generowanie obrazów i wideo z promptów i mediów referencyjnych
- [ ] Edycja obrazu: inpainting, maski, modyfikacje promptem; edycja wideo
- [ ] Multimodal understanding: captioning, QA na materiale wizualnym, alt-text, analiza wideo
- [ ] Content Understanding dla wizji: tryb single-task i pro-mode
- [ ] Responsible AI dla treści multimodalnych — w tym **indirect prompt injection przez tekst
      osadzony w obrazie** (nieoczywiste, warto zapamiętać)
- [ ] Analiza tekstu: encje, tematy, podsumowania, wyjście JSON, sentyment, treści wrażliwe
- [ ] Tłumaczenie: Azure Translator vs przepływy LLM
- [ ] Speech: STT, TTS, mowa jako modalność agenta, custom speech models, tłumaczenie mowy
- [ ] Cały `03-computer-vision/` i `04-text-analysis/`
- [ ] **Lab L8:** generowanie i edycja obrazu · **Lab L9:** agent głosowy STT→LLM→TTS
- [ ] ✅ **Checkpoint:** `questions/domain-3-4-5.md`

### Tydzień 8 (23.11 – 29.11) — Powtórka i symulacja

- [ ] Practice assessment przebieg 1 → analiza błędów → uzupełnienie luk
- [ ] Practice assessment przebiegi 2 i 3, cel >80% stabilnie
- [ ] Exam sandbox — poznanie interfejsu egzaminu
- [ ] Przegląd `notes/exam-traps.md` i `notes/slownik-foundry.md`
- [ ] `notes/cheatsheet.md` dzień przed

**Okno egzaminacyjne: 30.11 – 06.12.2026.** Termin rezerwować najpóźniej w tygodniu 6.

## Koszty — przeczytaj przed pierwszym labem

W odróżnieniu od DP-700 (trial Fabric za darmo) **laby AI-103 realnie kosztują**: wywołania
modeli, generowanie obrazów i wideo, indeksy wektorowe, transkrypcja mowy.

- [ ] Budget alert na subskrypcji ustawiony przed pierwszym labem
- [ ] Preferować małe modele do nauki mechaniki, duże tylko gdy testujesz jakość
- [ ] Generowanie wideo i pro-mode Content Understanding to najdroższe pozycje — planować świadomie
- [ ] Usuwać deploymenty i indeksy po zakończeniu laba (nie tylko zatrzymywać)
- [ ] Sprawdzić dostępność darmowych tierów dla usług, których używasz

## Zasady pracy

- **Kod, nie notatki.** Ten egzamin zakłada Pythona. Notatka „Foundry to potrafi" nie przechodzi
  — musisz wiedzieć, którą metodą to wywołać. Każdy temat kończy działający fragment kodu.
- **Notatki własnymi słowami**, jak przy DP-700.
- **Każdy temat kończy pytanie kontrolne** dopisane do `questions/`.
- **Uwaga na tempo zmian.** Foundry zmienia się szybciej niż Fabric — nazwy usług, SDK
  i sygnatury metod. Materiał starszy niż kilka miesięcy weryfikuj w dokumentacji, zanim się
  go nauczysz. Dotyczy to zwłaszcza tutoriali i kursów wideo.
- **Buduj pod AB-100.** Multi-agent orchestration, MCP, A2A, responsible AI i observability wracają
  na egzaminie Expert. Notatki z domeny 2 pisz tak, żeby dały się ponownie wykorzystać.

## Postęp

| Tydzień | Zakres | Godziny | Status |
|---|---|---|---|
| 1 | Foundry — model pojęciowy | | ☐ |
| 2 | Infrastruktura, security, koszty | | ☐ |
| 3 | Responsible AI | | ☐ |
| 4 | Generative AI i RAG | | ☐ |
| 5 | Agenci i multi-agent | | ☐ |
| 6 | Optymalizacja + information extraction | | ☐ |
| 7 | Vision, text, speech | | ☐ |
| 8 | Powtórka i practice assessments | | ☐ |

| Practice assessment | Data | Wynik | Słabe obszary |
|---|---|---|---|
| Przebieg 1 | | | |
| Przebieg 2 | | | |
| Przebieg 3 | | | |
