# Quellenverzeichnis – LLM Requirements Calculator

Alle externen Quellen des Projekts, gebündelt nach Herkunft, mit Link, Abrufdatum und der Stelle,
an der sie verwendet werden. Die Nummern Q1–Q14 stehen so auch in den Kopfkommentaren der Code- und Testdateien.
Die Quellen Q15–Q19 gehören zu Aufgabe 3.1, die Datei `.github/workflows/sicherheit.yml` nennt sie mit ihrem Link.
Abschnitt 8 enthält die Quellen dieses Repositorys im APA-7-Format.
Die Quellen zu den Aufgaben 2 (Azure ML), 3.2 (Guardrail) und 4 (Gastvorträge) stehen nur im Bericht, weil diese Teile nicht im Repository liegen.

Stand: 2026-12-05 (Q1–Q8 am 2026-10-07 geprüft, Q9–Q14 am 2026-11-04, Q15–Q19 am 2026-12-04).

---

## 1. Modulmaterial (primäre Quelle)

| Nr. | Quelle | Verwendet für | Wo im Projekt |
|---|---|---|---|
| Q7 | Slides «Projektaufgabe DevOps – Lokal» (1_1.pdf), Folien 3–9 | Aufbau der Aufgabe: Programm mit Eingabe/Ausgabe, venv, Ordner `Code`, FastAPI-Endpunkt, uvicorn, Test unter `/docs` | `cli.py`, `main.py`, README |
| Q7 | Beispielcode des Dozenten (3_1 DevOps – Umsetzung – Beispiel: `Code/main.py`, `primzahl-info.ipynb`, `test_API.ipynb`, `requirements.txt`) | Vorlage für Struktur und Stil: Pydantic-Schemas, `@app.post`, `response_model`, Programm mit `input()`/`print()` | `main.py`, `cli.py` |
| Q7 | Slides «1.2 DevOps» (2_01.pdf), Folien 6–9 | DevOps-Phasen Plan bis Monitor – Einordnung der Umsetzung im Bericht | Bericht Kapitel 1 |
| Q7 | Slides «1.1 Software-Entwicklungsprozess» (1_01.pdf), Folie 14 | Ziel der Arbeit (Programm mit Input/Output, «nach aussen» über API); Beispiele aus dem Vorsemester als Vorbild für die Web-Oberfläche | `static/`, Erklärungsdokument, Bericht Kapitel 1 |
| Q7 | Slides «Projektaufgabe DevOps – Cloud» (2_1.pdf), Folien 3–9 | Aufgabe 1.2: Git, `.gitignore`, GitHub, render.com, Startbefehl mit `--host 0.0.0.0 --port $PORT`, Code anpassen und deployen | `.gitignore`, render-Einstellungen; Bericht Kapitel 2 |
| Q7 | Slides «CI/CD und GIT» (1_02.pdf): Folie 10 (CI = Commits, automatisierte Builds, Unit-Tests), Folie 20 «Branch» (Gitflow), Folie 33 (Branch-Befehle), Folien 37–38 (Ziel «echtes CI/CD-Setup», Vergleich lokal/Cloud) | Branch-Modell, Tests in der Pipeline, Einordnung in Kapitel 2 | `.github/workflows/tests.yml`, README; Bericht Kapitel 2 |
| Q7 | Slides «03 AI Ops», Folie 3 «Erneute Reflexion» | Lückentabelle der lokalen Umsetzung (automatisierte Tests, Versionierung, Verfügbarkeit, Monitoring) als Prüfliste für Aufgabe 1.2 | Bericht Kapitel 1 und 2 |
| – | Merkblatt HSW-FHNW «Einsatz von KI-Tools» | Regeln für KI-Einsatz, Hilfsmittelverzeichnis (Anhang 2), Eigenständigkeitserklärung | Bericht (Anhang 2) |
| – | Vorlage für die Projektarbeit (5_Vorlage für die Projektarbeit.docx) | Struktur und Seitenlimits des Berichts | Bericht |

Alle im Moodle-Kurs «AI Operations HS26 | FHNW» (Dozent Roman Brun).

## 2. llama.cpp (GitHub, ggml-org)

| Nr. | Quelle | Link | Verwendet für | Wo |
|---|---|---|---|---|
| Q1 | Pull Request #1684 «k-quants» (ikawrakow, 3. Juni 2023) | https://github.com/ggml-org/llama.cpp/pull/1684 | Bits pro Gewicht der Quantisierungstypen, 7B-Dateigrössen (Herleitung Q4_K_M 4.84, Q5_K_M 5.67, Q6_K 6.57), Zusammensetzung der _M-Varianten | `katalog.py`, QUANTISIERUNG_BITS |
| Q2 | Datei `ggml/src/ggml-common.h` (Block-Layouts) | https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h | Exakte Bits pro Gewicht: Q8_0 = 34 Bytes / 32 Gewichte = 8.5; Q4_K 4.5, Q5_K 5.5, Q6_K 6.5625 (Kontrolle) | `katalog.py` |
| Q4 | Discussion #2182 «Adjust VRAM/RAM split on Apple Silicon» (dr3murr, 11. Juli 2023) | https://github.com/ggml-org/llama.cpp/discussions/2182 | Anteil des Unified Memory, den macOS der GPU freigibt: 2/3, ab mehr als 32 GB 3/4; `sysctl iogpu.wired_limit_mb` | `rechner.py`, UNIFIED_* |

## 3. Hugging Face

| Nr. | Quelle | Link | Verwendet für | Wo |
|---|---|---|---|---|
| Q3 | Blog «Llama 3.1 – 405B, 70B & 8B with multilinguality and long context» (Schmid et al., 23. Juli 2024), Abschnitt «Inference Memory Requirements» | https://huggingface.co/blog/llama31 | Kontrollrechnung der KV-Cache-Formel: 8B → 0.125 GB pro 1k Tokens = 128 KB/Token; 70B → 0.313 GB | `katalog.py`, `Modell.kv_kb_pro_token()` |
| Q5 | config.json der Modelle (Felder `num_hidden_layers`, `num_key_value_heads`, `head_dim`) | siehe Tabelle unten | Architekturwerte für den KV-Cache | `katalog.py`, MODELL_KATALOG |
| Q6 | Modellseiten, Angabe «safetensors.total» (API `https://huggingface.co/api/models/<Repo>`) | siehe Tabelle unten | Parameterzahlen in Milliarden | `katalog.py`, MODELL_KATALOG |
| Q6 | Modellseite `huggyllama/llama-7b` | https://huggingface.co/huggyllama/llama-7b | 6.738 Mrd. Parameter des 7B-Modells für die Herleitung der Bits pro Gewicht (Q1) | `katalog.py` |

Modelle im Katalog (Werte am 2026-10-07 abgerufen; die Llama-Seiten verlangen ein Hugging-Face-Konto mit Freigabe):

| Modell | Repo (config.json + Parameterzahl) | Layer | KV-Heads | Head-Dim | Parameter |
|---|---|---|---|---|---|
| Llama 3.2 1B | https://huggingface.co/meta-llama/Llama-3.2-1B | 16 | 8 | 64 | 1'235'814'400 |
| Llama 3.2 3B | https://huggingface.co/meta-llama/Llama-3.2-3B | 28 | 8 | 128 | 3'212'749'824 |
| Llama 3.1 8B | https://huggingface.co/meta-llama/Llama-3.1-8B | 32 | 8 | 128 | 8'030'261'248 |
| Qwen3 8B | https://huggingface.co/Qwen/Qwen3-8B | 36 | 8 | 128 | 8'190'735'360 |
| Phi-4 14B | https://huggingface.co/microsoft/phi-4 | 40 | 10 | 128 (= 5120 / 40) | 14'659'507'200 |
| Qwen3 14B | https://huggingface.co/Qwen/Qwen3-14B | 40 | 8 | 128 | 14'768'307'200 |
| Qwen3 32B | https://huggingface.co/Qwen/Qwen3-32B | 64 | 8 | 128 | 32'762'123'264 |
| Llama 3.3 70B | https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct | 80 | 8 | 128 | 70'553'706'496 |

## 4. FastAPI

| Nr. | Quelle | Link | Verwendet für | Wo |
|---|---|---|---|---|
| Q8 | FastAPI-Dokumentation, Tutorial: «First Steps», «Request Body», «Static Files» (Sebastián Ramírez) | https://fastapi.tiangolo.com/tutorial/ | App-Objekt, Doku unter `/docs`, Request-Body als Pydantic-Klasse, Ausliefern der Oberfläche | `main.py` |

Pydantic und uvicorn werden in diesem Tutorial mitbehandelt und darum nicht separat zitiert.

## 5. Aufgabe 1.2: Tests, Pipeline, Git und render.com

| Nr. | Quelle | Link | Verwendet für | Wo |
|---|---|---|---|---|
| Q9 | FastAPI-Dokumentation, Tutorial «Testing» (TestClient) | https://fastapi.tiangolo.com/tutorial/testing/ | API ohne laufenden Server testen (`client.get`, `client.post`, Statuscodes) | `tests/test_api.py` |
| Q10 | pytest-Dokumentation «Get Started» | https://docs.pytest.org/en/stable/getting-started.html | Testerkennung (`test_*.py`, Funktionen `test_*`), `assert`, Aufruf `pytest` | `tests/`, `pytest.ini` |
| Q11 | GitHub Docs «Building and testing Python» | https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python | Aufbau der Workflow-Datei (`on`, `jobs`, `steps`, `actions/checkout`, `actions/setup-python`, `pytest`) | `.github/workflows/tests.yml` |
| Q12 | Render Docs «Setting Your Python Version» | https://render.com/docs/python-version | Reihenfolge `PYTHON_VERSION` → `.python-version` → Standardversion (abhängig vom Erstellungsdatum des Dienstes) | `.python-version`; Bericht Kapitel 2 |
| Q13 | Render Docs «Health Checks» | https://render.com/docs/health-checks | Health Check Path: GET-Anfrage an einen eigenen Pfad vor dem Umschalten auf die neue Instanz | render-Einstellung `/health`; Bericht Kapitel 2 |
| Q14 | Driessen, V. (2010): «A successful Git branching model» | https://nvie.com/posts/a-successful-git-branching-model/ | Ursprung des Gitflow-Modells (main, develop, feature, release, hotfix), das die Folie «Branch» zeigt | README; Bericht Kapitel 2 |
| – | Starlette Release Notes (Version 1.2.0: «Support httpx2 in the test client») | https://starlette.dev/release-notes/ | Begründung für `httpx2` statt `httpx` in `requirements-dev.txt` | `requirements-dev.txt` |

## 6. Aufgabe 3.1: Supply Chain

| Nr. | Quelle | Link | Verwendet für | Wo |
|---|---|---|---|---|
| Q15 | OWASP Gen AI Security Project, «LLM04:2026 Supply Chain» | https://genai.owasp.org/llm2026/llm042026-supply-chain/ | Einordnung: Schwachstellen in der Lieferkette, an erster Stelle verwundbare oder veraltete Bestandteile von Dritten | Bericht Kapitel 3.1 |
| Q16 | Bandit: README des Repositorys PyCQA/bandit und Dokumentation «Getting Started» (Version 1.9.4) | https://github.com/PyCQA/bandit und https://bandit.readthedocs.io/en/1.9.4/start.html | Zweck von Bandit (verbreitete Sicherheitsprobleme in Python-Code), Aufruf `bandit -r` | `.github/workflows/sicherheit.yml`, `requirements-dev.txt`, README; Bericht Kapitel 3.1 |
| Q17 | pip-audit: Projektseite auf PyPI (Version 2.10.1) | https://pypi.org/project/pip-audit | Zweck von pip-audit (bekannte Schwachstellen in Paketen), Aufruf mit `-r`, Ende mit Fehler bei einem Fund | `.github/workflows/sicherheit.yml`, `requirements-dev.txt`, README; Bericht Kapitel 3.1 |
| Q18 | GitHub Docs «Workflow syntax for GitHub Actions», Abschnitt «on.schedule» | https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions | Zeitplan: Schreibweise, Uhrzeit in UTC, Ausführung nur im Standard-Zweig | `.github/workflows/sicherheit.yml`, README; Bericht Kapitel 3.1 |
| Q19 | OSV, Eintrag «CVE-2026-126360» (opentelemetry-api) | https://osv.dev/CVE-2026-126360 | Fund in der lokalen Umgebung: betroffene Versionen, behobene Version, Datum der Veröffentlichung | README; Bericht Kapitel 3.1 |

## 7. Eigene Annahmen (keine Quelle, im Code als solche markiert)

| Wert | Bedeutung | Wo |
|---|---|---|
| 0.5 GB | Reserve des Grafiktreibers im Grafikspeicher | `rechner.py`, VRAM_RESERVE_GB |
| 75 % | Anteil des Arbeitsspeichers bei CPU-Inferenz | `rechner.py`, RAM_ANTEIL_CPU |
| 0.75 GB | Overhead der Inferenz-Software (Rechenpuffer) | `rechner.py`, OVERHEAD_GB |
| 70 % / 90 % | Schwellen für «optimal» und «passt» | `rechner.py`, SCHWELLE_* |
| 70 % | optimale Modellgrösse als Anteil der maximalen | `rechner.py`, OPTIMAL_FAKTOR |

---

## 8. Einträge nach APA 7 (Quellen dieses Repositorys)

Kurzbelege im Text: (Kawrakow, 2023), (ggml-org, 2026), (dr3murr, 2023), (Schmid et al., 2024), (Meta, 2024a), (Qwen Team, 2025c), (Microsoft, 2024), (huggyllama, 2023), (Ramírez, o. D.), (Driessen, 2010), (GitHub, o. D.-a), (GitHub, o. D.-b), (OSV, 2026), (OWASP Foundation, 2026), (PyCQA, o. D.), (pytest-dev, o. D.), (Python Packaging Authority, 2026), (Render, o. D.-a), (Render, o. D.-b)

Brun, R. (2026a). *DevOps – Umsetzung – Beispiel* [Beispielcode]. Modul AI Operations HS26, FHNW Hochschule für Wirtschaft. Moodle.

Brun, R. (2026b). *1.1 Software-Entwicklungsprozess* [Vorlesungsfolien]. Modul AI Operations HS26, FHNW Hochschule für Wirtschaft. Moodle.

Brun, R. (2026c). *1.2 DevOps* [Vorlesungsfolien]. Modul AI Operations HS26, FHNW Hochschule für Wirtschaft. Moodle.

Brun, R. (2026d). *Projektaufgabe DevOps – Cloud* [Vorlesungsfolien]. Modul AI Operations HS26, FHNW Hochschule für Wirtschaft. Moodle.

Brun, R. (2026e). *Projektaufgabe DevOps – Lokal* [Vorlesungsfolien]. Modul AI Operations HS26, FHNW Hochschule für Wirtschaft. Moodle.

Driessen, V. (2010, 5. Januar). *A successful Git branching model*. nvie.com. https://nvie.com/posts/a-successful-git-branching-model/

dr3murr. (2023, 11. Juli). *Adjust VRAM/RAM split on Apple Silicon* [Diskussion #2182, ggml-org/llama.cpp]. GitHub. https://github.com/ggml-org/llama.cpp/discussions/2182

ggml-org. (2026). *ggml-common.h* [Quellcode, ggml-org/llama.cpp]. GitHub. Abgerufen am 7. Oktober 2026, von https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h

GitHub. (o. D.-a). *Building and testing Python* [GitHub Docs]. Abgerufen am 4. November 2026, von https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python

GitHub. (o. D.-b). *Workflow syntax for GitHub Actions* [GitHub Docs]. Abgerufen am 4. Dezember 2026, von https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions

huggyllama. (2023). *llama-7b* [Modellseite]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/huggyllama/llama-7b

Kawrakow, I. [ikawrakow]. (2023, 3. Juni). *k-quants* [Pull Request #1684, ggml-org/llama.cpp]. GitHub. https://github.com/ggml-org/llama.cpp/pull/1684

Meta. (2024a). *Llama-3.1-8B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/meta-llama/Llama-3.1-8B

Meta. (2024b). *Llama-3.2-1B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/meta-llama/Llama-3.2-1B

Meta. (2024c). *Llama-3.2-3B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/meta-llama/Llama-3.2-3B

Meta. (2024d). *Llama-3.3-70B-Instruct* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct

Microsoft. (2024). *phi-4* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/microsoft/phi-4

OSV. (2026, 12. November). *CVE-2026-126360: OpenTelemetry Python: Denial of service through quadratic-time traceparent parsing in opentelemetry-api* [Eintrag der Datenbank Open Source Vulnerabilities]. Abgerufen am 4. Dezember 2026, von https://osv.dev/CVE-2026-126360

OWASP Foundation. (2026). *LLM04:2026 Supply chain* [OWASP Top 10 for LLM Applications]. OWASP Gen AI Security Project. Abgerufen am 4. Dezember 2026, von https://genai.owasp.org/llm2026/llm042026-supply-chain/

PyCQA. (o. D.). *Bandit* [README des Repositorys PyCQA/bandit]. GitHub. Abgerufen am 4. Dezember 2026, von https://github.com/PyCQA/bandit

pytest-dev. (o. D.). *Get started* [pytest-Dokumentation]. Abgerufen am 4. November 2026, von https://docs.pytest.org/en/stable/getting-started.html

Python Packaging Authority. (2026, 10. Juni). *pip-audit* (Version 2.10.1) [Projektseite]. Python Package Index. Abgerufen am 4. Dezember 2026, von https://pypi.org/project/pip-audit

Qwen Team. (2025a). *Qwen3-14B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/Qwen/Qwen3-14B

Qwen Team. (2025b). *Qwen3-32B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/Qwen/Qwen3-32B

Qwen Team. (2025c). *Qwen3-8B* [Modellseite und config.json]. Hugging Face. Abgerufen am 7. Oktober 2026, von https://huggingface.co/Qwen/Qwen3-8B

Ramírez, S. (o. D.). *Tutorial – User guide*. FastAPI. Abgerufen am 4. November 2026, von https://fastapi.tiangolo.com/tutorial/ (verwendete Seiten: First Steps, Request Body, Static Files, Testing)

Render. (o. D.-a). *Health checks* [Render Docs]. Abgerufen am 4. November 2026, von https://render.com/docs/health-checks

Render. (o. D.-b). *Setting your Python version* [Render Docs]. Abgerufen am 4. November 2026, von https://render.com/docs/python-version

Schmid, P., Sanseviero, O., Bartolome, A., von Werra, L., Vila, D., Srivastav, V., Sun, M., & Cuenca, P. (2024, 23. Juli). *Llama 3.1 – 405B, 70B & 8B with multilinguality and long context*. Hugging Face. https://huggingface.co/blog/llama31

Hinweise zum Format: Quellen ohne Datum erhalten «o. D.»; bei Webseiten, die sich ändern können, steht das Abrufdatum. Bei mehreren Werken derselben Urheberschaft im gleichen Jahr unterscheiden Buchstaben (a, b, c …) in alphabetischer Reihenfolge der Titel; Titel, die mit einer Zahl beginnen, werden eingeordnet, als wäre die Zahl ausgeschrieben («1.1» → «Eins Punkt Eins», also nach «DevOps …» und vor «Projektaufgabe …»). Mehrere Werke ohne Datum derselben Urheberschaft erhalten «o. D.-a», «o. D.-b». Falls die HSW einen eigenen Zitierleitfaden hat, geht dieser vor.
