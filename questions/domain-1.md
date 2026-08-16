# Bank pytań — Domena 1: Plan and manage an Azure AI solution (25–30%)

Format: pytanie scenariuszowe + własna odpowiedź + weryfikacja w dokumentacji.
Dopisuj pytanie po każdym przerobionym temacie.

---

## Zalążki do rozpisania

### S1 — Dobór modelu
Aplikacja klasyfikuje 50 tys. krótkich zgłoszeń dziennie do jednej z ośmiu kategorii.
LLM, small language model, czy fine-tuning? Co przesądza i przy jakiej zmianie wymagań
decyzja się odwraca?

**Moja odpowiedź:**

**Weryfikacja:**

---

### S2 — Uwierzytelnienie bez sekretu
Aplikacja w App Service ma wołać model w Foundry. Polityka firmy zakazuje trzymania
kluczy API gdziekolwiek w kodzie i konfiguracji. Co konfigurujesz?

**Moja odpowiedź:**

**Weryfikacja:**

---

### S3 — Rate limit
Aplikacja produkcyjna zaczyna dostawać błędy przy szczytowym ruchu. Jakie masz opcje,
uszeregowane od najtańszej do najdroższej, i jaki jest koszt uboczny każdej?

**Moja odpowiedź:**

**Weryfikacja:**

---

### S4 — Grounding się psuje
Odpowiedzi asystenta były trafne, od miesiąca coraz częściej mijają się z dokumentacją,
choć model i prompt się nie zmieniły. Lista hipotez i sposób weryfikacji każdej.

**Moja odpowiedź:**

**Weryfikacja:**

---

### S5 — Responsible AI jako konfiguracja
Wymaganie: agent nie może samodzielnie wykonywać operacji nieodwracalnych, a każda taka
próba ma zostawić ślad audytowy. Co konkretnie konfigurujesz?

**Moja odpowiedź:**

**Weryfikacja:**

---

### S6 — CI/CD
Zespół chce, by zmiany w konfiguracji agenta przechodziły przez review i trafiały na
produkcję automatycznie. Jak podpiąć projekt Foundry pod pipeline?

**Moja odpowiedź:**

**Weryfikacja:**

---

## Moje pytania

_(dopisuj tutaj po każdym temacie)_
