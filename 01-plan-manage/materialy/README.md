# Materiały — Domena 1: Plan and manage an Azure AI solution (25–30%)

Opracowanie merytoryczne do pięciu tematów domeny 1. **To jest materiał do nauki, nie Twoje notatki** —
pliki tematyczne poziom wyżej (`../01-wybor-uslug-i-modeli.md` itd.) zostają nietknięte,
tam piszesz własnymi słowami.

## Jak z tego korzystać

1. Czytasz opracowanie z tego folderu
2. Robisz lab
3. Piszesz własną notatkę w pliku tematycznym poziom wyżej — **bez zaglądania tutaj**
4. Porównujesz, uzupełniasz luki

Krok 3 jest tym, który buduje pamięć. Bez niego to tylko czytanie.

## Spis

| Plik | Temat | Tydzień |
|---|---|---|
| [01-wybor-uslug-i-modeli.md](01-wybor-uslug-i-modeli.md) | Katalog modeli, typy modeli, Foundry Tools, dobór usług, retrieval, agent memory/tools | 1 |
| [02-infrastruktura-deployment.md](02-infrastruktura-deployment.md) | Resource/project, architektura, typy deploymentu, CI/CD, SDK, cykl życia wersji | 2 |
| [03-security.md](03-security.md) | Managed identity, keyless auth, role RBAC, private networking, connections, tożsamość agenta | 2 |
| [04-monitoring-koszty.md](04-monitoring-koszty.md) | Quoty i TPM/RPM, PTU, koszty i caching, metryki, observability, safety events | 2 |
| [05-responsible-ai.md](05-responsible-ai.md) | Guardrails, Content Safety, ewaluatory, red teaming, tracing, governance agentów | 3 |

---

## ⚠️ Przeczytaj to najpierw — stan materiału

**Zebrane 16.08.2026** z dokumentacji Microsoft Learn. Wszystkie twierdzenia mają podane źródło.

### Nazewnictwo zmieniło się i nadal się zmienia

To jest największa pułapka w tym materiale. Aktualny stan:

| Stara nazwa | Aktualna nazwa |
|---|---|
| Azure AI Studio → Azure AI Foundry | **Microsoft Foundry** |
| Azure AI Services / Cognitive Services | **Foundry Tools** |
| Azure OpenAI Service (jako katalog modeli) | **Foundry Models** |
| Azure AI User / Owner / Account Owner / Project Manager | **Foundry User / Owner / Account Owner / Project Manager** |

Typ zasobu Azure pod spodem to **nadal** `Microsoft.CognitiveServices/accounts` (kind: `AIServices`) —
to nie zmieniło się mimo trzech zmian nazwy produktu.

Dokumentacja jest niespójna: część stron nadal siedzi pod `/azure/ai-foundry/...`, część już pod
`/azure/foundry/...`, a strony z sufiksem `?view=foundry-classic` opisują stary model hub-based.
Linki w tych plikach prowadzą do wersji, którą udało się zweryfikować.

### Daty wycofań, o których musisz wiedzieć

| Data | Co |
|---|---|
| 30.05.2026 | Retirement pakietu `azure-ai-inference` (część źródeł podaje 26.08.2026 — patrz uwaga w pliku 02) |
| **26.08.2026** | **Sunset Assistants API** → Responses API / Foundry Agent Service |
| 15.07.2026 | Wygaśnięcie preview API Content Understanding `2024-12-01-preview` i `2025-05-01-preview` → GA `2025-11-01` |

### Czego tu nie ma

Materiał oznacza jawnie miejsca, których **nie udało się potwierdzić** w dokumentacji — szukaj
znacznika **⚠️ NIEZWERYFIKOWANE**. Nie zgadywałem. Jeśli coś jest tak oznaczone, sprawdź sam
przed egzaminem albo potraktuj jako lukę w dokumentacji Microsoftu (część z tych rzeczy
naprawdę nie jest nigdzie opisana).

### Co zostało zweryfikowane podwójnie

Dwanaście kluczowych twierdzeń przeszło osobną kontrolę adwersaryjną (próbę obalenia w dokumentacji).
Jedenaście potwierdzono cytatem, jedno okazało się błędne i zostało poprawione:

| Twierdzenie | Wynik |
|---|---|
| Scope tokenu `https://ai.azure.com/.default` | ✅ potwierdzone |
| Nazwy ról Foundry (rebranding) | ✅ potwierdzone |
| Prompt → HTTP 400, completion → 200 z `finish_reason` | ✅ potwierdzone |
| Wyższy próg = mniej restrykcyjne filtrowanie | ✅ potwierdzone |
| Guardrail agenta nadpisuje guardrail modelu | ✅ potwierdzone cytatem *"fully overrides"* |
| Assistants API retirement 26.08.2026 | ✅ potwierdzone |
| `versionUpgradeOption` tylko dla Standard, PTU ręcznie | ✅ potwierdzone |
| Prompt caching min. 1024 tokeny, PTU do 100% | ✅ potwierdzone |
| Cosmos DB min. 3000 RU/s, 5 kontenerów | ✅ potwierdzone |
| Delegacja `Microsoft.App/environments`, min. `/27` | ✅ potwierdzone |
| Skale ewaluatorów (0–7 niżej lepiej / 1–5 wyżej lepiej) | ✅ potwierdzone |
| **Format endpointu projektu** | ❌ **poprawione** — patrz plik 02, sekcja 6 |

### Preview vs GA

Bardzo dużo funkcji w tym obszarze jest w statusie Preview i status ten zmienia się z miesiąca
na miesiąc. Oznaczyłem stan na 16.08.2026. **Przed egzaminem zweryfikuj ponownie** — Microsoft
pyta głównie o GA, ale dopuszcza pytania o Preview „if commonly used".
