# Labs — praktyka hands-on

AI-103 zakłada Pythona i realną znajomość SDK. Notatka „Foundry to potrafi" nie przechodzi —
trzeba wiedzieć, jak to wywołać. **Cel: ≥50% czasu nauki spędzone tutaj** (więcej niż przy DP-700).

## Środowisko

- [ ] Subskrypcja Azure z dostępem do Foundry
- [ ] ⚠️ **Budget alert ustawiony przed pierwszym labem** — patrz sekcja „Koszty" w README
- [ ] Projekt Foundry utworzony
- [ ] Lokalne środowisko Pythona: venv, Foundry SDK, `azure-identity`
- [ ] Repo na kod z labów (własne, nie w tym folderze — tu trzymamy notatki)
- [ ] Zbiór dokumentów do RAG (własne PDF-y, dokumentacja, cokolwiek z realną strukturą)

## Higiena kosztowa

Po każdym labie: usuń deploymenty i indeksy, których już nie potrzebujesz.
Zatrzymanie nie wystarczy — indeks wektorowy kosztuje, dopóki istnieje.

- [ ] Rutyna sprzątania po labie ustalona i zapisana

## Lista labów

### L1 — Pierwsze wywołanie (tydzień 1)
Projekt Foundry, deployment modelu, wywołanie z Pythona. Streaming odpowiedzi.
Przejrzyj katalog modeli i porównaj koszt kilku z nich dla tego samego promptu.

**Wnioski:**

---

### L2 — Uwierzytelnienie bez klucza (tydzień 2)
To samo wywołanie co L1, ale przez managed identity zamiast klucza API.
Zero sekretów w kodzie.

**Wnioski:**

---

### L3 — Safety i ewaluacja (tydzień 3)
Skonfiguruj filtr bezpieczeństwa. Sprawdź empirycznie, co przepuszcza a co blokuje.
Uruchom ewaluator na własnym zestawie promptów.

**Wnioski:**

---

### L4 — RAG end-to-end (tydzień 4)
Własne dokumenty: chunking → embedding → indeks → retrieval → generacja z cytowaniami.
Zbuduj z części składowych, nie z gotowego szablonu — chodzi o zrozumienie każdego kroku.

Następnie **zepsuj to celowo**: za duże chunki, za małe chunki, zły model embeddingowy.
Zobacz, jak każda zmiana degraduje odpowiedzi. To zapamiętasz lepiej niż działającą wersję.

**Wnioski:**

---

### L5 — Agent z narzędziami (tydzień 5)
Agent z 2–3 funkcjami (np. odpytanie API, wyszukiwanie w indeksie, kalkulacja).
Prześledź pełny cykl function calling w logach.

**Wnioski:**

---

### L6 — Multi-agent (tydzień 5)
Rozwiń L5 do dwóch–trzech współpracujących agentów z podziałem odpowiedzialności.
Dodaj approval flow dla operacji nieodwracalnej.

**Wnioski (co było trudniejsze, niż się wydawało):**

---

### L7 — OCR → indeks → RAG (tydzień 6)
Pipeline na skanach lub PDF-ach: Content Understanding / OCR → struktura → indeks → agent.
Porównaj jakość dla dokumentu czystego i dla kiepskiego skanu.

**Wnioski:**

---

### L8 — Obraz: generowanie i edycja (tydzień 7)
Generowanie z promptu, potem inpainting na wygenerowanym obrazie.
⚠️ Najdroższy lab — ustal budżet przed startem.

**Wnioski:**

---

### L9 — Agent głosowy (tydzień 7)
STT → LLM → TTS w jednym przepływie. Zmierz latencję każdego etapu
i zobacz, gdzie realnie jest wąskie gardło.

**Wnioski:**

---

### L10 — Observability (tydzień 8, opcjonalnie)
Włącz tracing na dowolnym wcześniejszym labie. Odtwórz ścieżkę decyzyjną agenta
z samych śladów, bez zaglądania do kodu.

**Wnioski:**
