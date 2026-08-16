# Co już umiesz, a co budujesz od zera

AI-103 ma znacznie mniejsze pokrycie z Twoim doświadczeniem niż DP-700. Warto od razu
rozdzielić: gdzie masz przewagę, gdzie masz fałszywą pewność, a gdzie zaczynasz od zera.
To rozdzielenie decyduje o alokacji czasu.

## Masz przewagę — wykorzystaj ją

| Obszar AI-103 | Co już umiesz | Jak to przenieść |
|---|---|---|
| Pipeline ingestu do indeksu wektorowego | pipeline'y danych, Airflow, dbt | to ten sam problem: źródło → transformacja → materializacja; wyjściem jest indeks zamiast tabeli |
| Odświeżanie indeksu bez przebudowy | incremental load, CDC, MERGE | |
| Chunking a jakość retrieval | granulacja danych, modelowanie | |
| Monitoring driftu i jakości | data quality, testy dbt | |
| CI/CD dla projektów Foundry | Git, deployment pipelines | |
| Koszt i optymalizacja | tuning warehouse'ów, koszt compute | model kosztu jest inny (tokeny, nie compute-time), ale sposób myślenia ten sam |
| Bezpieczeństwo i tożsamość | RBAC, managed identity w Azure/AWS | |

**Wniosek:** cała domena 5 (information extraction) i spora część domeny 1 to dla Ciebie
znajomy teren w nowym przebraniu. Możesz przez nie przejść szybciej.

## Uwaga — fałszywa pewność

Obszary, w których wiedza ogólna o AI wystarcza do rozmowy, ale nie do egzaminu.
Egzamin pyta o **konkretne API, usługi i parametry Azure**, nie o koncepcje.

- Wiesz, czym jest RAG → ale czy umiesz go zbudować w Foundry SDK z pamięci?
- Wiesz, czym jest embedding → ale czy wiesz, który model wybrać i jak to uzasadnić?
- Wiesz, czym jest agent → ale czy znasz format schematu narzędzia?
- Wiesz, czym jest prompt injection → ale czy znasz mechanizmy Azure do jego mitygacji?

**Test:** jeśli potrafisz o czymś opowiedzieć, ale nie potrafisz tego napisać — to nie jest
jeszcze przerobione. Dlatego każdy plik tematyczny ma sekcję „Kod, który umiem napisać z pamięci".

## Budujesz od zera — zaplanuj na to czas

| Obszar | Uwagi |
|---|---|
| Computer vision — generowanie obrazu i wideo | całkiem nowy obszar, w dodatku najdroższy w labach |
| Multimodal understanding | |
| Speech (STT, TTS, custom models) | |
| Content Understanding | |
| Responsible AI jako konfiguracja | znasz temat jako pojęcie, nie jako zestaw ustawień w Azure |
| Ewaluatory i safety evaluations | |
| Agent orchestration w konkretnej implementacji Microsoftu | |

**Wniosek:** tydzień 7 jest w całości poświęcony domenom 3 i 4 właśnie dlatego, że nie masz
tam żadnego punktu zaczepienia. Nie skracaj go.

## Most do AB-100

Te tematy z AI-103 wracają na egzaminie Expert. Notatki pisz tak, żeby dały się użyć ponownie —
zaoszczędzisz sobie tygodnia pracy przy AB-100.

- Multi-agent orchestration — wzorce, delegacja, rozwiązywanie konfliktów
- Responsible AI — governance, oversight, audit trails
- Observability agentów — telemetria, metryki, analiza błędów
- Bezpieczeństwo: prompt injection, tool-access control, trust boundaries
- Dobór modelu i strategia fine-tuningu

Czego AI-103 **nie** pokrywa, a AB-100 wymaga: MCP, A2A, Copilot Studio, Dynamics 365,
Power Platform, ROI/TCO i business case. To dojdzie później.
