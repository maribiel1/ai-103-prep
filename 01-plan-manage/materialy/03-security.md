# Bezpieczeństwo rozwiązań AI

> Domena 1 · 25–30% · Tydzień 2 · [notatki własne →](../03-security.md)
> Stan: 16.08.2026

Punkt ze skills measured:

- Configure security, including managed identity, private networking, keyless credentials, and role policies

**Zasada nadrzędna na egzaminie:** jeśli odpowiedź zawiera klucz API w konfiguracji aplikacji,
to prawie na pewno jest błędna. Domyślny kierunek to managed identity + Entra ID.

---

## 1. Managed identity

### System-assigned vs user-assigned

| | System-assigned | User-assigned |
|---|---|---|
| Cykl życia | związany z zasobem — ginie razem z nim | niezależny zasób Azure |
| Przypisanie | do jednego zasobu | do wielu usług |
| Kiedy | prosty przypadek, jeden zasób | wiele usług ma dzielić tę samą tożsamość, tożsamość ma przetrwać zasób |

### Wzorzec użycia

1. Włącz managed identity na usłudze wywołującej (lub na projekcie Foundry)
2. Nadaj tej tożsamości rolę RBAC **na zasobie docelowym** (np. `Storage Blob Data Contributor`)
3. Żadnych kluczy ani connection stringów

**Wymóg techniczny:** zasób Foundry musi mieć skonfigurowaną **custom subdomain**, inaczej
uwierzytelnianie tokenowe nie zadziała.

### Tożsamość agenta — osobna warstwa

To jest nieoczywiste i warte zapamiętania. Managed identity projektu **uwierzytelnia „blueprint"
agenta w Entra ID** (federated credential) — ale to **osobna agent identity** (service principal)
musi mieć nadane role RBAC na zasobie docelowym.

Rekomendowany typ poświadczeń dla blueprintu w produkcji: **Federated Credential (Managed Identity)**
— bez przechowywanych sekretów, automatyczna rotacja.

```bash
az role assignment create \
  --assignee "<agentIdentityId>" \
  --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<acct>"
```

### Audience per usługa docelowa

Zły audience = błąd uwierzytelniania **mimo poprawnych ról RBAC**. To jest podstępny scenariusz
diagnostyczny.

| Usługa docelowa | Audience |
|---|---|
| Storage | `https://storage.azure.com` |
| Logic Apps | `https://logic.azure.com` |
| Cosmos DB | `https://cosmos.azure.com` |
| Microsoft Graph | `https://graph.microsoft.com` |
| Key Vault | `https://vault.azure.net` |

**Źródła:**
[authentication-authorization-foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry) (akt. 12.05.2026) ·
[agent-identity](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-identity)

## 2. Keyless / Entra ID

### Scope tokenu — zapamiętaj tę zmianę

```
https://ai.azure.com/.default
```

Potwierdzone na trzech niezależnych stronach dokumentacji. **Poprzednio było**
`https://cognitiveservices.azure.com/.default` — starsze materiały i tutoriale podają tę starą
wartość i przez to nie zadziałają.

**Rola wymagana do inferencji:** `Cognitive Services User` na poziomie zasobu Foundry.
Propagacja uprawnień do 5 minut — pamiętaj o tym przy diagnozie „nadałem rolę, nadal 403".

### Wzorzec rekomendowany

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(),
    "https://ai.azure.com/.default",
)

client = OpenAI(
    base_url="https://<resource>.openai.azure.com/openai/v1/",
    api_key=token_provider,          # nie klucz, tylko provider tokenu
)

response = client.responses.create(model="<deployment-name>", input="...")
```

Wariant bezpośredni:

```python
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential()
token = credential.get_token("https://ai.azure.com/.default")
headers = {"Authorization": f"Bearer {token.token}"}
```

### Wyłączenie kluczy API na zasobie

Właściwość zasobu: **`disableLocalAuth`**.

```bicep
resource account 'Microsoft.CognitiveServices/accounts@2023-05-01' = {
  name: accountName
  properties: {
    customSubDomainName: accountName
    disableLocalAuth: true          // ← twarde wyłączenie uwierzytelniania kluczem
  }
}
```

```powershell
Set-AzCognitiveServicesAccount -ResourceGroupName "my-rg" -Name "my-resource" -DisableLocalAuth $true
```

To jest konkretna odpowiedź na pytanie *„polityka firmy zabrania kluczy API — jak to wymusić
technicznie, a nie tylko proceduralnie"*.

**Źródła:**
[configure-entra-id](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id) (akt. 18.05.2026) ·
[endpoints](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/endpoints) (akt. 01.08.2026)

## 3. Role RBAC

### Role zostały przemianowane

Cytat z dokumentacji: *"The Foundry RBAC roles were recently renamed. **Foundry User**, **Foundry
Owner**, **Foundry Account Owner**, and **Foundry Project Manager** were previously named Azure AI
User, Azure AI Owner, Azure AI Account Owner, and Azure AI Project Manager. You might still see the
previous names in some places while the rename rolls out. The role IDs and core permissions are
unchanged by the rename."*

### Role wbudowane Foundry

| Rola | Co daje |
|---|---|
| **Foundry Agent Consumer** | wyłącznie interakcja z endpointem agenta — najmniejsze uprawnienia dla konsumentów |
| **Foundry User** | Reader na projekt/zasób + data actions do budowy i testowania agentów + dostęp do endpointu; **least-privilege dla developerów** |
| **Foundry Project Manager** | Foundry User + tworzenie projektów + warunkowe nadawanie roli Foundry User + **publikowanie agentów** |
| **Foundry Account Owner** | pełne zarządzanie zasobem i projektami (**control plane**), zarządzanie modelami; **BRAK dostępu do build/develop (data plane)** |
| **Foundry Owner** | suma wszystkiego — control plane + data plane |

Rozróżnienie **control plane vs data plane** między Account Owner a User jest tu kluczowe
i chętnie testowane.

### Czego NIE używać

- **Azure AI Developer** — dotyczy Azure ML workspace. Dokumentacja wprost: *"For Foundry project
  access, use the Foundry User or Foundry Owner roles instead."* Osobna strona dodaje:
  *„Azure AI Developer role is insufficient — scoped to Azure ML and hubs, not Foundry project resources."*
- **Cognitive Services Contributor / User** — dokumentacja rbac-foundry: *"Don't use Cognitive
  Services roles — designed for AI Services, not Foundry"*. Wyjątek: `Cognitive Services User` jest
  dopuszczalny przy bezpośrednim dostępie do endpointu na poziomie konta (patrz sekcja 2).

### Minimalne role dla konkretnych czynności

| Czynność | Wymagana rola |
|---|---|
| Tworzenie projektów | Foundry Project Manager lub Foundry Owner |
| Deploy modeli standard | Foundry Account Owner lub Foundry Owner |
| Fine-tuning | **data plane (Foundry User) + control plane (Foundry Account Owner)** albo sam Foundry Owner |
| Tworzenie agenta (`.../agents/write`) | Foundry User, Project Manager, Owner — **NIE**: Owner (Azure), Contributor, Account Owner |
| Interakcja z agentem (Responses API) | Foundry Agent Consumer i wyżej |
| Publikowanie agentów | Foundry Project Manager (minimum) |
| Odczyt/zapis connections | Foundry Account Owner |

### Dwie pułapki

**Telemetria agentów** — role Foundry **nie dają** dostępu do telemetrii. Potrzebny
`Monitoring Reader` (Application Insights) lub `Log Analytics Reader`.

**Delegacja tożsamości użytkownika** (`x-ms-user-identity`) wymaga **custom role** z DataAction:

```
Microsoft.CognitiveServices/accounts/AIServices/agents/endpoints/UserIdentityImpersonation/action
```

Tej akcji **nie ma w żadnej roli wbudowanej**.

**Domyślny setup dla nowego developera:** nadać `Foundry User` **zarówno użytkownikowi, jak
i managed identity projektu**, na zasobie Foundry.

> ⚠️ **NIEZWERYFIKOWANE:** dokładne GUID-y ról Foundry User i Foundry Project Manager pochodzą
> ze źródeł trzecich, nie z learn.microsoft.com. Nie ucz się GUID-ów — ucz się nazw i zakresów.

**Źródła:**
[rbac-foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry) (akt. 02.06.2026) ·
[hosted-agent-permissions](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-permissions) (akt. 29.06.2026) ·
[built-in-roles/ai-machine-learning](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/ai-machine-learning) (akt. 01.07.2026)

## 4. Private networking

### Private endpoints (ruch przychodzący)

Prywatne strefy DNS:

| Zasób | Strefa |
|---|---|
| Foundry / account | `privatelink.cognitiveservices.azure.com`, `privatelink.openai.azure.com`, `privatelink.services.ai.azure.com` |
| AI Search | `privatelink.search.windows.net` |
| Cosmos DB | `privatelink.documents.azure.com` |
| Storage | `privatelink.blob.core.windows.net` |

DNS forwarder wskazuje na Azure DNS: **`168.63.129.16`**.

**Public Network Access (PNA):** `Disabled` (tylko private endpoint) lub
`Enabled from selected IP addresses`.

### VNet Injection (ruch wychodzący, dla Agent Service)

| Parametr | Wartość |
|---|---|
| Delegacja subnetu | **`Microsoft.App/environments`** |
| Rozmiar subnetu zalecany | `/24` |
| Rozmiar minimalny | **`/27`** |
| Współdzielenie | każdy zasób Foundry wymaga **dedykowanego** subnetu agenta; VNet może być współdzielony |

**Standard Setup (network-injected)** — Microsoft tworzy automatycznie: VNet `192.168.0.0/16`,
subnet agenta `192.168.0.0/24`, subnet private endpoint `192.168.1.0/24`.

**BYO VNet** — dostarczasz własny Storage, AI Search i Cosmos DB, i **musisz ręcznie utworzyć
private endpointy** do nich (nie powstają automatycznie).

### Ograniczenia — warto znać, bo z nich robi się pytania

- **Nie można zmienić konfiguracji VNet injection po wdrożeniu** — wymaga redeploymentu
- Workflow Agents: inbound OK, **outbound VNet injection niewspierany**
- Hosted Agents z prywatnym ACR: **tylko projekty utworzone po 25.06.2026**; starsze wymagają
  publicznie dostępnego ACR
- Code Interpreter w private BYO setup: **upload/download plików niewspierany**
- AI Gateway (APIM) tworzony domyślnie jako publiczny — trzeba skonfigurować osobno
- Bing Search grounding — ograniczony regionalnie

**Narzędzia agenta a sieć izolowana:**

| Wspierane | Niewspierane („under development") |
|---|---|
| MCP (private), AI Search, Code Interpreter, Function Calling, OpenAPI Tool, Azure Functions, A2A | **Logic Apps, Browser Automation, Computer Use** |

Bing Grounding / Websearch — tylko przez endpoint publiczny. Fabric IQ — częściowo.

**Role potrzebne przy BYO VNet:** Foundry Account Owner (subskrypcja), Role Based Access
Administrator lub Owner, Foundry User (dla zespołu), **Network Contributor na VNet**,
Contributor/Owner na zasobie Foundry.

> ⚠️ **NIEZWERYFIKOWANE:** nie znaleziono dokumentacji **Network Security Perimeter (NSP)**
> w kontekście Foundry. Obecny model to Private Link + flaga PNA.

**Źródła:**
[configure-private-link](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link) (akt. 14.08.2026) ·
[agents/how-to/virtual-networks](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks) (akt. 26.06.2026)

## 5. Connections i przechowywanie poświadczeń

- Domyślnie Foundry przechowuje dane połączeń w **zarządzanym Azure Key Vault**, niewidocznym
  w Twojej subskrypcji
- Można podłączyć **własny (BYO) Key Vault** przez connection

**Ograniczenia BYO Key Vault:**

- tylko **jedno** połączenie Key Vault na zasób Foundry naraz
- nie można usunąć połączenia Key Vault, jeśli istnieją inne połączenia
- **migracja sekretów niewspierana** — połączenia trzeba odtworzyć po podłączeniu Key Vault
- **usunięcie Key Vault psuje zasób Foundry**

**Metody uwierzytelniania połączeń:** Microsoft Entra ID (identity-based) · API Key ·
metody specyficzne dla usługi.

> ⚠️ **NIEZWERYFIKOWANE:** nie znaleziono jednoznacznej definicji terminu „credential-less" /
> „identity-based connections" w dokumentacji. Dokumentacja mówi ogólnie o autoryzacji przez
> Entra ID zamiast klucza.

**Źródło:** [connections-add](https://learn.microsoft.com/en-us/azure/foundry/how-to/connections-add)

## 6. Tożsamość agenta i kontrola dostępu do narzędzi

### Mechanizm runtime — wymiana tokenów

1. Blueprint agenta uwierzytelnia się w Entra ID własnymi poświadczeniami OAuth
2. Entra ID wydaje token dla konkretnej **agent identity**
3. Agent Service żąda nowego tokenu ze scope/audience usługi docelowej
4. Token trafia do narzędzia; usługa docelowa waliduje token i sprawdza RBAC

### Dwa rodzaje tożsamości — najważniejsza rzecz w tej sekcji

| Scenariusz | Tożsamość | Cykl życia |
|---|---|---|
| Agent **niepublikowany** (dev) | współdzielona tożsamość projektu (`agentIdentityId`) | dzielona przez wszystkie agenty w projekcie |
| Agent **opublikowany** | **odrębna tożsamość (service principal)** | tworzona przy publikacji |

> ⚠️ **Przy publikacji role RBAC trzeba nadać od nowa.** Nowa tożsamość **nie dziedziczy**
> uprawnień tożsamości współdzielonej projektu. To jest odpowiedź na scenariusz „działało
> w playground, po publikacji przestało".

**Domyślny dostęp hosted agenta bez dodatkowej konfiguracji:** inferencja modelu przez endpoint
projektu + odczyt/zapis sesji. Wszystko inne wymaga jawnego nadania uprawnień — gdy agent używa
narzędzi sięgających do zasobów zewnętrznych, odwołuje się do danych spoza projektu, albo wywołuje
endpoint na poziomie konta.

**Governance narzędzi MCP przez AI Gateway (Preview)** — pojedynczy kontrolowany punkt wejścia
przez Azure API Management: uwierzytelnianie, rate limiting, IP filtering, audit logging, routing.
Szczegóły w [`05-responsible-ai.md`](05-responsible-ai.md), sekcja 7.

## 7. Szyfrowanie, baseline, rezydencja danych

### CMK (Customer-Managed Keys)

Szyfruje dane w spoczynku: artefakty projektu, przesłane pliki, dane ewaluacji.

**Wymagania:**

- Key Vault lub Managed HSM w **tym samym regionie** co Foundry
- **soft-delete + purge protection** włączone
- system- lub user-assigned managed identity
- rola **`Key Vault Crypto User`** (Azure RBAC) lub uprawnienia `wrapKey`/`unwrapKey`
  (access policies); dla Managed HSM: `Managed HSM Crypto User`

**Trzy fakty, które warto zapamiętać:**

1. Dostępność CMK jest **ograniczona regionalnie** (pojemność infrastruktury Azure AI Search)
2. **Migracja z kluczy Microsoft na CMK jest nieodwracalna**
3. Utrata dostępu do klucza = dane niedostępne do czasu przywrócenia klucza

**Źródło:** [encryption-keys-portal](https://learn.microsoft.com/en-us/azure/foundry/concepts/encryption-keys-portal) (akt. 19.06.2026)

### Security baseline

Kluczowe punkty: VNet + Private Link · Entra ID domyślnie dla data plane · least privilege ·
TLS w tranzycie domyślnie · szyfrowanie w spoczynku kluczami Microsoft domyślnie,
**CMK wspierane ale nie domyślne**.

**Udokumentowane braki:** Foundry **nie ma** natywnych narzędzi do klasyfikacji danych wrażliwych
ani DLP — dokumentacja zaleca izolację sieciową jako kontrolę kompensacyjną. Foundry **nie ma**
natywnego backupu — trzeba włączyć Azure Backup na kontach Storage.

> ⚠️ Strona baseline ma datę **25.02.2025** — jest wyraźnie starsza niż reszta materiału i sprzed
> pełnego rebrandingu. Traktuj ją ostrożnie, zwłaszcza w kwestiach nazewnictwa.

**Źródło:** [azure-ai-foundry-security-baseline](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/azure-ai-foundry-security-baseline) (akt. 25.02.2025)

> ⚠️ **NIEZWERYFIKOWANE:** nie znaleziono dedykowanej strony o data residency dla Foundry ani
> strony Well-Architected Framework dla Foundry. Rezydencja danych jest opisana pośrednio przez
> typy deploymentu — patrz [`02-infrastruktura-deployment.md`](02-infrastruktura-deployment.md), sekcja 3.

---

## Pytania, na które powinieneś umieć odpowiedzieć

1. Polityka zabrania kluczy API. Jak wymusić to technicznie na poziomie zasobu?
2. Jaki jest aktualny scope tokenu? Dlaczego stary tutorial nie zadziała?
3. Developer ma tworzyć i testować agentów, nic więcej. Która rola?
4. Ktoś ma Foundry Account Owner i nie może utworzyć agenta. Dlaczego to poprawne zachowanie?
5. Fine-tuning wymaga dwóch ról — których i dlaczego?
6. Agent działał w playground, po publikacji błędy uprawnień. Co się stało?
7. Role RBAC poprawne, a agent nie dostaje się do Storage. Co jeszcze sprawdzić?
8. Minimalny rozmiar subnetu dla VNet injection? Jaka delegacja?
9. Trzy rzeczy, które musisz wiedzieć o CMK przed włączeniem.
10. Zespół chce zmienić konfigurację VNet działającego środowiska agenta. Co im powiesz?
