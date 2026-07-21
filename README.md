# ScenGen: LLM-guided Scenario-based GUI Testing

ScenGen is an automated GUI testing framework that uses a **locally-hosted LLM (Llama 3 8B via Ollama)** to drive Android application testing through natural-language scenarios. It observes the device screen with OCR-based widget detection, reasons about the next action via an LLM agent loop, and executes actions over ADB — closing the perception-reasoning-action loop without any pre-recorded scripts.

---

## Architecture Diagrams (Mermaid)

### 1. System Architecture

```mermaid
graph TB
    subgraph "TestAgent (testbot/core.py)"
        TM[Memory] --- TA[TestAgent]
        TA --> Roles
    end

    subgraph "Agent Roles (testbot/roles/)"
        OB[Observer<br/>screenshot + widget detection]
        AD[ActionDecider<br/>LLM reasoning + widget matching]
        AE[ActionExecutor<br/>ADB command execution]
        TR[TestRecorder<br/>script + log saving]
        TS[TestSupervisor<br/>loading/effect/end checks]
    end

    subgraph "UIED Pipeline (testbot/uied/)"
        IP[detect_compo/<br/>CV component detection]
        OCR[detect_text/<br/>PaddleOCR]
        MG[detect_merge/<br/>compos + text merge]
        IP --> MG
        OCR --> MG
    end

    subgraph "LLM (testbot/llm.py)"
        LM[LLMChatManager<br/>Ollama llama3:8b]
        PC[prompt/ templates]
        LM --- PC
    end

    subgraph "Device (testbot/device.py)"
        DM[DeviceManager<br/>ADB wrapper]
        DV[Android Device]
    end

    OB --> IP
    OB --> OCR
    AD --> LM
    TS --> LM
    AE --> DM
    DM --> DV
```

### 2. TestAgent State Machine

```mermaid
stateDiagram-v2
    [*] --> UNINITIALIZED
    UNINITIALIZED --> INITIALIZED: initialize(app, scenario)
    INITIALIZED --> OBSERVING

    OBSERVING --> EXECUTING: decide action + match widget
    EXECUTING --> LOAD_CHECKING: execute ADB command

    LOAD_CHECKING --> EFFECT_CHECKING: not loading
    LOAD_CHECKING --> LOAD_CHECKING: loading (wait, max 3x)

    EFFECT_CHECKING --> END_CHECKING: valid effect
    EFFECT_CHECKING --> CORRECTING: invalid effect

    END_CHECKING --> END: scenario complete
    END_CHECKING --> OBSERVING: more steps needed

    CORRECTING --> EXECUTING: re-decide / re-match
    CORRECTING --> FAILED: >2 errors

    END --> [*]
    FAILED --> [*]
    ERROR --> [*]
```

### 3. Widget Detection Pipeline (UIED)

```mermaid
flowchart LR
    A["Screenshot"] --> B["Component Detection<br/>detect_compo/"]
    A --> C["Text Detection<br/>detect_text/"]

    subgraph B
        B1["Binarization"] --> B2["Contour Detection"]
        B2 --> B3["Filter + Merge"]
        B3 --> B4["Compo JSON"]
    end

    subgraph C
        C1["PaddleOCR"] --> C2["Merge + Filter"]
        C2 --> C3["OCR JSON"]
    end

    B4 --> D["Merge<br/>detect_merge/"]
    C3 --> D
    D --> E["Unified Element List<br/>(widgets + text + bboxes)"]
    D --> F["Annotated Image<br/>(numbered widgets)"]
```

### 4. End-to-End Execution Sequence

```mermaid
sequenceDiagram
    participant T as TestAgent
    participant O as Observer
    participant U as UIED
    participant D as Decider
    participant L as LLM
    participant E as Executor
    participant S as Supervisor
    participant DV as Device

    loop step() loop
        T->>O: capture + detect widgets
        O->>U: detect_widgets()
        U-->>O: elements + bbox image
        O-->>T: screenshot + elements

        T->>D: decide next action
        D->>L: prompt + screenshot
        L-->>D: action JSON
        D-->>T: confirmed action

        T->>E: execute action
        E->>DV: ADB command
        DV-->>E: done

        T->>S: check loading
        S->>L: is page loading?
        L-->>S: bool

        T->>S: check effect
        S->>L: valid change?
        L-->>S: valid + need_back

        T->>S: check end (if valid)
        S->>L: scenario complete?
        L-->>S: bool
    end
```

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [System Components](#system-components)
- [Agent State Machine](#agent-state-machine)
- [OCR Perception Pipeline](#ocr-perception-pipeline)
- [LLM Decision Engine](#llm-decision-engine)
- [Widget Matching Strategy](#widget-matching-strategy)
- [Memory & Recording](#memory--recording)
- [Setup](#setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [License](#license)

---

## Architecture Overview

ScenGen implements a **perceive-reason-act** loop where each iteration:

1. **Perceive** — Captures a screenshot from the Android device, runs OCR-based widget detection, and produces a numbered list of interactive UI elements with bounding boxes.
2. **Reason** — Feeds the screenshot + element list + action history to a local LLM, which outputs a structured JSON action (tap, input, scroll, back, wait) targeting a specific widget.
3. **Act** — Translates the action into ADB shell commands and executes them on the device.
4. **Verify** — Validates the result: checks for loading screens, confirms the page changed meaningfully, and verifies the action advanced toward the scenario goal. Retries or corrects on failure.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ScenGen Test Agent                           │
│                                                                     │
│  ┌──────────┐    ┌──────────────┐    ┌───────────┐    ┌─────────┐  │
│  │ Observer  │───▶│  Decider     │───▶│ Executor  │───▶│Supervisor│  │
│  │(Perceive) │    │  (Reason)    │    │  (Act)    │    │(Verify)  │  │
│  └─────┬────┘    └──────┬───────┘    └─────┬─────┘    └────┬────┘  │
│        │                │                   │                │       │
│  ┌─────▼─────────────────▼───────────────────▼────────────────▼────┐ │
│  │                      Shared Memory                             │ │
│  │  screenshots · detected elements · action history · app state   │ │
│  └─────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
         │                          │                          │
         ▼                          ▼                          ▼
  ┌─────────────┐          ┌──────────────┐          ┌─────────────┐
  │   Android   │          │  Llama 3 8B  │          │     ADB     │
  │   Device    │◀───────▶│  (Ollama)    │          │   Commands  │
  │  (screencap)│          │              │          │             │
  └─────────────┘          └──────────────┘          └─────────────┘
```

---

## System Components

### Agent Roles

| Role | File | Responsibility |
|------|------|----------------|
| **Observer** | `testbot/roles/observer.py` | Captures screenshots, runs the OCR pipeline, builds the numbered element list with bounding boxes for the LLM. |
| **ActionDecider** | `testbot/roles/decider.py` | Queries the LLM for the next action, matches the LLM's target-widget description to a detected element, and handles multi-pass widget resolution. |
| **ActionExecutor** | `testbot/roles/executor.py` | Translates the decided action into ADB commands (`tap`, `input text`, `swipe`, `back`, `wait`) and sends them to the device. |
| **TestRecorder** | `testbot/roles/recorder.py` | Saves the full action script as JSON and the LLM conversation log as a text file. |
| **TestSupervisor** | `testbot/roles/supervisor.py` | Validates results after each action: loading check, page-change check, valid-change check, and scenario completion check. Diagnoses failures and triggers correction. |

### Supporting Modules

| Module | Purpose |
|--------|---------|
| `testbot/core.py` | `TestAgent` — the main orchestrator that runs the state machine loop. |
| `testbot/device.py` | `Device` / `DeviceManager` — wraps ADB for screenshots, taps, text input, scrolling, app launch/close. |
| `testbot/llm.py` | `LLMChatManager` — manages 6 independent chat contexts (one per check type), sends requests to Ollama, post-processes responses. |
| `testbot/memory.py` | `Memory` — shared mutable state: screenshots, elements, action history, app info. |
| `testbot/logger.py` | Writes structured logs to `agent.log`. |
| `testbot/utils.py` | Utilities: `extract_json`, `remove_punctuation`, `literally_related` (text similarity). |
| `testbot/config.py` | Loads `apps.json` and `scenarios.json` into `APPS` and `SCENARIOS` dictionaries. |

---

## Agent State Machine

The `TestAgent` progresses through a finite state machine with correction loops:

```
                         ┌──────────────────────────────────┐
                         │                                  │
                         ▼                                  │
              ┌────────────────────┐                        │
              │     OBSERVING      │◀─────────────────┐     │
              │                    │                   │     │
              │ 1. Capture screen  │                   │     │
              │ 2. Detect widgets  │                   │     │
              │ 3. LLM decides     │                   │     │
              │ 4. Match widget    │                   │     │
              └────────┬───────────┘                   │     │
                       │                                │     │
                       ▼                                │     │
              ┌────────────────────┐                   │     │
              │     EXECUTING      │                   │     │
              │  ADB command       │                   │     │
              └────────┬───────────┘                   │     │
                       │                                │     │
                       ▼                                │     │
              ┌────────────────────┐                   │     │
              │   LOAD-CHECKING    │── loading ──┐     │     │
              │  Is page loading?  │              │     │     │
              └────────┬───────────┘              │     │     │
                       │ done                     │     │     │
                       ▼                          ▼     │     │
              ┌────────────────────┐   wait + retry 3x │     │
              │  EFFECT-CHECKING   │◀───────────────────┘     │
              │  Did page change   │                          │
              │  meaningfully?     │                          │
              └──┬──────────┬──────┘                          │
                 │ valid    │ invalid                         │
                 ▼          ▼                                 │
         ┌──────────┐  ┌──────────────┐                      │
         │  END-    │  │  CORRECTING  │                      │
         │ CHECKING │  │  diagnose &  │──────────────────────┘
         │          │  │  retry       │
         └──┬───┬───┘  └──────────────┘
            │   │
      done  │   │ not done
            ▼   ▼
         ┌────┐ ┌────────────┐
         │ END│ │  OBSERVING │──▶ (continue loop)
         └────┘ └────────────┘
```

**State Details:**

| State | Description |
|-------|-------------|
| `OBSERVING` | Captures a screenshot, runs the OCR pipeline to detect UI elements, asks the LLM for the next action, and resolves the target widget via multi-pass matching. |
| `EXECUTING` | Translates the action into an ADB command and executes it on the device. |
| `LOAD-CHECKING` | Asks the LLM whether the screen is still loading (blank, spinner). If so, waits and retries up to 3 times. |
| `EFFECT-CHECKING` | Sends the before/after screenshots to the LLM and asks whether the action produced a meaningful page change. |
| `END-CHECKING` | Sends the initial + current screenshots to the LLM and asks whether the scenario goal is achieved. |
| `CORRECTING` | Diagnoses failure: wrong widget match, missing preliminary action, app bug, or wrong action type. Dispatches the appropriate retry strategy. |

---

## OCR Perception Pipeline

ScenGen uses a **hybrid detection pipeline** combining traditional computer vision with PaddleOCR, built on the [UIED](https://github.com/MulongXie/UIED) framework:

```
Screenshot (800px height)
        │
        ├──────────────────────┐
        ▼                      ▼
┌───────────────┐    ┌─────────────────┐
│ detect_compo() │    │  detect_text()   │
│               │    │                  │
│ UI-ED gradient│    │  PaddleOCR       │
│ based compo-  │    │  text detection  │
│ nent detection│    │  + recognition   │
│               │    │                  │
│ → compos.json │    │  → ocr.json      │
└───────┬───────┘    └────────┬────────┘
        │                     │
        ▼                     ▼
┌─────────────────────────────────────┐
│          detect_merge()              │
│                                     │
│  Merges components + text into a    │
│  unified element list:              │
│  - id, text_content, content_desc   │
│  - resource_id, class               │
│  - position (column_min, row_min,   │
│    column_max, row_max)             │
└─────────────────────────────────────┘
        │
        ▼
  Numbered element list for LLM
```

**Key components:**

- **Component Detection** (`detect_compo/`): Identifies interactive UI regions (buttons, text fields, images) using gradient analysis and connected-component analysis from the UIED algorithm.
- **Text Detection** (`detect_text/`): Runs PaddleOCR with multiple inference models for detection, recognition, and text-angle classification. Models are swappable via the `SCENGEN_OCR_REC_DIR` environment variable.
- **Merge** (`detect_merge/`): Combines overlapping component and text detections into a single element list, deduplicating and assigning bounding boxes.

The `WidgetDetector` in `observer.py` wraps this pipeline and retries up to 3 times if screenshots come back blank (e.g., during screen transitions).

---

## LLM Decision Engine

### Model

ScenGen connects to a **local Llama 3 8B** instance via [Ollama](https://ollama.com/) at `localhost:11434`. All inference runs on-device with no external API calls.

### Chat Context Architecture

The `LLMChatManager` maintains **6 independent chat contexts**, one per decision type:

| Context | Purpose | Output Format |
|---------|---------|---------------|
| `action-decision` | Decide the next action given the current state | JSON: `{state-description, reasoning, action-type, target-widget, input-text?, scroll-direction?}` |
| `loading-check` | Determine if screen is still loading | `true` / `false` |
| `ending-check` | Determine if scenario is complete | `true` / `false` |
| `visual-change-check` | Detect if page visually changed after action | `true` / `false` |
| `valid-change-check` | Verify the change was meaningful for the scenario | `true` / `false` |
| `temporary` | Ad-hoc queries (widget matching, failure diagnosis) | Varies |

Each context carries its own `system_prompt` + message history, preventing cross-contamination between decision types.

### Prompt Structure

Every action-decision prompt consists of:

1. **System prompt** — Defines the agent role, lists allowed action types (`tap`, `input`, `scroll`, `back`, `wait`), and includes app metadata.
2. **User prompt** — Presents the full action history, the current screenshot with numbered bounding boxes, and asks for a structured JSON response.
3. **Output rules** — Strict constraints: JSON-only output, no markdown, no extra text, no hallucinated widget numbers.

### Configuration

```python
temperature = 0       # deterministic
top_p = 0.1           # narrow sampling
model = "llama3:8b"   # local Ollama
```

---

## Widget Matching Strategy

When the LLM returns an action targeting a widget by description (e.g., "the search button"), the `ActionDecider` resolves it to a specific detected element through a **multi-pass pipeline**:

```
LLM returns: { "target-widget": "send email button" }
        │
        ▼
┌─────────────────────────────────┐
│  Pass 1: Text Match (fast)      │
│  Compare OCR text vs target     │
│  using string similarity        │
│  → if confident, return match   │
└───────────────┬─────────────────┘
                │ no match
                ▼
┌─────────────────────────────────┐
│  Pass 2: LLM Vision Match       │
│  Send annotated screenshot to   │
│  LLM, ask "which numbered       │
│  widget is the target?"         │
└───────────────┬─────────────────┘
                │ no match
                ▼
┌─────────────────────────────────┐
│  Pass 3: Text Inference          │
│  Extract tokens from LLM action │
│  fields, match against labels   │
└───────────────┬─────────────────┘
                │ no match
                ▼
┌─────────────────────────────────┐
│  Pass 4: Single-Element Shortcut│
│  If only 1 element detected,    │
│  use it                         │
└───────────────┬─────────────────┘
                │ no match
                ▼
┌─────────────────────────────────┐
│  Pass 5: Location Prediction    │
│  Ask LLM for relative position  │
│  ("above the title bar")        │
└─────────────────────────────────┘
```

### Deterministic Fallbacks

For specific scenarios, ScenGen bypasses the LLM entirely with geometric heuristics:

- **Calculator**: Detects a grid of 20+ button-sized elements in the bottom half of the screen, clusters them into a 5x4 grid by row/column centers, maps positions to calculator keys (AC, %, DEL, ÷, 0-9, ×, -, +, =, .), and executes sequential button presses.
- **Camera**: Auto-detects the shutter button by its position (bottom region, wide element) and taps it directly.

---

## Memory & Recording

### Shared Memory

The `Memory` object holds all mutable state shared across agent roles:

- **App state**: `app_name`, `app_package`, `app_launch_activity`, `target_scenario`, `basic_info`
- **Screenshots**: `initial_screenshot`, `previous_screenshot`, `current_screenshot`, `cached_screenshot`, and their `_with_bbox` variants
- **Elements**: `current_elements` — list of detected widgets with id, text, and bounding box
- **History**: `performed_actions` — ordered list of action dictionaries with intent, type, target widget, and outcome

### Recording

The `TestRecorder` persists:

- **Action scripts** → `data/script/{scenario}-{app}-{timestamp}.json`
- **LLM chat logs** → `data/chat/{scenario}-{app}-{timestamp}-chat.txt`

---

## Setup

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Python | 3.9 | Runtime |
| ADB | Latest | Android device communication |
| Ollama | Latest | Local LLM inference |
| llama3:8b | — | Pull with `ollama pull llama3:8b` |

### Installation

```bash
git clone https://github.com/Sahityabiswas/ScenGen.git
cd ScenGen
pip install -r requirements.txt
```

### Ollama Setup

```bash
# Install Ollama (https://ollama.com)
ollama pull llama3:8b
# Verify the model is available
ollama list
```

### ADB Setup

Ensure your Android device is connected and ADB is authorized:

```bash
adb devices          # should show your device
adb --version        # verify installation
```

---

## Configuration

### 1. Paths

Edit the following files with your project root path:

| File | Variable | Recommended Value |
|------|----------|-------------------|
| `testbot/uied/CONFIG.py` | `self.ROOT_INPUT` | `/path/to/ScenGen/data/input` |
| `testbot/uied/CONFIG.py` | `self.ROOT_OUTPUT` | `/path/to/ScenGen/data/output` |
| `testbot/uied/detect.py` | `self.output_root` | `/path/to/ScenGen/data/output` |
| `testbot/uied/detect_text/ocr.py` | `self.model_folder` | `/path/to/ScenGen/testbot/uied/detect_text/inference/` |

### 2. Apps & Scenarios

Add test targets in `testbot/apps.json` and `testbot/scenarios.json`:

**`apps.json`** — Android applications to test:

```json
{
  "id": "A1",
  "name": "FairEmail",
  "package": "eu.faircode.email",
  "launch-activity": ".ActivityMain"
}
```

**`scenarios.json`** — Test scenarios to execute:

```json
{
  "id": "S1",
  "name": "send email",
  "description": "send an email to friend",
  "extra-info": {
    "friend's email": "example@example.com",
    "email subject": "example",
    "email content": "example"
  }
}
```

The `extra-info` field is optional and provides additional context the LLM can reference during testing.

---

## Usage

### Run a Test

```bash
python test.py <APP-ID> <SCENARIO-ID>
```

Example:

```bash
python test.py A1 S1
```

### Classroom Demo

The included `demo_train_run.py` is a standalone simulation for classroom presentations. It does **not** retrain any model or modify the inference pipeline — it demonstrates the agent loop in an epoch/iteration format:

```bash
python demo_train_run.py
python demo_train_run.py --epochs 2 --scenario "calculate 8+5"
```

---

## Project Structure

```
ScenGen/
├── test.py                        # Entry point
├── config.py                      # Root-level config (unused; see testbot/config.py)
├── requirements.txt               # Python dependencies
├── demo_train_run.py              # Classroom demo simulator
├── apply_fixes.py                 # Post-install patching script
├── run_scengen_here.bat           # Windows launch script
├── run_scengen_here.sh            # Linux launch script
├── LINUX_RUNBOOK.md               # Linux setup & OCR workflow docs
│
├── testbot/                       # Core package
│   ├── config.py                  # Loads apps.json + scenarios.json
│   ├── core.py                    # TestAgent state machine orchestrator
│   ├── llm.py                     # LLMChatManager — Ollama interface
│   ├── device.py                  # Device + DeviceManager — ADB wrapper
│   ├── memory.py                  # Shared agent state
│   ├── logger.py                  # Structured logging to agent.log
│   ├── utils.py                   # JSON extraction, text similarity
│   ├── conf.json                  # Legacy single-file config
│   ├── apps.json                  # 95 Android app definitions
│   ├── scenarios.json             # 11 test scenario definitions
│   │
│   ├── roles/                     # Agent role implementations
│   │   ├── observer.py            # Screenshot capture + widget detection
│   │   ├── decider.py             # LLM action decision + widget matching
│   │   ├── executor.py            # ADB command execution
│   │   ├── recorder.py            # Script + chat logging
│   │   └── supervisor.py          # Loading/end/effect validation
│   │
│   ├── prompt/                    # LLM prompt templates
│   │   ├── decider.py             # Action-decision prompts
│   │   └── supervisor.py          # Supervision prompts
│   │
│   └── uied/                      # UI Element Detection (OCR pipeline)
│       ├── detect.py              # WidgetDetector orchestrator
│       ├── detect_compo/          # UI-ED component detection
│       ├── detect_text/           # PaddleOCR text detection + recognition
│       └── detect_merge/          # Component-text merge
│
├── data/                          # Runtime data (input, output, scripts, chat)
├── scripts/                       # Utility scripts
├── ip/                            # IP configuration
├── merge/                         # Merge utilities
├── ocr/                           # OCR utilities
├── ocr_lab/                       # OCR experimentation
└── scen/                          # Scenario utilities
```

---

## Dependencies

```
openai==1.1.1
paddlepaddle==2.6.2
paddleocr==2.7.0.3
opencv-python==4.6.0.66
opencv-contrib-python==4.6.0.66
```

Plus system requirements:

- **Ollama** with `llama3:8b` model
- **ADB** (Android Debug Bridge)
- **Python 3.9**

---

## License

This project is licensed under the [AGPL-3.0 License](LICENSE).
