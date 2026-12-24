# Antigravity Project Instructions: OpenCode Global Configuration

## 📌 Cel i Przegląd Projektu
Globalne repozytorium konfiguracji dla narzędzia OpenCode CLI (`~/.config/opencode`).
Zarządza definicjami providerów modeli AI, w szczególności lokalnego serwera inferencyjnego oMLX na Apple Silicon (Mac Studio M2 Ultra 192GB).

## 🏗️ Architektura i Decyzje
- **Główny provider:** `oMLX` (`oMLX 0.8.9` + `Splash 1.9.1-m1.1`, sufit pamięci 186 GB) pod adresem `http://127.0.0.1:8000/v1` (oraz `omlxremote` pod `http://100.123.37.101:8000/v1`) za pośrednictwem biblioteki `@ai-sdk/openai-compatible`.
- **Dedykowany provider Looped-Qwen4 (`T=3` / 72L):** `splash_loop` pod adresem `http://127.0.0.1:8001/v1` (oraz `splashloopremote` pod `http://100.123.37.101:8001/v1`, udostępniane wyłącznie w Tailscale przez `tailscale serve` bez ekspozycji LAN) z jednym uniwersalnym wpisem **`default`** („Qwen 4 Looped”, `1M`, VLM) — ponieważ `Splash` utrzymuje naraz 1 aktywny model, `default` zawsze trafia w aktualnie uruchomiony wariant w `SplashControl` GUI lub `run-looped-qwen4.sh` (`--served-model-name default`).
- **Obsługa modeli:** Pełny zestaw **32 skonfigurowanych modeli** (1:1 z `model_settings.json` w oMLX; pomocnicze draftery `incoai/Qwen4-35B-A3B-DFlash2`, `Qwen3.8-27B-DFlash2` i `Inkling-2-Mini-DFlash2` wykluczone z listy czatowej):
  - **🏆 Rodzina liderów Qwen 4 35B-A3B (`1 048 576 / 1M` kontekstu + `incoai` `DFlash2`):** `Qwen4-35B-A3B-oQ8e-mtp` (domyślny & `build`, `58.8 GB` RAM, **4/4 PASS** w `401.4s`, szczyt **`156.5 tok/s`**), `Swift-Qwen4-35B-A3B-MLX-8bit` (`57.6 GB` RAM, UkisAI post-training `-56.6%` `<think>`, `1.85×` szybszy w kodowaniu, **`185.0 tok/s`** na JSON), `Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp` (`58.6 GB` RAM, 8-bit Abliterated VLM, TTFT `0.23s`, **`147.2 tok/s`**), `Qwen4-35B-A3B-Uncensored-oQ4e-mtp` (`34.0 GB` RAM, VLM, **3/3 PASS** w `141.2s`, śr. **`105.8`** / rekord **`178.4 tok/s`**), oraz `orcarouter` **`Qwen4-35B-A3B-abliterated-MLX-43GB`** (`41.7 GB`, mixed 5/6/8-bit, **3/3 PASS** w **`140.1s`** / tylko `11` tur, `81.9–105.6 tok/s`)
  - **🧠 100% Lokalny Workflow `plan` → `build` (klawisz `Tab`, OpenCode v2.4.5 `"agents"`):**
    - `agents.plan` → `Qwen3.8-Flash-Next-oQ6e-mtp` (`141.1 GB`, 6-bit, `256k`, `60.3–100.3 tok/s`) z wbudowanym kontraktem `"system"` dla egzekutora `Qwen4` (zachowane natywne uprawnienia read-only + `~/.opencode/plan/*`).
    - `agents.build` & top-level `"model"` → `Qwen4-35B-A3B-oQ8e-mtp` (`default_agent` pozostaje `build`); `explore`/`general` bez nadpisania (dziedziczą model aktywnego agenta = `0` swapów w trakcie fazy).
    - Automatyczny swap LRU w `oMLX 0.8.5`: `oQ6e → Qwen4` w **`16.4s`** (`Qwen4 → oQ6e` w **`33.8s`**), `0` błędów `HTTP 507`, `0` swapów z agenta `title`.
  - **Szybkie modele hybrydowe Qwen 3.8 Flash (VLM + FP16 Recast + MTP):** `Qwen3.8-Flash-Next-oQ5e-mtp` (67.5–73.0 tok/s), `Qwen3.8-Flash-Next-oQ6e-mtp` (6-bit, 60.6–63.9 tok/s), `Qwen3.8-Flash-Next-MTPLX-Optimized-Speed` (~73.5 tok/s)
  - **Modele GLM-5.3-Flash, Hy4-flash, ERNIE 5.5 & Inkling:** `GLM-5.3-Flash-oQ4e-mtp` (`174.7 GB`, **`incoai/GLM-5.3-Flash-DFlash2`**, `33.1–40.8 tok/s`, TTFT `0.16–0.22s`), `Hy4-flash-oQ4h-mtp` (`123.4 GB`, `35.7 tok/s`), `ERNIE-5.5-Flash-Preview` (`155.4 GB`, `24.8–35.1 tok/s`, DSpark `85.1%`), `Inkling-2-Mini-oQ4e-mtp` (`16.3 GB`, natywny `DFlash2`, **3/3 PASS**, `64.5 tok/s`), `Inkling-2-Mini-oQ4e-mtp-SPLASH` (`23.1 GB`, `Splash 1.7.5-m1`, **3/3 PASS**, `97.9 tok/s`), `Inkling-Small-mxfp4` (`130.6 GB`, `40.2 tok/s`)
  - **Szybkie modele Gemma 4, Bonsai i Nanbeige 4.3:** `gemma-4-12B-it-oQ8e-mtp` (VLM/Audio, 51.4–68.4 tok/s, 13 GB), `gemma-4-31B-it-oQ6e-mtp` (VLM, 32.4–34.0 tok/s, 26.3 GB), `Ternary-Bonsai-2.5-27B-mlx-2bit` (VLM, 8.3 GB, 30.1 tok/s), `Ternary-Bonsai-2-27B-MTPLX-Optimized-Speed` (VLM, 8.2 GB, 31.4 tok/s), `Nanbeige4.3-33B-MLX-6bit` (okno **512k**, 19.6 tok/s, 25.2 GB)
  - **Dedykowane do programowania i agentów:** `flint-v1.1-MLX-8bit` (39.4 GiB), `flint-oQ8e` (MoE 39.8B, 2.5B akt./tok, 63.5–74.1 tok/s), `Qwen3.8-27B-Coder390-...-MTP-DFlash2` (`Qwen3.8-27B-Coder390 (VLM · MTP)`, VLM + Lightning MTP)
  - **Zaawansowany reasoning i architektura:** `DeepSeek-V4-Flash-0731-MXFP4-MLX`, `DeepSeek-V4-Flash-0731-AWQ`
  - **Modele 27B (pary `SPLASH` `1.7.5-m1` vs natywny `MLX DFlash2`):**
    - `Qwen3.8-27B-Uncensored-MLX-SPLASH` (`Qwen3.8-27B-Uncensored (SPLASH)`, VLM; **3/3 PASS**, **`80.5 tok/s`** śr. / **`118.0 tok/s`** szczyt) oraz `Qwen3.8-27B-Uncensored-MLX` (`Qwen3.8-27B-Uncensored (MLX DFlash2)`)
    - `[HDD] Qwen3.8-27B-FP16_huzar_v1-SPLASH` (`[HDD] Qwen3.8-27B-FP16_huzar_v1 (SPLASH)`, przeniesiony na archiwum HDD) oraz `Qwen3.8-27B-FP16_huzar_v1` (`Qwen3.8-27B-FP16_huzar_v1 (MLX DFlash2)`)
  - **Archiwum na zewnętrznym dysku HDD (`[HDD]`):** `Qwen3.8-27B-FP16_huzar_v1-SPLASH`, `Qwen3.5-122B-A10B-MLX-9bit`, `Qwen3-Coder-Next-MLX-9bit`, `Qwen3-235B-A22B-MLX-4bit` (podlinkowane z `/Volumes/Seagate_Expansion_Drive/LLM`)
  - **Pozostałe modele, Vision / OCR, GUI i Decision:** `MiniMax-M3-ConfigI-MLX` (VLM), `Step-3.5-Flash-4bit`, `Laguna-S-2.1-MLX-8bit`, `Ornith-1.5-35B-A3B-Abliterated-MLX-BF16`, `UI-Venus-1.5-30B-A3B-qx86-hi-mlx`, `offstage-macos-cua-v2-8b-mlx-8bit` (`9.26 GB`, `61.6 tok/s`, macOS GUI), `olmOCR-2-7B-1025-8bit`, `Unlimited-OCR-8bit`, `Unlimited-OCR-2-8bit` (`3.72 GB`, `170.1 tok/s`), `GLM-OCR-8bit` (`1.51 GB`, `221.1 tok/s`), `granite-docling-v2-2b-mlx` (`2.85 GB`, `49.9 tok/s`), `kev-9b-8bit` (`8.99 GB`, Decision/Classifier)
- **Pojedynczy plik konfiguracyjny:** Użycie wyłącznie `opencode.json` (wykluczenie `opencode.jsonc`), aby zapobiec konfliktom i niepożądanemu blokowaniu providerów.

## 📁 Struktura Plików
| Ścieżka | Rola / Przeznaczenie |
|---|---|
| `opencode.json` | Główna konfiguracja lokalna (baseURL: http://127.0.0.1:8000/v1) |
| `opencode.json.remote` | Konfiguracja dla maszyn zdalnych/laptopa (baseURL: http://100.123.37.101:8000/v1) |
| `.gitignore` | Ignorowanie lokalnych zależności (node_modules, pliki lock) oraz kopii zapasowych (*.bak) |
| `README.md` | Dokumentacja użycia i spis modeli |
| `Qwen4.md` | Case study „Qwen4 na oMLX” (1M kontekstu, `--stages all` oraz pilotaż offline `Plan → Build`) |
| `GEMINI.md` | Kontekst projektu, architektura i stan dla Antigravity |

## 🔄 Ostatnie Zmiany i Stan Projektu
- **24 Grudnia 2026 (Upgrade `Splash 1.9.1-m1.1`, `SplashControl v1.39.0` oraz `Hermes Agent v1.1.0`):**
  - Zaktualizowano Splash M1 do **`1.9.1-m1.1`** (fix `#177` dla `M2 Ultra 192 GB`, fix ANE dla `Muse-Glimmer`, `+1–4%` prefill, live smoke `101.1 tok/s` na `Huihui-Qwen4-oQ8e` Looped `T=3`) oraz `SplashControl` do **`v1.39.0`** (`SHA-256 OK`, `ready=up` OK).
- **23 Grudnia 2026 (`oMLX 0.8.9` build `4515`, `SplashControl v1.36.2` oraz `Muse-Glimmer-1.5-30B-oQ6e` + `DFlash2` → `60.0–63.6 tok/s`):**
  - Zaktualizowano oMLX do **`v0.8.9`** (build `4515`, dedykowane kernele M1–M4 DFlash `#6913`) oraz `SplashControl` do **`v1.36.2`** (`SHA-256 OK`, `ready=up` OK).
  - Live A/B `Muse-Glimmer-1.5-30B-oQ6e` z `kaisers/Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit` (`29.24 GB` RAM): **`60.0 tok/s`** (`algo`, `17.76s` vs `62.35s` = **`2.55×`**) oraz **`63.6 tok/s`** (`invoice_json`, `18.40s` vs `49.09s` = **`2.73×`**, TTFT `0.23s`, `5.23–5.41 tok/cykl`) — włączono `dflash_enabled: true` i zaktualizowano etykietę w `opencode.json`, `opencode.json.remote` oraz `~/.config/opencode/opencode.json`.
- **22 Grudnia 2026 (OpenCode `v2.6.7`, Splash `1.9.1-m1` oraz dodanie `pastashrimps/NemoChonk-Nano-95B-A7B-Uncensored-MLX-MXFP4-BF16-Vision-MTP` — `32` modele `omlx/*` + `1` `splash_loop/default`):**
  - Zaktualizowano OpenCode CLI do **`v2.6.7`** oraz Splash M1 do **`1.9.1-m1`** (`+4–10%` szybszy decode, `150.5 tok/s` na `Qwen4 Looped T=3`, natywne `Muse-Glimmer` na ANE, `ready=up` OK).
  - Dodano bezstratny wariant Uncensored Mistral 5 Nano **`NemoChonk-Nano-95B-A7B-Uncensored-MLX-MXFP4-BF16-Vision-MTP`** (`63.41 GB` RAM, `mistral_large5`, MXFP4+BF16, `1M`, VLM, Lightning MTP `83.9–92.5%`, `30.1–30.6 tok/s`, cold load `10.59s`) do `opencode.json`, `opencode.json.remote` (`[omlxremote] `) oraz `~/.config/opencode/opencode.json`.
- **22 Grudnia 2026 (`oMLX 0.8.8` + `SplashControl v1.35.0`, `NemoChonk-Nano` przyspieszony do `96.1 tok/s`):**
  - Zaktualizowano `SplashControl` do **`v1.35.0`** (`ready=up` OK) i odnotowano `oMLX 0.8.8` (build `4426`): nowe kernele M1–M4 podniosły `NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp` z `70.8` do **`96.1 tok/s`** (`+35.7%`, `18.94s` na `algo` i `2.68s` / `84.0 tok/s` na JSON).
- **21 Grudnia 2026 (Upgrade `SplashControl v1.34.0` — fix issue `#97`):**
  - Zaktualizowano `/Applications/Splash.app` do **`v1.34.0`** (fix dekodowania `streamed_table.file_cache.cached` jako `Bool`, zamknięte `vlewin/splash-control#97`); zweryfikowano `ready=up` oraz aktywną telemetrię na porcie `8001` (`127.0.0.1` + Tailscale).
- **21 Grudnia 2026 (OpenCode `v2.6.6`, Splash `1.8.2-m1.1` oraz dodanie `Muse-Glimmer-1.5-30B-oQ6e` — `31` modeli `omlx/*` + `1` `splash_loop/default`):**
  - Zaktualizowano OpenCode CLI do **`v2.6.6`** oraz Splash M1 do **`1.8.2-m1.1`** (`+6–14%` szybszy prefill, fix `#177`).
  - Dodano Meta Dense 30B/1M **`Muse-Glimmer-1.5-30B-oQ6e`** (`25.43 GB` RAM, 6-bit iMatrix, VLM, `1M`, `22.1–23.0 tok/s` bez draftera) do `opencode.json`, `opencode.json.remote` (`[omlxremote] `) oraz `~/.config/opencode/opencode.json`.
- **19 Grudnia 2026 (OpenCode `v2.6.4`, `oMLX 0.8.7` oraz dodanie `NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp` — `30` modeli `omlx/*` + `1` `splash_loop/default`):**
  - Zaktualizowano OpenCode CLI do **`v2.6.4`** oraz oMLX do stabilnego **`v0.8.7`** (build `4352`).
  - Dodano Mistral 5 Nano **`NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp`** (`54.71 GB` RAM, MXFP4, `1M`, VLM, Lightning MTP `72.2%` / `2.59 tok/cykl`, **`66.8–70.8 tok/s`**) do `opencode.json`, `opencode.json.remote` (`[omlxremote] `) oraz `~/.config/opencode/opencode.json`.
- **17 Grudnia 2026 (Odchudzenie portfela `43 → 29` modeli `omlx/*` + `1` `splash_loop/default`, czyszczenie Seagate HDD `+1.15 TB`):**
  - Usunięto z `opencode.json`, `opencode.json.remote` oraz `~/.config/opencode/opencode.json` **14 wycofanych modeli** usuniętych z Seagate HDD (stare generacje Qwen 3/3.5, Step 3.5, DeepSeek AWQ, duplikat Flash-Next MTPLX, starsze OCR v1, Bonsai 2.0, flint v1.0, Ornith, Nanbeige, Gemma-31B, Qwen3.8-Coder390).
- **17 Grudnia 2026 (Archiwizacja 15 modeli `~1.15 TB` na Seagate HDD — etykiety `[HDD]`):**
  - Zaktualizowano nazwy wyświetlania w `opencode.json`, `opencode.json.remote` (`[omlxremote] [HDD] ...`) oraz `~/.config/opencode/opencode.json` o znacznik `[HDD]` dla 15 modeli przeniesionych na `/Volumes/Seagate_Expansion_Drive/LLM` (`DeepSeek-V4-Flash-0731-MXFP4-MLX`, `ERNIE-5.5-Flash-Preview`, `Qwen3.8-Flash-Next-MTPLX-Optimized-Speed`, `Inkling-Small-mxfp4`, `Hy4-flash-oQ4h-mtp`, `Laguna-S-2.1-MLX-8bit`, `Ornith-1.5-35B-A3B-Abliterated-MLX-BF16`, `flint-oQ8e`, `flint-v1.1-MLX-8bit`, `Qwen3.8-27B-Coder390-...`, `gemma-4-31B-it-oQ6e-mtp`, `Nanbeige4.3-33B-MLX-6bit`, `olmOCR-2-7B-1025-8bit`, `Ternary-Bonsai-2-27B-MTPLX-Optimized-Speed`, `Unlimited-OCR-8bit`); `GLM-5.3-Flash-oQ4e-mtp` pozostawiony fizycznie na SSD.
- **17 Grudnia 2026 (Dodanie `ukisai/Swift-Qwen4-35B-A3B-MLX-8bit` — `43` modele `omlx/*` + `1` `splash_loop/default`, Splash `1.8.2-m1`):**
  - Dodano `Swift-Qwen4-35B-A3B-MLX-8bit` (`57.60 GB` RAM, `1M`, VLM, `incoai` DFlash2) do `opencode.json`, `opencode.json.remote` (z prefixem `[omlxremote] `) i `~/.config/opencode/opencode.json`. W live A/B na `oMLX 0.8.6rc2` vs bazowy `Qwen4-35B-A3B-oQ8e-mtp`: **`-56.6%` tokenów `<think>`** i **`1.85×` szybszy** czas odpowiedzi na zadaniu algorytmicznym (`7.34s` vs `13.59s`), oraz **`185.0 tok/s`** na JSON-ie faktury (`1.45s`).
  - Zaktualizowano Splash M1 do **`1.8.2-m1`** (`+23–37%` dla ekspertów AF5/AF6/AF8 na M2 Ultra) i `SplashControl` do **`v1.33.0`**.
- **13 Grudnia 2026 (Provider `splash_loop` na porcie `8001` — uniwersalny wpis `Qwen 4 Looped` / `default`):**
  - Dodano osobnego providera **`splash_loop`** (`http://127.0.0.1:8001/v1` w `opencode.json` i `~/.config/opencode/opencode.json`) oraz **`splashloopremote`** (`http://100.123.37.101:8001/v1` w `opencode.json.remote`) z jednym uniwersalnym wpisem **`default`** (`Qwen 4 Looped (Splash T=3 · 72L · 1M · VLM)`), dopasowanym do architektury pojedynczego aktywnego modelu w `SplashControl` GUI / `run-looped-qwen4.sh` (`--served-model-name default`). Zweryfikowano `opencode models`: **`1`** model `splash_loop/default` + **`42`** modele `omlx/*` (`0` ostrzeżeń).
- **13 Grudnia 2026 (Splash `1.8.0-m1.1`):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.8.0-m1.1`** (szybszy prefill Qwen4 na M1/M2 `-4%` do `-8%` TTFT, optymalizacje `nvfp4`/`Q8_0`, LoRA dla Inkling-2-Mini) i oczyszczono 16 starszych buildów (`SPLASH_M1_KEEP=2`).
- **12 Grudnia 2026 (OpenCode `v2.5.1`, Splash `1.8.0-m1`, drafter `incoai/Qwen4-35B-A3B-DFlash2` & dodanie `Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp` — 42 modele):**
  - Zaktualizowano OpenCode CLI do **`v2.5.1`** oraz `/opt/homebrew/bin/splash-m1` do **`1.8.0-m1`**.
  - Przełączono drafter DFlash2 dla całej rodziny Qwen 4 na długokontekstowy **`incoai/Qwen4-35B-A3B-DFlash2`** (`754 MB`, smoke-test na `Qwen4-oQ8e`: **`156.5 tok/s`**) oraz dodano pełny 8-bitowy abliterated VLM **`Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp`** (`58.59 GB` RAM, `1M` kontekstu, TTFT `0.23s`, **`147.2 tok/s`**) do `opencode.json`, `opencode.json.remote` i `~/.config/opencode/opencode.json` (**`42`** modele `omlx/*`).
- **9 Grudnia 2026 (Dodanie OCR v2 `Unlimited-OCR-2-8bit` + `GLM-OCR-8bit` oraz macOS CUA v2 `offstage-macos-cua-v2-8b-mlx-8bit` — 41 modeli):**
  - Pobrano i dodano 3 nowe modele VLM do `opencode.json`, `opencode.json.remote` (z prefiksem `[omlxremote]`) oraz `~/.config/opencode/opencode.json`: **`GLM-OCR-8bit`** (`1.51 GB` RAM, **`221.1 tok/s`**), **`Unlimited-OCR-2-8bit`** (`3.72 GB` RAM, **`170.1 tok/s`**, TTFT `0.25s`) oraz **`offstage-macos-cua-v2-8b-mlx-8bit`** (`9.26 GB` RAM, **`61.6 tok/s`**); zweryfikowano wszystkie **`41`** modeli w `opencode models`.
- **9 Grudnia 2026 (Upgrade OpenCode `v2.4.6` → `v2.5.0`):**
  - Zaktualizowano OpenCode CLI przez `opencode upgrade --method curl` do **`v2.5.0`** (pooling połączeń MCP, Home search po tytułach sesji); wcześniej zweryfikowano `~/.config/opencode/` (`cli.json`, `package.json`) — brak niestandardowych pluginów Git/URL, pełna zgodność z zaostrzoną polityką `plugin.use`, wszystkie **`38`** modeli `omlx/*` widoczne w `opencode models`.
- **8 Grudnia 2026 (OpenCode `v2.4.6`, Splash `1.7.8-m1` & dodanie `mlx-community/kev-9b-8bit` — 38 modeli):**
  - Zaktualizowano OpenCode CLI do **`v2.4.6`** oraz `/opt/homebrew/bin/splash-m1` do **`1.7.8-m1`**.
  - Pobrano i dodano model decyzyjny/klasyfikator **`kev-9b-8bit`** (`mlx-community/kev-9b-8bit`, `Qwen3.5-9B`, 8-bit MLX, **`8.99 GB`** RAM, `256k` kontekstu, `4k` wyjścia, `temperature: 0.0`) do `opencode.json`, `opencode.json.remote` (z prefiksem `[omlxremote]`) oraz `~/.config/opencode/opencode.json`; zweryfikowano smoke-testem na oMLX (ładowanie `3.5s`, TTFT `0.28s`, dokładna klasyfikacja `REFUND`).
- **8 Grudnia 2026 (Zachowanie `orcarouter/Qwen4-35B-A3B-abliterated-MLX-43GB` & usunięcie `34GB` — 37 modeli):**
  - Zachowano `Qwen4-35B-A3B-abliterated-MLX-43GB` (`41.7 GB`, mixed 5/6/8-bit, `1M`, `DFlash2`, **3/3 PASS** w **`140.1s`**, tylko `11` tur, `81.9–105.6 tok/s`) i usunięto słabszy wariant `Qwen4-35B-A3B-abliterated-MLX-34GB` (`+33.8 GB` SSD, zdominowany przez `43GB` i `Uncensored-oQ4e-mtp` VLM).
- **7 Grudnia 2026 (oMLX `0.8.6rc1`, Splash `1.7.7-m1.1`, `DFlash2` dla `Qwen4` & dodanie `Qwen4-35B-A3B-Uncensored-oQ4e-mtp` + `granite-docling-v2-2b-mlx` — 36 modeli):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.7.7-m1.1`** i włączono **`RadixArk/Qwen4-35B-A3B-Dflash2`** w `oMLX 0.8.6rc1`: `Qwen4-35B-A3B-oQ8e-mtp` zaliczył **4/4 PASS** w **`401.4s`** (`2.83 tok/cykl`, `bugfix_fs` `25.5s`).
  - Dodano **`Qwen4-35B-A3B-Uncensored-oQ4e-mtp`** (`34.0 GB` RAM, `1M`, `DFlash2`, **3/3 PASS** w `141.2s`, śr. **`105.8 tok/s`**, nowy rekord maszyny **`178.4 tok/s`**!) oraz **`granite-docling-v2-2b-mlx`** (`2.85 GB` RAM, `128k`, `49.9 tok/s`) do `opencode.json` i `opencode.json.remote` (z zachowaniem `"${OMLX_API_KEY}"` w repo).
- **5 Grudnia 2026 (100% lokalny workflow `plan` → `build` w OpenCode v2.4.5 & zmiana domyślnego modelu na `Qwen4-35B-A3B-oQ8e-mtp`):**
  - Skonfigurowano natywny blok `"agents"` w `opencode.json` i `opencode.json.remote` (`0` ostrzeżeń normalizacji): `plan` = `Qwen3.8-Flash-Next-oQ6e-mtp` (z inline kontraktem `"system"`), `build` oraz top-level `"model"` = `Qwen4-35B-A3B-oQ8e-mtp` (`default_agent` = `build`, `explore`/`general` dziedziczą model aktywnego agenta).
  - Przeprowadzono pełny test pilotażowy E2E offline na `refactor_tree` (`CanItEdit 24_tree_abstractions`): Faza `plan` (`oQ6e`, `193.6s`, `60.3–100.3 tok/s`, plik nietknięty) → 1× automatyczny swap LRU (`16.4s`, `0` błędów `HTTP 507`, `0` swapów z agenta `title`, powrót `Qwen4 → oQ6e` w `33.8s`) → Faza `build` (`Qwen4`, `193.2s`, 15 tur, szczyt **`153.9 tok/s`**, **100% ukrytych testów PASS**). Opublikowano pełny raport case study w [`Qwen4.md`](Qwen4.md).
- **5 Grudnia 2026 (Lokalny kontekst `1M` i wskazanie `Qwen4-35B-A3B-oQ8e-mtp` jako lidera w dokumentacji):**
  - Zaktualizowano [`README.md`](README.md) i [`GEMINI.md`](GEMINI.md) o zbiorczą tabelę grudniowych wyników wieloetapowych benchmarków (`4/4 PASS`, `103.4 tok/s` śr. / `147.8` szczyt) oraz wskazano **`omlx/Qwen4-35B-A3B-oQ8e-mtp`** jako lidera konfiguracji z lokalnym oknem **`1 048 576` (1M)** tokenów (`~70 GB` RAM przy 1M); zsynchronizowano również opisy `Splash 1.7.5-m1`, `Inkling-2-Mini` (`DFlash2`), `flint-v1.1-MLX-8bit` i `Ternary-Bonsai-2.5-27B-mlx-2bit`.
- **4 Grudnia 2026 (oMLX `0.8.5` build `4100` & rekordowy `Qwen4-35B-A3B-oQ8e-mtp` — 34 modele):**
  - Dodano **`Qwen4-35B-A3B-oQ8e-mtp`** (`mlx-community/Qwen4-35B-A3B-oQ8e-mtp`, **`57.94 GB`** RAM, pełne okno **`1M` (`1 048 576`)**, 8-bit `oQ8e` + Lightning MTP + `activation_fp16_enabled: true`, VLM) na sam szczyt `opencode.json` i `opencode.json.remote`.
  - Pełny 4-etapowy benchmark `--stages all` (`bench_results/20261204_233027`): **4/4 PASS** (`repo` `48.5s`, `refactor_tree` **`36.7s / 125.0 tok/s`**, `bugfix_fs` `53.2s / 97.3 tok/s`, `bugfix_dpll` **`262.1s / 100.8 tok/s`** @47k — śr. **`103.4 tok/s`**, szczyt **`147.8 tok/s`**!).
- **4 Grudnia 2026 (oMLX `0.8.5rc2`, Splash `1.7.5-m1`, natywny `DFlash2` na `Inkling-2-Mini` oraz dodanie `flint-v1.1-MLX-8bit` i `Ternary-Bonsai-2.5-27B-mlx-2bit` — 33 modele):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`Splash 1.7.5-m1`**; `oMLX 0.8.5rc2` oficjalnie zamknął nasze zgłoszenie [`jundot/omlx#5753`](https://github.com/jundot/omlx/issues/5753) (ERNIE-5.5).
  - Przełączono natywnego `Inkling-2-Mini-oQ4e-mtp` na **`DFlash2`** (`#5808`): **3/3 PASS** (`310.4s`, śr. **`64.5 tok/s`**, DFlash2 `81.1%` / szczyt `95.4%`, `16.3 GB` RAM) vs `Inkling-2-Mini-oQ4e-mtp-SPLASH` na `1.7.5-m1`: **3/3 PASS** (`442.4s`, śr. **`97.9 tok/s`**, `104.0` / `100.0 tok/s` @70.8k).
  - Dodano **`flint-v1.1-MLX-8bit`** i **`Ternary-Bonsai-2.5-27B-mlx-2bit`** do `opencode.json` i `opencode.json.remote` (z zachowaniem `"${OMLX_API_KEY}"` w repo).
- **30 Listopada – 1 Grudnia 2026 (Aktualizacja Splash do `1.7.4-m1` & 3-etapowy benchmark `6/6 PASS`):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`Splash 1.7.4-m1`** (upstream `1.7.4`, zwalnianie sliding-window KV, odporny na crash cache SSD, +29% szybszy 16K prefill dla 27B na M1/M2).
  - Benchmark `omlx_bench.sh` (`--stages repo,refactor_tree,bugfix_fs`, `bench_results/20261130_235553`): **`Qwen3.8-27B-Uncensored-MLX-SPLASH`** **3/3 PASS** (**`80.5 tok/s`** śr., szczyt **`118.0 tok/s`**, `88.1` w `refactor_tree`, `83.5` w `bugfix_fs`); **`Inkling-2-Mini-oQ4e-mtp-SPLASH`** **3/3 PASS** (**`95.1 tok/s`** w `refactor_tree`, +8.7% vs `1.7.3-m1.1`).
- **28–29 Listopada 2026 (oMLX `0.8.5.dev1` build `3993`, Splash `1.7.3-m1.1` oraz dodanie `ERNIE-5.5-Flash-Preview` — 31 modeli):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.7.3-m1.1`**: re-test `Inkling-2-Mini-oQ4e-mtp-SPLASH` (`bench_results/20261128_220049`) = **PASS `122.0s`**, nowy rekord **`74.9 tok/s`** śr. (`+30.5%`, szczyt **`91.6 tok/s`**, `62.2 tok/s` @33k).
  - Dodano **`ERNIE-5.5-Flash-Preview`** (`baidu/ERNIE-5.5-Flash-Preview`, **`155.4 GB` RAM**, FP4+FP8 MoE, bundled DSpark MTP, text-only, 256k kontekstu) do `opencode.json` i `opencode.json.remote` (z zachowaniem `"${OMLX_API_KEY}"` w repo). Zgłoszono i zweryfikowano lokalnym hotfixem [`jundot/omlx#5753`](https://github.com/jundot/omlx/issues/5753) (M2 Ultra Metal `mx.log2` 1-ULP error w `ernie5_5/loading.py`): **PASS `401.4s`** (`bench_results/20261129_052435`), **`24.8 tok/s`** śr. / **`35.1 tok/s`** szczyt / **`26.7 tok/s`** @23.9k, DSpark MTP **`85.1%` / `3.08 tok/cykl`**.
- **27 Listopada 2026 (oMLX `0.8.4` build `3980`, Splash `1.7.3-m1` oraz dodanie `Inkling-2-Mini-oQ4e-mtp-SPLASH` — 30 modeli):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.7.3-m1`**, pobrano drafter `incoai/Inkling-2-Mini-DFlash2` (`944 MB`) i dodano **`Inkling-2-Mini-oQ4e-mtp-SPLASH`** do `opencode.json` i `opencode.json.remote`.
  - Benchmark porównawczy (`bench_results/20261127_020000`): natywny `Inkling-2-Mini-oQ4e-mtp` na `oMLX 0.8.4` = **PASS `112.9s`**, **`52.5 tok/s`** śr. (szczyt `71.6`, `16.6 GB` RAM, `5011 zn.`) vs `Inkling-2-Mini-oQ4e-mtp-SPLASH` na `Splash 1.7.3-m1` = **PASS `140.1s`**, **`57.4 tok/s`** śr. (szczyt `68.5`, `23.1 GB` RAM, `3426 zn.`).
- **23 Listopada 2026 (Usunięcie jawnego `apiKey` z repozytorium i rotacja klucza oMLX):**
  - Zastąpiono jawny klucz `apiKey` placeholderem `"${OMLX_API_KEY}"` w `opencode.json` i `opencode.json.remote` (z zachowaniem nowego, zrotowanego klucza lokalnie w `~/.config/opencode/opencode.json*`; `0` wycieków w plikach śledzonych przez git).
- **23 Listopada 2026 (oMLX `0.8.3` build `3879` & Splash `1.7.0-m1.1` — weryfikacja `Hy4-flash` i `Inkling-2-Mini`):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.7.0-m1.1`** (krytyczny hotfix `#75`) oraz zmigrowano `model_settings.json` do `v3` (`oMLX 0.8.3`).
  - Re-test na `oMLX 0.8.3`: **`Hy4-flash-oQ4h-mtp`** bez halucynacji i wycieku `<think>` (`#5534`/`#5476`, PASS `181.7s`, `35.7 tok/s`, MTP `84.9%`); **`Inkling-2-Mini-oQ4e-mtp`** przyspieszył do **`41.2 tok/s`** (`112.4s`, `-30%` czasu).
- **23 Listopada 2026 (Dodanie `Inkling-Small-mxfp4` — 29 modeli — oraz pełny benchmark 19/19 SSD PASS):**
  - Dodano **`Inkling-Small-mxfp4`** (`130.6 GB` RAM, VLM, MXFP4, `40.2 tok/s`, PASS `124.4s`) do `opencode.json` i `opencode.json.remote`.
  - Pełny test wszystkich **19 aktywnych modeli SSD** (`omlx_bench.sh`, `oMLX 0.8.2` + `Splash 1.7.0-m1` + `OpenCode v2.3.2`, `--timeout 600`): **19/19 PASS** (`0` błędów, `0` powtórzonych narzędzi; m.in. `Qwen3.8-27B-Uncensored-MLX-SPLASH` **`72.9 tok/s`**, `Qwen3.8-Flash-Next-oQ6e-mtp` **`64.2 tok/s`**, `oQ5e-mtp` **`61.0 tok/s`**, `flint-oQ8e` **`60.6 tok/s`**, `Hy4-flash-oQ4h-mtp` PASS `185.4s`).
- **21 Listopada 2026 (oMLX `0.8.2` build `3849`, Splash `1.7.0-m1` oraz dodanie `Hy4-flash-oQ4h-mtp` i `Inkling-2-Mini-oQ4e-mtp` — 28 modeli):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.7.0-m1`** oraz zweryfikowano pełną zgodność z **`oMLX 0.8.2`**.
  - Dodano do `opencode.json` i `opencode.json.remote` modele **`Hy4-flash-oQ4h-mtp`** (`123.6 GB` RAM, VLM, `oQ4h`, Lightning MTP `81.9%`, `35.0 tok/s` śr.) oraz **`Inkling-2-Mini-oQ4e-mtp`** (`17.5 GB` RAM, VLM, DSpark `76.0%`, `PASS` w `170.9s`, `38.2 tok/s` śr., `4778 zn.`).
- **20 Listopada 2026 (oMLX `0.8.0` build `3789`, Splash `1.6.1-m1.1` i naprawa `MiniMax-M3` `#5233`):**
  - Zaktualizowano `/opt/homebrew/bin/splash-m1` do **`1.6.1-m1.1`** oraz zaktualizowano opis serwera do stabilnego **`oMLX 0.8.0`**.
  - Zweryfikowano naprawę `jundot/omlx#5233` (PR `#5239`): `MiniMax-M3-ConfigI-MLX` przechodzi `omlx_bench.sh` przy `max_prompt=16376` (`25.1 tok/s` decode, `masked sparse path`, brak błędów Metal), a następnie przeniesiono model (`155.61 GiB`) na zewnętrzny dysk Seagate HDD ze znacznikiem `[HDD]` w `opencode.json` i `opencode.json.remote`.
  - Zaktualizowano binarkę OpenCode z `v2.2.7` do **`v2.3.2`** (`opencode upgrade`, wszystkie 26 modeli `omlx/*` ładują się bez ostrzeżeń).
- **13 Listopada 2026 (Splash 1.6.1-m1, `[HDD]` Huzar-SPLASH i usunięcie `GLM-5.3-Flash-oQ2e-mtp` — 26 modeli):**
  - Zaktualizowano silnik Splash do **`1.6.1-m1`** (`/opt/homebrew/bin/splash-m1`) i zweryfikowano `Qwen3.8-27B-Uncensored-MLX-SPLASH` w `omlx_bench.sh` (`PASS` w `197.2s`, śr. **`69.2 tok/s`**, szczyt **`91.2 tok/s`**).
  - Oznaczono `Qwen3.8-27B-FP16_huzar_v1-SPLASH` jako `[HDD]` w `opencode.json` i `opencode.json.remote` (`[HDD] Qwen3.8-27B-FP16_huzar_v1 (SPLASH)` / `[omlxremote] [HDD] ...`).
  - Usunięto `GLM-5.3-Flash-oQ2e-mtp` z `opencode.json` i `opencode.json.remote` (27 $\rightarrow$ **26** modeli), uznając zdecydowaną przewagę `Qwen3.8-Flash-Next-oQ5e-mtp`.
  - Odnotowano serwer `oMLX 0.8.0rc1` oraz zgłoszenie błędu `MiniMax-M3-ConfigI-MLX` (`https://github.com/jundot/omlx/issues/5233`, >4k kontekstu na M2 Ultra).
- **13 Listopada 2026 (Aktualizacja `GLM-5.3-Flash-oQ2e-mtp` do 512k kontekstu):**
  - Podniesiono `limit.context` dla `GLM-5.3-Flash-oQ2e-mtp` z `262144` (256k) do **`524288` (512k)** w `opencode.json` i `opencode.json.remote` (z zachowaniem `output: 32768` oraz `262144` dla `oQ4e-mtp`). Po stronie serwera oMLX skorygowano również `temperature` dla `oQ2e-mtp` do `1.0`.
- **12 Listopada 2026 (Wdrożenie 7 nowych modeli MLX/MTP oraz archiwizacja `[HDD]` 3 starszych modeli Qwen):**
  - Dodano 7 nowych modeli do `opencode.json` i `opencode.json.remote` (łącznie **27 modeli**): `Qwen3.8-Flash-Next-oQ6e-mtp`, `GLM-5.3-Flash-oQ4e-mtp`, `GLM-5.3-Flash-oQ2e-mtp`, `gemma-4-12B-it-oQ8e-mtp`, `gemma-4-31B-it-oQ6e-mtp`, `Ternary-Bonsai-2-27B-MTPLX-Optimized-Speed` oraz `Nanbeige4.3-33B-MLX-6bit` (512k kontekstu).
  - Dodano oznaczenie `[HDD]` dla 3 starszych modeli Qwen (`Qwen3-235B-A22B-MLX-4bit`, `Qwen3-Coder-Next-MLX-9bit`, `Qwen3.5-122B-A10B-MLX-9bit`) przeniesionych na zewnętrzny dysk `/Volumes/Seagate_Expansion_Drive/LLM` (odzyskano 328 GiB na wewnętrznym SSD).
  - Uzupełniono listę `favorite` w `~/.local/state/opencode/model.json`.
- **6–7 Listopada 2026 (Splash 1.6.0-m1, wyróżnienie Qwen 3.8 Flash i chrzest bojowy 225k kontekstu w OpenCode 2.2.5):**
  - Zaktualizowano silnik `/opt/homebrew/bin/splash-m1` do **`Splash 1.6.0-m1`** (zarządca pamięci `One memory ledger`, optymalizacja `Idle KV` #644, ANE FFN split `share 0.26` dla $\ge 551$ wierszy: 54.1 ms vs 70.0 ms GPU, generowanie `Qwen3.8-27B-Uncensored-MLX-SPLASH` z prędkością **50.2–62.0 tok/s** i TTFT **0.39s**).
  - Przesunięto oba najszybsze modele `Qwen3.8-Flash-Next-oQ5e-mtp` oraz `Qwen3.8-Flash-Next-MTPLX-Optimized-Speed` na sam szczyt listy `"models"` w `opencode.json` oraz `opencode.json.remote` i dodano oba modele (wraz z `DeepSeek-V4-Flash-0731-MXFP4-MLX` i `DeepSeek-V4-Flash-0731-AWQ`) do `favorite`.
  - Dodano czytelne etykiety wyświetlane (`"Qwen3.8-Flash-Next-oQ5e-mtp (Qwen 3.8 Flash · Lightning MTP · VLM)"` oraz `"Qwen3.8-Flash-Next-MTPLX-Optimized-Speed (Qwen 3.8 Flash · N-gram · VLM)"`), umożliwiające filtrowanie w pickerze `/models` również po wpisaniu `Qwen 3.8` ze spacją.
  - Usunięto przestarzałe pole `"attachment": true` (zastąpione w OpenCode 2.2.5 przez `"modalities": { "input": ["text", "image"] }`), eliminując ostrzeżenia normalizacji konfiguracji przy starcie.
  - Potwierdzono w długiej sesji produkcyjnej OpenCode (185+ tur narzędziowych, kontekst rosnący aż do **225 280 tokenów**), że `Qwen3.8-Flash-Next-oQ5e-mtp` z `"activation_fp16_enabled": true` utrzymuje **42.3 – 58.8 tok/s** (w tym **51.9 tok/s** przy 218.8k kontekstu i TTFT 1.38–3.29s dzięki Paged Prefix Cache).
- **4 Listopada 2026 (oMLX 0.7.4.dev1 & Splash 1.5.0-m1):**
  - Usunięto techniczny model pomocniczy `Qwen3.8-27B-DFlash2` (`DFlash2DraftModel`) z `opencode.json` i `opencode.json.remote` (dokładnie 20 modeli użytkowych).
  - Rozróżniono czytelnie etykiety par modeli 27B: `(SPLASH)` vs `(MLX DFlash2)`, a `Coder390` oznaczono zgodnie z faktycznym silnikiem jako `Qwen3.8-27B-Coder390 (VLM · MTP)`.
  - Odblokowano modalność `"image"` oraz `"attachment": true` dla wszystkich 8 modeli VLM (`Coder390`, `Flash-Next-oQ5e-mtp`, `Flash-Next-MTPLX-Optimized-Speed`, `MiniMax-M3-ConfigI-MLX`, `Qwen3.8-27B-Uncensored-MLX-SPLASH`, `UI-Venus-1.5-30B`, `Unlimited-OCR-8bit`, `olmOCR-2-7B-1025-8bit`).
- Dodano model `flint-oQ8e` (kontekst 262k, output 32k) do konfiguracji lokalnej (`opencode.json`) i zdalnej (`opencode.json.remote`).
- Przeprowadzono chrzest bojowy i test obciążeniowy modelu `omlx/DeepSeek-V4-Flash-0731-MXFP4-MLX` na kontekście 171k tokenów (udokumentowano w sekcji poniżej oraz w README.md).
- Dodano `opencode.json.remote` z adresem `http://100.123.37.101:8000/v1` (Tailscale/VPN) umożliwiający uruchamianie OpenCode na laptopie ze zdalnym serwerem oMLX na Mac Studio.
- Zainicjalizowano repozytorium Git i podłączono remote `git@github.com:wojcio/open_code_config.git`.

## 🧪 Chrzest Bojowy i Use Case: DeepSeek-V4-Flash-0731-MXFP4-MLX (171k tokenów)
- **Kontekst testu:** Rzeczywiste zapytanie agenta OpenCode w rozbudowanej sesji roboczej (prompt wejściowy: **171 334 tokeny**).
- **Sprzęt:** Mac Studio M2 Ultra 192GB Unified Memory.
- **Wyniki testu:**
  - **VRAM / Unified Memory:** Szczytowe zużycie **~175.2 GB** bez ryzyka OOM.
  - **Prefill (Prompt Processing):** GPU Metal 95–100% obciążenia przez **691.53 s** (~11.5 min) z przepustowością ~248 tok/s.
  - **Generacja (Decoding):** Wywołanie narzędzia (`tool_calls`) przy 476 tokenach (22.5 tok/s) z aktywacją wieloetapowego MTP (accept rate 86.7%, 3.11 tok/cykl).
  - **Wydajność Paged Prefix Cache:** Druga tura odzyskała **171 332 tokeny** z cache w **868 ms**, skracając czas oczekiwania na pierwszy token z 691 s do zaledwie 18 s. Generacja 1 432 tokenów zajęła 86.9 s (21.1 tok/s, `stop`).
- **Wnioski:** Konfiguracja jest w 100% stabilna przy pracy z gigantycznym oknem kontekstowym. Przy nowych tematach zaleca się reset sesji OpenCode, aby uniknąć 11-minutowego prefillu początkowego.

