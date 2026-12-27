# OpenCode Configuration

Global configuration repository for [OpenCode](https://opencode.ai) with the [oMLX](https://github.com/vllm-project) inference server on Apple Silicon, in two variants: **local** (OpenCode on the same host) and **remote** (access over Tailscale / VPN).

## Setup

Place `opencode.json` in your OpenCode configuration directory:
- **macOS/Linux**: `~/.config/opencode/opencode.json`

### Remote Client (e.g. Laptop over Tailscale / VPN)
To run OpenCode on a laptop connecting to the Mac Studio oMLX server (`100.123.37.101`):
```bash
cp opencode.json.remote ~/.config/opencode/opencode.json
```

The remote variant registers the provider under the ID **`omlxremote`** and every
model's display `name` starts with the marker **`[omlxremote] `**. The `/models`
picker (v2.1.1) renders a flat list without section separators, so the marker in
the display name is the visible separator: each server-hosted entry is labelled
in place, e.g. `[omlxremote] Qwen3.8-27B-Uncensored-MLX-SPLASH`. Typing
`omlxremote` in the picker filter isolates only those models. Display names are
cosmetic — the model ID sent to the server is unchanged.

Provider conventions:

| Variant             | Provider ID    | Endpoint                    |
| ------------------- | -------------- | --------------------------- |
| `opencode.json`     | `omlx`         | `http://127.0.0.1:8000/v1`  |
| `opencode.json`     | `splash_loop`  | `http://127.0.0.1:8001/v1` *(Looped-Qwen4 `T=3`, Splash `1.9.2-m1` / SplashControl `v1.41.0` + LoRA `qwen4-hermes`)* |
| `opencode.json.remote` | `omlxremote` | `http://100.123.37.101:8000/v1` |
| `opencode.json.remote` | `splashloopremote` | `http://100.123.37.101:8001/v1` |


## 🏆 Recommended Leader (1M Local Context): `omlx/Qwen4-35B-A3B-oQ8e-mtp`

Placed at the very top of the `/models` picker in both `opencode.json` and `opencode.json.remote`, **`mlx-community/Qwen4-35B-A3B-oQ8e-mtp`** is the new overall leader of this Mac Studio M2 Ultra (192 GB) setup on **`oMLX 0.8.5` (build `4100`)**:

- **Full local 1M context (`1 048 576` tokens, `32 768` output):** Only **10 of 40 layers** use full KVCache (`~10–12 GiB` @1M with 8-bit TurboQuant KV). Combined with **`57.94 GB`** weights (including the full 23 GB N-gram table resident in RAM, no SSD offload), a full **1M-token session fits in `~70 GB` RAM** (leaving >105 GB headroom under the 186 GB ceiling!).
- **Multi-stage benchmark leader (`omlx_bench.sh --stages all`, `--variant high --timeout 300`, `2026-12-04`):** **4/4 PASS** in **`406.1s`** total (first tested model to pass all 4 stages including the hard `bugfix_dpll` SAT-solver!) at **`103.4 tok/s`** overall avg / **`147.8 tok/s`** peak (Lightning MTP `75.4%`, up to `5.57 tok/cycle`).

| Model (Dec 2026 Multi-Stage Runs) | Engine | RAM | Score | Avg / Peak `tok/s` | Max Local Context |
| :--- | :--- | ---: | :---: | :---: | :---: |
| 🏆 **`omlx/Qwen4-35B-A3B-oQ8e-mtp`** (`DFlash2`) | `oMLX 0.8.6rc1` + `DFlash2` + FP16 | `57.2 GB` | **4/4 PASS** *(`401.4s`, incl. `bugfix_dpll`)* | **`99.0–103.4`** / **`153.9`** | **`1 048 576` (1M)** |
| 🔓 **`omlx/Qwen4-35B-A3B-Uncensored-oQ4e-mtp`** | `oMLX 0.8.6rc1` + `DFlash2` + FP16 | **`34.0 GB`** | **3/3 PASS** *(`141.2s`, `bugfix_fs` `19.9s`)* | **`105.8`** / **`178.4`** | **`1 048 576` (1M)** |
| 🔓 **`omlx/Qwen4-35B-A3B-abliterated-MLX-43GB`** | `oMLX 0.8.6rc1` + `DFlash2` + FP16 | `41.7 GB` | **3/3 PASS** *(`140.1s`, only `11` turns)* | `81.9` / **`105.6`** | **`1 048 576` (1M)** |
| `omlx/Inkling-2-Mini-oQ4e-mtp-SPLASH` | `Splash 1.7.5-m1` + `DFlash2` | `23.1 GB` | **3/3 PASS** *(3/4 in `all`)* | **`97.9`** / **`104.0+`** | `262 144` (256k) |
| `omlx/Qwen3.8-27B-Uncensored-MLX-SPLASH` | `Splash 1.7.4-m1` + `DFlash2` | `27.3 GB` | **3/3 PASS** | **`80.5`** / **`118.0`** | `262 144` (256k) |
| `omlx/Inkling-2-Mini-oQ4e-mtp` | `oMLX 0.8.5rc2` + native `DFlash2` | **`16.3 GB`** | **3/3 PASS** | **`64.5`** / **`73.3+`** | `262 144` (256k) |
| `omlx/flint-oQ8e` | `oMLX 0.8.5rc2` | `39.4 GB` | **2/3 PASS** | **`65.2`** | `262 144` (256k) |

---

## 🧠 100% Offline Plan → Build Workflow (`Tab` in OpenCode v2.4.5)

Both `opencode.json` (`omlx/*`) and `opencode.json.remote` (`omlxremote/*`) use OpenCode v2's native `"agents"` block for a completely local, offline two-stage workflow:

- **`plan` agent (read-only architectural planner):** **`Qwen3.8-Flash-Next-oQ6e-mtp`** (`141.1 GB` RAM, 6-bit iMatrix, `256k`, `60–100 tok/s`, VLM) with an embedded `"system"` contract enforcing exact file paths, target symbols/signatures, invariants, explicit Non-Goals, and verification commands (preserving OpenCode's native read-only permissions and `~/.opencode/plan/*` write access).
- **`build` agent (default primary executor) & top-level `"model"`:** **`Qwen4-35B-A3B-oQ8e-mtp`** (`57.9 GB` RAM, 8-bit `oQ8e`, **`1M` local context**, `103–154 tok/s`, VLM).
- **`explore` / `general` subagents:** Intentionally left without a hardcoded model so they **inherit the active agent's model** (`0` unwanted swaps mid-phase).
- **Automatic LRU swap (`oMLX 0.8.5`):** Both models have `is_pinned: false`. Pressing `Tab` (`plan` → `build`) triggers a single clean LRU eviction (`141.1 GB` unloaded in **`1.8s`**, `57.9 GB` `Qwen4` loaded in **`14.6s`** = **`16.4s` total swap**, `0` HTTP 507 errors). Reverse swap (`build` → `plan`) takes **`33.8s`**.
- **E2E Verification (`refactor_tree` / `CanItEdit 24_tree_abstractions`, 2026-12-05):**
  - Phase 1 (`--agent plan`, no `--model` flag): `193.6s` *(incl. 34.1s cold load)*, `5` turns on `oQ6e` (`60.3–100.3 tok/s`), `10 835`-char plan, `solution.py` untouched, `0` swaps from `title`/`explore`.
  - Phase 2 (`--agent build`, no `--model` flag): `193.2s` *(incl. `16.4s` LRU swap)*, `15` turns on `Qwen4` (`18 644` tokens, peak **`153.9 tok/s`**, TTFT `0.47–1.29s`), **100% hidden unit tests PASS**.
- 📄 **Full Case Study Report (PL):** 👉 **[Qwen4 na oMLX (`Qwen4.md`)](Qwen4.md)**

---

## Configured Models

The local variant (`opencode.json`) connects to the local OpenAI-compatible
endpoint at `http://127.0.0.1:8000/v1`; the remote variant (`opencode.json.remote`)
uses the same port over the VPN address `http://100.123.37.101:8000/v1`.
The `models` list mirrors the **32 active chat/vision models** configured on the oMLX server (`oMLX 0.8.9` + `Splash M1 1.9.2-m1`, 186 GB RAM ceiling, OpenCode CLI `v2.6.7`), plus a single universal **`splash_loop/default`** (`Qwen 4 Looped`, `1M`) entry on port **`8001`** (`http://127.0.0.1:8001/v1`) that always routes to whichever `Qwen4-35B-A3B` variant is currently active in `SplashControl v1.41.0` or `run-looped-qwen4.sh`.

### Splash (`:8001`) — 4 Registered `Qwen4-35B-A3B` Models (`Splash 1.9.2-m1` / `SplashControl v1.41.0`)

Four `Qwen4-35B-A3B` variants are registered in `~/Library/Application Support/Splash/models/` (with `qwen4-t3` / `qwen4-t2` loop adapters and `~/lora/qwen4-hermes` / `~/lora/qwen4-opencode` LoRAs, `maxContext: 1M`, `maxMemory: 128G`, `maxCacheDisk: 64G`, `kvFormat: int8`, `reasoningEffort: max`):

| Model in Splash (`:8001`) | Quantization (`config.json`) | Disk | RAM (Splash) | Vision (VLM) | Censorship | Key Differences |
| :--- | :--- | ---: | ---: | :---: | :---: | :--- |
| **`dsif2012/Qwen4-35B-A3B-Uncensored-oQ4e-mtp`** *(active default)* | **4-bit `oQ4e`** (`base=4-bit`, `gs=64`, `624× 8-bit`) | `32.8 GiB` | ~`20 GB` | **Yes** | Uncensored | Lightest & fastest VLM variant; active default in `SplashControl` (`qwen4-t3` + `qwen4-hermes` LoRA). |
| **`mlx-community/Qwen4-35B-A3B-oQ8e-mtp`** | **Full 8-bit `oQ8e`** (`base=8-bit`, `gs=64`, `389` 8-bit overrides) | `57.8 GiB` | ~`35 GB` | **Yes** | Official | Pure untouched Alibaba weights (no abliteration noise); reference logic/coding precision. |
| **`mlx-community/Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp`** | **Full 8-bit `oQ8e`** *(identical quant: `389` 8-bit overrides)* | `57.8 GiB` | ~`35 GB` | **Yes** | Abliterated | Technically identical to official `oQ8e` (same size, MTP & VLM) — only difference is Huihui abliteration removing refusals (**4/4 PASS** in `T=3`). |
| **`orcarouter/Qwen4-35B-A3B-abliterated-MLX`** *(`43GB`)* | **Mixed 4/5/6/8-bit** *(NOT full Q8: `base=4-bit`, `484× 8-bit`, `122× 6-bit`, `16× 5-bit`)* | `40.1 GiB` | ~`26 GB` | **No** (`--language-only`) | Abliterated | `~18 GiB` lighter than full Q8 and **text-only** (no vision encoder); fewest turns in benchmarks. |

*(A 5th Qwen 4 variant, **`ukisai/Swift-Qwen4-35B-A3B-MLX-8bit`** — `57.4 GiB`, full 8-bit VLM, `-25%` to `-57%` shorter `<think>` — is installed in oMLX `:8000` only, not in SplashControl.)*

### Qwen 4 (1M), Mistral 5 Nano (1M) & Meta Dense 30B (1M)
- `omlx/Qwen4-35B-A3B-oQ8e-mtp` (**default & `build` agent**, **`1M` context**, **`58.8 GB` RAM**, `incoai` DFlash2, **4/4 PASS**, peak **`156.5 tok/s`**, vision)
- `omlx/Swift-Qwen4-35B-A3B-MLX-8bit` (UkisAI 8-bit VLM, **`1M`**, `57.6 GB` RAM, `-56.6%` `<think>`, `1.85×` faster coding, **`185.0 tok/s`** JSON)
- `omlx/Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp` (full 8-bit Abliterated VLM, **`1M`**, `58.6 GB` RAM, TTFT `0.23s`, **`147.2 tok/s`**)
- `omlx/Qwen4-35B-A3B-Uncensored-oQ4e-mtp` (4-bit Uncensored VLM, **`1M`**, `34.0 GB` RAM, **3/3 PASS**, peak **`178.4 tok/s`**)
- `omlx/Qwen4-35B-A3B-abliterated-MLX-43GB` (OrcaRouter mixed 4/5/6/8-bit, **`1M`**, `41.7 GB` RAM, text-only, **3/3 PASS** in `140.1s` / `11` turns)
- `omlx/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp` (Mistral 5 Nano 95B-A7B, MXFP4, **`1M`**, `54.6 GB` RAM, VLM, MTP `74.6%`, **`84.0–96.1 tok/s`** on `oMLX 0.8.8/0.8.9`)
- `omlx/NemoChonk-Nano-95B-A7B-Uncensored-MLX-MXFP4-BF16-Vision-MTP` (Mistral 5 Nano Uncensored, MXFP4+BF16, **`1M`**, `63.4 GB` RAM, VLM, `30.1–30.6 tok/s`)
- `omlx/Muse-Glimmer-1.5-30B-oQ6e` (Meta Dense 30B 6-bit iMatrix + DFlash2, **`1M`**, `29.2 GB` RAM, VLM, **`60.0–63.6 tok/s`** on `oMLX 0.8.9`)

### Flash, MoE & Lightweight (SSD)
- `omlx/Qwen3.8-Flash-Next-oQ5e-mtp` (**67.5–97 tok/s**, VLM, `119.9 GB` RAM)
- `omlx/Qwen3.8-Flash-Next-oQ6e-mtp` (**`plan` agent**, **60.3–100.3 tok/s**, VLM, `141.1 GB` RAM)
- `omlx/GLM-5.3-Flash-oQ4e-mtp` (320B MoE + `incoai/GLM-5.3-Flash-DFlash2`, `174.7 GB` RAM, **`33.1–40.8 tok/s`**, TTFT `0.16–0.22s`, VLM)
- `omlx/Inkling-2-Mini-oQ4e-mtp-SPLASH` (`external_engine: splash`, `23.1 GB` RAM, **3/3 PASS**, **`97.9 tok/s`** avg, VLM)
- `omlx/Inkling-2-Mini-oQ4e-mtp` (native oMLX `DFlash2`, `16.3 GB` RAM, **3/3 PASS**, **`64.5 tok/s`** avg, VLM)
- `omlx/gemma-4-12B-it-oQ8e-mtp` (8-bit Any-to-Any VLM/Audio, `13.0 GB` RAM, **51.4–68.4 tok/s**)
- `omlx/Ternary-Bonsai-2.5-27B-mlx-2bit` (2-bit Hadamard VLM, `8.26 GB` RAM, `30.1 tok/s`)
- `omlx/Qwen3.8-27B-Uncensored-MLX-SPLASH` (`external_engine: splash`, `15 GB` RAM, **3/3 PASS**, **`80.5 tok/s`** avg / **`118.0 tok/s`** peak)
- `omlx/Qwen3.8-27B-Uncensored-MLX` (native MLX DFlash2, `15 GB` RAM)

### Vision, OCR, GUI & Classifier (SSD)
- `omlx/UI-Venus-1.5-30B-A3B-qx86-hi-mlx` (UI/UX vision, `30 GB` RAM, `54.7 tok/s`)
- `omlx/offstage-macos-cua-v2-8b-mlx-8bit` (macOS GUI grounding, `9.26 GB` RAM, `61.6 tok/s`)
- `omlx/Unlimited-OCR-2-8bit` (Baidu Unlimited-OCR v2, `3.72 GB` RAM, `128k`, **`170.1 tok/s`**)
- `omlx/GLM-OCR-8bit` (ZAI GLM-OCR 1.1B, `1.51 GB` RAM, `128k`, **`221.1 tok/s`**)
- `omlx/granite-docling-v2-2b-mlx` (IBM Docling v2, `2.85 GB` RAM, `128k`, `49.9 tok/s`)
- `omlx/kev-9b-8bit` (Qwen3.5-9B decision/classifier, `8.99 GB` RAM, `temp=0.0`)

### Archived Models (`[HDD]` on `/Volumes/Seagate_Expansion_Drive/LLM`)
- `omlx/DeepSeek-V4-Flash-0731-MXFP4-MLX`, `omlx/ERNIE-5.5-Flash-Preview`, `omlx/Hy4-flash-oQ4h-mtp`, `omlx/Inkling-Small-mxfp4`, `omlx/MiniMax-M3-ConfigI-MLX`, `omlx/flint-v1.1-MLX-8bit`, `omlx/Laguna-S-2.1-MLX-8bit`, `omlx/Qwen3.8-27B-FP16_huzar_v1`, `omlx/Qwen3.8-27B-FP16_huzar_v1-SPLASH`

SPLASH variants inside oMLX (`*-SPLASH`) are separate model IDs (`external_engine: "splash"`), while `splash_loop/default` connects directly to standalone Splash M1 on port `8001`. Helper drafter checkpoints (`incoai/Qwen4-35B-A3B-DFlash2`, `GLM-5.3-Flash-DFlash2`, `Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit`, `Qwen3.8-27B-DFlash2`, `Inkling-2-Mini-DFlash2`) are excluded from the chat picker.

## 🧪 Case Study: Chrzest bojowy DeepSeek-V4-Flash (171k tokenów kontekstu)

Weryfikacja zachowania lokalnego serwera oMLX oraz klienta OpenCode pod ekstremalnym obciążeniem na platformie Mac Studio M2 Ultra (192 GB RAM):

- **Model:** `omlx/DeepSeek-V4-Flash-0731-MXFP4-MLX` (waga modelu w pamięci: ~160 GB).
- **Zadanie testowe:** Wywołanie w długiej sesji roboczej OpenCode skutkujące promptem o wielkości **171 334 tokenów**.
- **Wyniki i metryki:**
  - **Użycie pamięci (Unified Memory):** Alokacja wzrosła do **~175.2 GB** (model + KV cache dla 171k tokenów). Zero błędów OOM, pełna stabilność systemu macOS.
  - **Czas prefillu (TTFT / Prompt Processing):** **691.53 s** (~11.5 min) przy ciągłym, 95–100% obciążeniu akceleratora Metal GPU (średnia prędkość prefillu ~248 tok/s).
  - **Generacja z MTP (Multi-Token Prediction):** Wygenerowano 476 tokenów z wywołaniem narzędzia w 21 s (**22.5 tok/s**), ze współczynnikiem akceptacji MTP na poziomie **86.7%** (3.11 tok/cykl).
  - **Paged Prefix Cache w kolejnej turze:** Po wykonaniu narzędzia oMLX zrekonstruował **171 332 tokeny** z cache w zaledwie **868 ms**, doliczając sufiks 1 776 tokenów w 9 s. Druga tura wygenerowała 1 432 tokeny w 86.9 s (**21.1 tok/s**, `finish_reason=stop`).
- **Wnioski i rekomendacje:**
  - Architektura oMLX na Apple Silicon bez problemu radzi sobie z gigantycznym oknem kontekstowym (>170k tokenów).
  - Przy rozpoczynaniu nowego, niepowiązanego zadania warto utworzyć nową sesję w OpenCode, by uniknąć długiego prefillu cold-start. W sesjach wieloturowych Paged Prefix Cache redukuje kolejne odpowiedzi do kilkunastu sekund.

## Changelog

### 2026-12-27 — Docs Sync, Splash `1.9.2-m1` / `SplashControl v1.41.0` & 4 Splash Models Comparison (**32 `omlx/*` + 1 `splash_loop/default`**)
- Updated `README.md`, `Qwen4.md`, and `GEMINI.md` to match the live stack (`oMLX 0.8.9`, `Splash M1 1.9.2-m1`, `SplashControl v1.41.0`, `OpenCode v2.6.7`, `Hermes v1.1.0`), active LoRAs (`~/lora/qwen4-hermes` / `qwen4-opencode`), and the pruned **32-model** catalog (removing 14 retired entries).
- Added a full comparison table of the **4 `Qwen4-35B-A3B` models registered in Splash (`:8001`)**: `dsif2012` 4-bit `oQ4e` VLM Uncensored (active default), `mlx-community` official 8-bit `oQ8e` VLM, `Huihui` 8-bit `oQ8e` Abliterated VLM, and `orcarouter` mixed 4/5/6/8-bit `43GB` text-only (plus `Swift-Qwen4-35B-A3B-MLX-8bit` in oMLX).

### 2026-12-13 — Splash `1.8.0-m1.1` Upgrade
- Upgraded `/opt/homebrew/bin/splash-m1` to **`Splash 1.8.0-m1.1`** (`-4%` to `-8%` long-prompt TTFT on Qwen4, M1/M2 `nvfp4`/`Q8_0` optimizations, Inkling-2-Mini LoRA support) and pruned 16 older Splash builds (`SPLASH_M1_KEEP=2`).

### 2026-12-12 — OpenCode `v2.5.1`, Splash `1.8.0-m1`, `incoai/Qwen4-35B-A3B-DFlash2` & Add `Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp` (**42 Models**)
- Upgraded OpenCode CLI to **`v2.5.1`** and `/opt/homebrew/bin/splash-m1` to **`Splash 1.8.0-m1`**.
- Switched Qwen 4 `dflash_draft_model` to long-context **`incoai/Qwen4-35B-A3B-DFlash2`** (`754 MB`; `Qwen4-35B-A3B-oQ8e-mtp` smoke test: **`156.5 tok/s`**).
- Added **`Huihui-Qwen4-35B-A3B-abliterated-oQ8e-mtp`** (`mlx-community`, 8-bit abliterated VLM, `1M` context, `58.59 GB` RAM, `0.23s` TTFT, **`147.2 tok/s`**) to `opencode.json` and `opencode.json.remote`.

### 2026-12-09 — Add OCR v2 (`Unlimited-OCR-2-8bit`, `GLM-OCR-8bit`) & macOS CUA v2 (`offstage-macos-cua-v2-8b-mlx-8bit`) (**41 Models**)
- Downloaded and added 3 natively supported VLM models to `opencode.json` and `opencode.json.remote` (smoke-tested live on `oMLX 0.8.6rc1`):
  - **`GLM-OCR-8bit`** (`1.51 GB` RAM, `128k` context, `1.32s` load, **`221.1 tok/s`**, `"Text Recognition:"`).
  - **`Unlimited-OCR-2-8bit`** (`3.72 GB` RAM, `128k` context, `0.25s` TTFT, **`170.1 tok/s`**, bounding-box `<PAGE><BLOCK>` output with `"Multi page parsing."`).
  - **`offstage-macos-cua-v2-8b-mlx-8bit`** (`9.26 GB` RAM, `32k` context, `qwen3_vl`, **`61.6 tok/s`**, macOS GUI grounding).

### 2026-12-09 — Upgrade OpenCode CLI to `v2.5.0` (**38 Models**)
- Audited `~/.config/opencode/` (`cli.json`, `package.json`) for `v2.5.0` `plugin.use` policy compatibility (`0` custom Git/URL plugins) and upgraded OpenCode CLI from `v2.4.6` → **`v2.5.0`** (`MCP connection pooling`, `Home search`); verified all **`38`** `omlx/*` models via `opencode models`.

### 2026-12-08 — OpenCode `v2.4.6`, Splash `1.7.8-m1` & Add `mlx-community/kev-9b-8bit` (**38 Models**)
- Upgraded OpenCode CLI to **`v2.4.6`** and `/opt/homebrew/bin/splash-m1` to **`Splash 1.7.8-m1`**.
- Downloaded and added **`kev-9b-8bit`** (`mlx-community/kev-9b-8bit`, calibrated `Qwen3.5-9B` decision/classifier model, 8-bit MLX, **`8.99 GB`** RAM, `256k` context, `4k` output, `temperature: 0.0`) to `opencode.json` and `opencode.json.remote` (smoke-tested on oMLX: `3.5s` load, `0.28s` TTFT, `222.9 tok/s` prompt eval).

### 2026-12-08 — Keep `orcarouter/Qwen4-35B-A3B-abliterated-MLX-43GB` & Remove `34GB` (**37 Models**)
- Benchmarked both `orcarouter` abliterated Qwen 4 variants with `1M` context + `DFlash2`:
  - **`Qwen4-35B-A3B-abliterated-MLX-43GB`** (`41.7 GB` RAM, mixed 5/6/8-bit, zero 4-bit layers): **3/3 PASS** in **`140.1s`** (fewest total turns: `11`, `refactor_tree` `43.1s` / 4 turns, `81.9` avg / `105.6 tok/s` peak) — **kept**.
  - **`Qwen4-35B-A3B-abliterated-MLX-34GB`** (`33.1 GB` RAM, `3/3 PASS` in `145.3s`, `89.3` avg / `135.2 tok/s` peak) — **deleted from SSD and configs** (`+33.8 GB` freed; strictly dominated by `43GB` and `Uncensored-oQ4e-mtp` VLM).

### 2026-12-07 — oMLX `0.8.6rc1` (build `4147`), Splash `1.7.7-m1.1`, `Qwen4` `DFlash2` (`178.4 tok/s` Peak!) & Add `Qwen4-35B-A3B-Uncensored-oQ4e-mtp` + `granite-docling-v2-2b-mlx` (**36 Models**)
- Upgraded `/opt/homebrew/bin/splash-m1` to **`Splash 1.7.7-m1.1`** and enabled **`RadixArk/Qwen4-35B-A3B-Dflash2`** (`0.79 GB`) on `oMLX 0.8.6rc1`:
  - `Qwen4-35B-A3B-oQ8e-mtp` + `DFlash2`: **4/4 PASS** in **`401.4s`** (`2.83 tok/cycle`, `bugfix_fs` `25.5s`, `repo` `35.9s`, `57.2 GB` RAM).
  - Added **`Qwen4-35B-A3B-Uncensored-oQ4e-mtp`** (`dsif2012`, `34.0 GB` RAM, `1M` context, `DFlash2`, VLM): **3/3 PASS** in `141.2s` (`bugfix_fs` **`19.9s`**!), **`105.8 tok/s`** avg, **new machine peak `178.4 tok/s`**!
  - Added **`granite-docling-v2-2b-mlx`** (`ibm-granite`, official 8-bit MLX VLM, `2.85 GB` RAM, `128k` context, `49.9 tok/s`).
  - Also downloaded `sliderforthewin/Looped-Qwen4-35B-A3B` (`0.35 GB` adapter for `Splash 1.7.7-m1.1`).

### 2026-12-05 — 100% Offline Plan → Build Agents (`oQ6e` → `Qwen4` 1M) & New Default Model
- Configured OpenCode v2.4.5 native `"agents"` in `opencode.json` and `opencode.json.remote` (`0` normalization warnings):
  - `agents.plan`: `Qwen3.8-Flash-Next-oQ6e-mtp` (`141.1 GB`, 6-bit) + inline executor-ready `"system"` blueprint contract (native read-only permissions & `~/.opencode/plan/*` preserved).
  - `agents.build` & top-level `"model"`: `Qwen4-35B-A3B-oQ8e-mtp` (`57.9 GB`, `1M` context, `default_agent` remains `build`).
  - `explore` / `general`: unset so subagents inherit the active agent's model (`0` mid-phase swaps).
- Verified E2E offline on `refactor_tree` (`CanItEdit 24_tree_abstractions`): Phase 1 (`plan` on `oQ6e`, `193.6s`, `60.3–100.3 tok/s`, file untouched) → automatic oMLX LRU swap (`16.4s`, `0` HTTP 507, `0` title-agent swaps) → Phase 2 (`build` on `Qwen4`, `193.2s`, peak **`153.9 tok/s`**, **100% hidden unit tests PASS**). Published full case study report in **[`Qwen4.md`](Qwen4.md)**.

### 2026-12-05 — Local **1M (`1 048 576`) Context** & Leader Highlight for `Qwen4-35B-A3B-oQ8e-mtp`
- Raised `limit.context` for **`omlx/Qwen4-35B-A3B-oQ8e-mtp`** to full native **`1 048 576` (1M)** tokens (`output: 32 768`) in `opencode.json` and `opencode.json.remote` (matching oMLX and Hermes 1:1; ~57.9 GB weights + ~10–12 GiB 8-bit TurboQuant KV @1M across 10/40 KVCache layers = ~70 GB RAM total).
- Updated `README.md` & `GEMINI.md` with the December multi-stage benchmark matrix (`4/4 PASS`, `103.4 tok/s` avg / `147.8` peak) and designated **`Qwen4-35B-A3B-oQ8e-mtp`** as the recommended local 1M-context leader.

### 2026-12-04 — oMLX `0.8.5` (build `4100`) & Add `Qwen4-35B-A3B-oQ8e-mtp` (**34 Models**, New Speed & Quality Record!)
- Added **`Qwen4-35B-A3B-oQ8e-mtp`** (`mlx-community/Qwen4-35B-A3B-oQ8e-mtp`, `57.94 GB` RAM with full 23 GB N-gram table in RAM, `trust_remote_code: true`, `activation_fp16_enabled: true`, Lightning MTP, VLM) at the top of `opencode.json` and `opencode.json.remote`.
- Full 4-stage `omlx_bench.sh --stages all` (`bench_results/20261204_233027`): **4/4 PASS** (`repo` `48.5s / 76.4 tok/s`, `refactor_tree` `36.7s / 125.0 tok/s` peak **`147.8 tok/s`**, `bugfix_fs` `53.2s / 97.3 tok/s`, `bugfix_dpll` `262.1s / 100.8 tok/s` @47k — overall avg **`103.4 tok/s`**!).

### 2026-12-04 — oMLX `0.8.5rc2` (build `4079`), Splash `1.7.5-m1`, Native `DFlash2` on `Inkling-2-Mini` & Add `flint-v1.1-MLX-8bit` + `Ternary-Bonsai-2.5-27B-mlx-2bit` (**33 Models**)
- Verified `oMLX 0.8.5rc2` (officially fixed our [`jundot/omlx#5753`](https://github.com/jundot/omlx/issues/5753) ERNIE-5.5 M2 Ultra bug) and upgraded `/opt/homebrew/bin/splash-m1` to **`Splash 1.7.5-m1`**.
- Switched native **`Inkling-2-Mini-oQ4e-mtp`** to oMLX `DFlash2` (`#5808`): **3/3 PASS** in `310.4s` (`64.5 tok/s` avg, DFlash2 `81.1%` / peak `95.4%` `5.43 tok/cycle`, `16.3 GB` RAM) vs **`Inkling-2-Mini-oQ4e-mtp-SPLASH`** on `Splash 1.7.5-m1`: **3/3 PASS** in `442.4s`, **`97.9 tok/s`** avg (`104.0` / `100.0 tok/s` @70.8k).
- Added **`flint-v1.1-MLX-8bit`** (`39.4 GiB`, `64.9 tok/s` in `repo`) and **`Ternary-Bonsai-2.5-27B-mlx-2bit`** (`8.26 GB` RAM, VLM, `30.1 tok/s`) to `opencode.json` and `opencode.json.remote`.

### 2026-11-30/12-01 — Splash `1.7.4-m1` Upgrade & 3-Stage Benchmark (`6/6 PASS`)
- Upgraded `/opt/homebrew/bin/splash-m1` to **`Splash 1.7.4-m1`** (upstream `1.7.4` sliding-window KV release, crash-safe SSD cache, M1/M2 `#108` +29% 16K prefill on 27B).
- 3-stage `omlx_bench.sh` (`repo,refactor_tree,bugfix_fs`, `bench_results/20261130_235553`): **`Qwen3.8-27B-Uncensored-MLX-SPLASH`** **3/3 PASS** (`80.5 tok/s` avg, peak **`118.0 tok/s`**, `88.1` / `83.5 tok/s` on CanItEdit); **`Inkling-2-Mini-oQ4e-mtp-SPLASH`** **3/3 PASS** (`95.1 tok/s` on `refactor_tree`, +8.7% vs `1.7.3-m1.1`).

### 2026-11-28/29 — oMLX `0.8.5.dev1` (build `3993`), Splash `1.7.3-m1.1` & Add `ERNIE-5.5-Flash-Preview` (**31 Models**)
- Upgraded Splash to **`1.7.3-m1.1`** (`/opt/homebrew/bin/splash-m1`): `Inkling-2-Mini-oQ4e-mtp-SPLASH` jumped `+30.5%` to **`74.9 tok/s`** avg (peak **`91.6 tok/s`**, `62.2 tok/s` @33k, PASS `122.0s` in `bench_results/20261128_220049`).
- Added **`ERNIE-5.5-Flash-Preview`** (`baidu/ERNIE-5.5-Flash-Preview`, 155.4 GB actual RAM, FP4+FP8 MoE, bundled DSpark MTP, `trust_remote_code: true`, 256k context) to `opencode.json` and `opencode.json.remote`; filed & locally verified fix [`jundot/omlx#5753`](https://github.com/jundot/omlx/issues/5753) (**PASS `401.4s`**, **`24.8 tok/s`** avg / **`35.1 tok/s`** peak / **`26.7 tok/s`** @23.9k, DSpark MTP **`85.1%` / `3.08 tok/cycle`**).

### 2026-11-27 — oMLX `0.8.4` (build `3980`), Splash `1.7.3-m1` & Add `Inkling-2-Mini-oQ4e-mtp-SPLASH` (**30 Models**)
- Upgraded Splash to **`1.7.3-m1`** (`/opt/homebrew/bin/splash-m1`) and downloaded `incoai/Inkling-2-Mini-DFlash2` (`944 MB`).
- Added **`Inkling-2-Mini-oQ4e-mtp-SPLASH`** (`external_engine: "splash"`, `23.1 GB` RAM, PASS `140.1s`, **`57.4 tok/s`** avg / `68.5 tok/s` peak) alongside native **`Inkling-2-Mini-oQ4e-mtp`** on `oMLX 0.8.4` (`16.6 GB` RAM, PASS `112.9s`, **`52.5 tok/s`** avg / `71.6 tok/s` peak, `5011` chars).

### 2026-11-23 — oMLX `0.8.3` (build `3879`) & Splash `1.7.0-m1.1` + `Hy4-flash` & `Inkling-2-Mini` Re-test
- Upgraded Splash to **`1.7.0-m1.1`** (critical `#75` fix for 33–64 token prefills / cached follow-ups) and migrated oMLX settings to `SETTINGS_VERSION = 3`.
- Re-tested on `oMLX 0.8.3`: **`Hy4-flash-oQ4h-mtp`** fixed (`#5534` & `#5476` — zero hallucinations, zero `<think>` leak, PASS `181.7s`, `35.7 tok/s`, MTP `84.9%`); **`Inkling-2-Mini-oQ4e-mtp`** jumped to **`41.2 tok/s`** and dropped total time `-30%` (`160.8s` -> **`112.4s`**).

### 2026-11-23 — Add `Inkling-Small-mxfp4` (**29 Models**) & Full 19/19 SSD Benchmark Pass
- Added **`Inkling-Small-mxfp4`** (`130.6 GB` RAM, VLM, MXFP4, `40.2 tok/s`, PASS `124.4s`) to `opencode.json` and `opencode.json.remote`.
- Full `omlx_bench.sh` run across all **19 active SSD models** on `oMLX 0.8.2` + `Splash 1.7.0-m1` + `OpenCode v2.3.2` (`--variant high --timeout 600`): **19/19 PASS**, `0` failures, `0` timeouts, `0` repeated tool calls (`Qwen3.8-27B-Uncensored-MLX-SPLASH` **`72.9 tok/s`**, `Qwen3.8-Flash-Next-oQ6e-mtp` **`64.2 tok/s`**, `oQ5e-mtp` **`61.0 tok/s`**, `flint-oQ8e` **`60.6 tok/s`**, `Hy4-flash-oQ4h-mtp` PASS `185.4s` / `3741` chars).

### 2026-11-21 — oMLX `0.8.2` (build `3849`), Splash `1.7.0-m1` & Add `Hy4-flash-oQ4h-mtp` + `Inkling-2-Mini-oQ4e-mtp` (**28 Models**)
- Upgraded Splash to **`1.7.0-m1`** and verified `oMLX 0.8.2` (`87` fields in `ModelSettings`, LoRA adapter support).
- Added **`Hy4-flash-oQ4h-mtp`** (`123.6 GB` RAM, VLM, `oQ4h`, Lightning MTP `81.9%`, `35.0 tok/s` avg / `42.9 tok/s` peak) and **`Inkling-2-Mini-oQ4e-mtp`** (`17.5 GB` RAM, VLM, DSpark `76.0%`, PASS `170.9s` / `38.2 tok/s` avg / `4778` chars in `omlx_bench.sh`) to `opencode.json` and `opencode.json.remote`.

### 2026-11-20 — oMLX `0.8.0` (build `3789`) & Splash `1.6.1-m1.1` + `MiniMax-M3` Fix Verified
- Zaktualizowano Splash do **`1.6.1-m1.1`** (`/opt/homebrew/bin/splash-m1`) oraz zsynchronizowano opis serwera ze stabilnym **`oMLX 0.8.0`** (`integrations.splash_activations: "bf16"`).
- Potwierdzono naprawę `jundot/omlx#5233` (PR `#5239`): `MiniMax-M3-ConfigI-MLX` przechodzi `omlx_bench.sh` na promptach >4k (`max_prompt=16376`, `25.1 tok/s` decode przez `masked sparse path`, `0` błędów Metal).

### 2026-11-12 — dodano 7 nowych modeli MLX/MTP (Gemma 4, GLM 5.3 Flash, Qwen 3.8 oQ6e, Bonsai-2, Nanbeige 4.3) oraz archiwizację `[HDD]`
- Rozszerzono listę modeli w `opencode.json` i `opencode.json.remote` z 20 do **27 modeli**:
  - `Qwen3.8-Flash-Next-oQ6e-mtp` (6-bit iMatrix, Lightning MTP, VLM, FP16 recast: **60.6–63.9 tok/s**, 141.1 GB RAM)
  - `GLM-5.3-Flash-oQ4e-mtp` (320B MoE / 18B active, Lightning MTP, VLM, 100% w RAM po podniesieniu limitu Metal do 186 GB: **25.9–29.9 tok/s**, TTFT **0.17s**, 173.9 GB RAM)
  - `GLM-5.3-Flash-oQ2e-mtp` (320B MoE / 18B active, 2-bit mixed iMatrix + 4-bit router/shared/MTP, VLM: **32.1–37.6 tok/s**, 102.9 GB RAM)
  - `gemma-4-12B-it-oQ8e-mtp` (Any-to-Any VLM/Audio, 8-bit, Lightning MTP, FP16 recast: **51.4–68.4 tok/s**, 13.0 GB RAM)
  - `gemma-4-31B-it-oQ6e-mtp` (Dense 31B VLM, 6-bit, Lightning MTP `gemma4_verify_kernel`, FP16 recast: **32.4–34.0 tok/s**, 26.3 GB RAM)
  - `Ternary-Bonsai-2-27B-MTPLX-Optimized-Speed` (2-bit Hadamard 27B VLM: **31.4 tok/s**, tylko **8.23 GB RAM**)
  - `Nanbeige4.3-33B-MLX-6bit` (Dense 33B Agent/Coder, okno **512k tokenów**: **19.6 tok/s**, 25.2 GB RAM)
- Oznaczono prefiksem **`[HDD]`** 3 starsze modele przeniesione na dysk zewnętrzny `/Volumes/Seagate_Expansion_Drive/LLM` (`[HDD] Qwen3-235B-A22B-MLX-4bit`, `[HDD] Qwen3-Coder-Next-MLX-9bit`, `[HDD] Qwen3.5-122B-A10B-MLX-9bit`), odzyskując 328 GiB na wewnętrznym SSD.

### 2026-11-06 — wyróżnienie Qwen 3.8 Flash na szczycie listy i oczyszczenie schematu OpenCode 2.2.5
- Przesunięto najszybsze modele `Qwen3.8-Flash-Next-oQ5e-mtp` (~62.6–97 tok/s z Lightning MTP + FP16 recast) oraz `Qwen3.8-Flash-Next-MTPLX-Optimized-Speed` (~73.5 tok/s z tablicą N-gramów + FP16 recast) na pierwsze dwie pozycje w `opencode.json` i `opencode.json.remote`.
- Rozbudowano etykiety wyświetlane w pickerze `/models` o frazę `(Qwen 3.8 Flash · ...)`, dzięki czemu wyszukiwanie zarówno ze spacją (`Qwen 3.8`), jak i bez (`Qwen3.8`) natychmiast filtruje oba modele.
- Usunięto wycofane w OpenCode 2.2.5 pole `"attachment": true` (obsługiwane natywnie przez `"modalities": { "input": ["text", "image"] }`), eliminując ostrzeżenia `configuration normalization diagnostic` w logach.

### 2026-11-04 — oMLX 0.7.4.dev1 & Splash 1.5.0-m1, VLM unlock, drafter cleanup
- Usunięto z listy wyboru OpenCode techniczny model pomocniczy `Qwen3.8-27B-DFlash2` (`DFlash2DraftModel`), pozostawiając dokładnie **20 modeli użytkowych**.
- Uporządkowano etykiety modeli 27B w obu wariantach (`opencode.json` i `opencode.json.remote`):
  - `Qwen3.8-27B-Uncensored (SPLASH)` vs `Qwen3.8-27B-Uncensored (MLX DFlash2)`
  - `Qwen3.8-27B-FP16_huzar_v1 (SPLASH)` vs `Qwen3.8-27B-FP16_huzar_v1 (MLX DFlash2)`
  - `Qwen3.8-27B-Coder390 (VLM · MTP)` (zamiast mylącego `(DFlash2)`)
- Odblokowano obsługę obrazów (`"input": ["text", "image"]`, `"attachment": true`) dla wszystkich modeli VLM (`Qwen3.8-27B-Coder390`, `Qwen3.8-Flash-Next-oQ5e-mtp`, `Qwen3.8-Flash-Next-MTPLX-Optimized-Speed`, `MiniMax-M3-ConfigI-MLX`, `Qwen3.8-27B-Uncensored-MLX-SPLASH`, obok `UI-Venus-1.5-30B`, `Unlimited-OCR-8bit` i `olmOCR-2-7B-1025-8bit`).

### 2026-10-28 — dodano model `flint-oQ8e`
- Dodano nowy model `flint-oQ8e` (kontekst 262 144 tokenów) do konfiguracji lokalnej (`opencode.json`) oraz zdalnej (`opencode.json.remote`).
- Lista skonfigurowanych modeli obejmuje obecnie 21 pozycji dostępnych na serwerze oMLX.

### 2026-10-25 — stress test i chrzest bojowy DeepSeek-V4-Flash (171k tokenów)
- Udokumentowano use case i test obciążeniowy modelu `DeepSeek-V4-Flash-0731-MXFP4-MLX` na 171 334 tokenach kontekstu w sesji OpenCode.
- Potwierdzono 100% stabilności alokacji 175.2 GB Unified Memory, prefill Metal oraz błyskawiczne wznawianie przez Paged Prefix Cache (868 ms na 171k tokenów).

### 2026-10-20 — remote provider renamed to `omlxremote`, deployment verified over VPN
- The remote variant now registers the provider under the ID **`omlxremote`**.
  Because the `/models` picker renders a flat list (no section separators in
  v2.1.1), every model's display `name` was prefixed with the marker
  **`[omlxremote] `** — this is the visible in-list separator distinguishing
  server-hosted models from OpenCode's built-in catalog; the picker filter also
  matches on it. All references change accordingly, e.g.
  `omlxremote/Qwen3.8-27B-Uncensored-MLX-SPLASH`; display names are cosmetic and
  the model IDs sent to the server are unchanged.
- Model list unchanged: the same 20 models were re-verified against the running
  server (`GET /v1/models` over VPN returns exactly these 20 entries).
- Deployed `opencode.json.remote` to `~/.config/opencode/opencode.json` on the
  remote host and verified end-to-end: `opencode models` lists all 20
  `omlxremote/*` models and a test `opencode run` request answered from the
  server.
- The local variant (`opencode.json`) keeps the provider ID `omlx` and endpoint
  `http://127.0.0.1:8000/v1`.

### 2026-10-19 — sync with running oMLX server
- Added 13 models newly loaded on the server, including the **SPLASH** variants
  `Qwen3.8-27B-Uncensored-MLX-SPLASH` and `Qwen3.8-27B-FP16_huzar_v1-SPLASH` and the
  **DFlash2** variants `Qwen3.8-27B-DFlash2` and `Qwen3.8-27B-Coder390-…-MTP-DFlash2`.
- Removed 6 entries that are no longer loaded on the server:
  `Qwen3-Coder-Next-MLX-8bit`, `DeepSeek-V4-Flash-MLX-mixed-4_8bit`,
  `Qwen3.8-27B-MTPLX-Optimized-Quality-FP16`, `Qwen3.8-Flash-Next-MLX-6bit`,
  `Bielik-11B-v3.0-Instruct-MLX-8bit`, `Bielik-11B-v3.0-Huzar-MLX-8bit-v1`.
- Default model changed to `omlx/Qwen3.8-27B-Uncensored-MLX-SPLASH` (SPLASH version of
  the previous default `Qwen3.8-27B-Uncensored-MLX`).
- Config now matches the server 1:1: 20 models, no duplicates, no unloaded entries.
