# MC/DC-SBFL Fault Localizer

[![Visual Studio Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/prashasti1005.mcdc-sbfl-localizer)](https://marketplace.visualstudio.com/items?itemName=prashasti1005.mcdc-sbfl-localizer)
[![Open VSX Version](https://img.shields.io/open-vsx/v/prashasti1005/mcdc-sbfl-localizer)](https://open-vsx.org/extension/prashasti1005/mcdc-sbfl-localizer)
[![GitHub Release](https://img.shields.io/github/v/release/Prashasti1005/mcdc-sbfl-localizer)](https://github.com/Prashasti1005/mcdc-sbfl-localizer/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Sub-expression and statement-level Spectrum-Based Fault Localization (SBFL) for C and C++ in VS Code.**  
Pinpoint the exact buggy atomic condition inside complex `if` and `while` boolean expressions—alongside every executable statement—using non-destructive Modified Condition/Decision Coverage (MC/DC) shadow instrumentation.

---

## Why Sub-Expression + Statement Level SBFL?

Traditional statement-level fault localization highlights an entire `if ((a > 0 && b < 10) || c == 1)` line as suspicious, while pure condition-only localization misses faults inside assignments, calculations, and `return` statements.

**MC/DC-SBFL Fault Localizer** combines both:
1. Decomposes compound boolean decisions (`&&`, `||`) into individual atomic sub-condition probes (`[COND]`).
2. Tracks every executable statement (`[STMT]`) inside functions using C89-compliant (`-std=gnu89`) shadow instrumentation.
3. Compiles and runs a shadow copy inside `.vscode/mcdc-sbfl-shadow/` without modifying your source files.
4. Ranks every sub-condition and statement side-by-side with rank-shift deltas (`↑` / `↓`) showing how statement context sharpens condition localization.

---

## Key Features

- **Unified MC/DC + Statement Instrumentation:** Tracks atomic boolean sub-conditions (`[COND]`) and executable statements (`[STMT]`) in a single shadow build, with automatic fallback to condition-only instrumentation if complex macros are encountered.
- **Strict C89 (`-std=gnu89`) Compatibility:** Safely instruments variable initializations via comma-operator injection while ignoring struct/typedef definitions and preprocessor directives.
- **Non-Destructive Shadow Execution:** Compiles and runs instrumented binaries inside `.vscode/mcdc-sbfl-shadow/`, keeping your workspace source files completely untouched.
- **Multiple SBFL Ranking Metrics:** Switch live between **Ochiai**, **Tarantula**, and **DStar** ($D^*$) without recompiling or re-running tests.
- **Flexible Input & Oracle Modes:** Supports JSON test arrays, SIR/Siemens-style `universe` test files, `argv` arguments, `stdin` redirection, exit-code assertions, and expected `stdout` file comparison.
- **Inline Editor Heatmap & Sidebar Tree View:** Highlights high-risk probes directly in the editor and lists all ranked `[COND]` and `[STMT]` suspects with fractional tie ranks and rank-shift indicators in the **MC/DC Fault Localizer** Activity Bar panel.
- **Parallel Test Runner:** Executes test suites concurrently across available CPU cores with per-test timeout protection.

---

## Prerequisites

- **OS:** Windows, macOS, or Linux
- **Compiler:** `gcc` available in your system `PATH` (supports `-std=gnu89`)
- **Editor:** VS Code `^1.85.0`, Cursor, VSCodium, Windsurf, or Gitpod

---

## Installation

### Option 1: Install Directly in Your Editor (Recommended)
1. Open the **Extensions** panel (`Ctrl + Shift + X` on Windows/Linux, or `Cmd + Shift + X` on macOS).
2. Search for **`MC/DC-SBFL Fault Localizer`** (`prashasti1005.mcdc-sbfl-localizer`).
3. Click **Install**.
   - Available on both the **[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=prashasti1005.mcdc-sbfl-localizer)** (VS Code) and **[Open VSX Registry](https://open-vsx.org/extension/prashasti1005/mcdc-sbfl-localizer)** (Cursor, VSCodium, Windsurf, Gitpod).

### Option 2: Manual `.vsix` Installation
1. Download `mcdc-sbfl-localizer-1.1.0.vsix` from **[GitHub Releases](https://github.com/Prashasti1005/mcdc-sbfl-localizer/releases/latest)**.
2. Open the **Extensions** panel (`Ctrl + Shift + X`), click the **`...`** menu at the top right, and select **Install from VSIX...** (or run `code --install-extension mcdc-sbfl-localizer-1.1.0.vsix`).

---

## Input Specification (`.vscode/mcdc-sbfl.json`)

Create `.vscode/mcdc-sbfl.json` in your workspace root (or run **`MC/DC-SBFL: Create .vscode/mcdc-sbfl.json Config`** from the Command Palette).

### Complete Configuration Schema

```json
{
  "targetFile": "src/controller.c",
  "extraSources": ["src/helpers.c"],
  "compilerFlags": ["-O2", "-w", "-lm"],
  "timeoutMs": 2000,
  "testCases": [
    {
      "name": "TC1_nominal",
      "args": ["10", "20", "0"],
      "expectedExitCode": 0
    },
    {
      "name": "TC2_stdin_and_stdout_oracle",
      "args": ["--mode=strict"],
      "stdinFile": "tests/inputs/tc2.in",
      "expectedStdoutFile": "tests/expected/tc2.out"
    }
  ]
}
```

### Configuration Fields

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `targetFile` | `string` | Yes | — | Workspace-relative path to the C source file to instrument and localize. |
| `extraSources` | `string[]` | No | `[]` | Additional C files compiled and linked alongside `targetFile`. |
| `compilerFlags` | `string[]` | No | `["-O2", "-w", "-lm"]` | Extra flags passed to `gcc -std=gnu89`. |
| `timeoutMs` | `number` | No | `2000` | Per-test execution timeout in milliseconds (timed-out tests are marked **FAIL**). |
| `testCases` | `TestCaseConfig[]` | Conditional* | — | Inline list of test cases (required unless `universeFile` is provided). |
| `universeFile` | `string` | Conditional* | — | Path to a plain-text test suite file (alternative to `testCases`). |

### Test Case Object (`testCases[]`) & Pass/Fail Oracles

Each object in `testCases` supports:
- `name` (`string`, optional): Display label for the test case (defaults to `Test #N`).
- `args` (`string[]`, optional): Command-line arguments passed to `argv[1..n]`.
- `stdinFile` (`string`, optional): Workspace-relative file piped into `stdin`.
- `expectedExitCode` (`number`, optional): Expected process exit code when `expectedStdoutFile` is omitted (defaults to `0` = PASS, non-zero = FAIL).
- `expectedStdoutFile` (`string`, optional): Workspace-relative file whose trimmed contents must match trimmed `stdout` for the test to PASS.

### Alternative: SIR / Siemens `universe` Test File (`universeFile`)

If you already have a benchmark `universe` file, point `"universeFile": "universe.txt"` in `.vscode/mcdc-sbfl.json`. Both standard formats are supported:

```text
# Standard CLI & stdin redirection format
10 20 0
--strict < inputs/test2.in

# SIR / Siemens -P / -I bracket format
-P [10 20 0]
-P [--strict] -I [inputs/test2.in]
```
*(In `universeFile` mode, exit code `0` = PASS and non-zero = FAIL.)*

> **Note:** SBFL requires **at least 1 failing test** and **at least 1 passing test** in your suite to compute meaningful suspiciousness scores.

---

## Output & Results Guide

### 1. Ranked Suspects Sidebar (`MC/DC Fault Localizer`)
Every instrumented element is listed in descending order of suspiciousness:

```text
#1 [STMT] return VERDICT_ALLOW;  DStar: 1 (Rank #1) · test.c:94
#2 [COND] p->dst_port == 8080    DStar: 0.3333 (Rank #2 | ↑2 ranks) · test.c:93
#3 [COND] p->src_subnet == 99    DStar: 0.25 (Rank #3.5 | ↑2 ranks) · test.c:89
```

- **Probe Tag:** `[COND]` marks an atomic boolean sub-condition inside `if` / `while`; `[STMT]` marks an executable statement.
- **Score & Fractional Rank:** Displays the active formula score (`0.0000` to `1.0000+`) and average tied rank (e.g., two items tied for 3rd and 4th share `Rank #3.5`).
- **Rank-Shift Delta (`↑N ranks` / `↓N ranks`):** Shows how much a `[COND]` probe's rank improved or dropped when evaluated alongside `[STMT]` probes compared to condition-only ranking.
- **Click to Jump:** Clicking any item opens the file and highlights the exact sub-condition or statement span.

### 2. Inline Editor Heatmap & Hover Tooltip
- **Color Coding:** High-suspiciousness probes are highlighted in red/orange/yellow directly over the exact sub-expression or statement span, with inline rank and score annotations.
- **Hover Diagnostics:** Hovering over any highlighted probe displays its exact spectrum counts ($e_f$, $e_p$, $n_f$, $n_p$) and scores across all three formulas (**Ochiai**, **Tarantula**, and **DStar**).

### 3. Shadow Artifacts & Output Logs
- **Output Channel (`MC/DC-SBFL`):** Logs instrumentation counts (e.g., `48 MC/DC sub-conditions + 44 statements`), compilation diagnostics, and pass/fail test summaries.
- **Shadow Folder (`.vscode/mcdc-sbfl-shadow/`):** Stores `instrumented_target.c` and the compiled binary for inspection; you can safely add `.vscode/mcdc-sbfl-shadow/` to `.gitignore`.

---

## Quick Start Example

### 1. Create a Sample C File (`thermal_ctrl.c`)
```c
#include <stdio.h>
#include <stdlib.h>

/* Bug: >= 90 instead of > 95 triggers premature shutdown on valid high load */
int check_shutdown(int temp, int load, int override_flag) {
    if ((temp > 100 && load >= 90) || override_flag == 1) {
        return 1;
    }
    return 0;
}

int main(int argc, char *argv[]) {
    if (argc < 5) return 2;
    int actual = check_shutdown(atoi(argv[1]), atoi(argv[2]), atoi(argv[3]));
    int expected = atoi(argv[4]);
    return (actual == expected) ? 0 : 1;
}
```

### 2. Configure `.vscode/mcdc-sbfl.json`
```json
{
  "targetFile": "thermal_ctrl.c",
  "compilerFlags": ["-O0"],
  "timeoutMs": 3000,
  "testCases": [
    { "name": "TC1_normal_low",       "args": ["70", "50", "0", "0"] },
    { "name": "TC2_high_temp_low_ld", "args": ["105", "40", "0", "0"] },
    { "name": "TC3_override_active",  "args": ["60", "30", "1", "1"] },
    { "name": "TC4_true_emergency",   "args": ["105", "98", "0", "1"] },
    { "name": "TC5_bug_trigger",      "args": ["102", "90", "0", "0"] }
  ]
}
```

### 3. Run Fault Localization
1. Open `thermal_ctrl.c` and click the **Play** icon (**`MC/DC-SBFL: Run Fault Localization`**) in the top-right editor toolbar.
2. Inspect the inline heatmap highlighting `load >= 90` on line 6 and `return 1;` on line 7 as the top suspects.
3. Open the **MC/DC Fault Localizer** view in the Activity Bar to switch formulas (`Ochiai`, `Tarantula`, `DStar`), jump between suspects, or clear highlights.

---

## Supported SBFL Formulas

Let $e_f$ and $e_p$ be the number of failing and passing test cases that execute a probe (`[COND]` or `[STMT]`), and $n_f, n_p$ be the number of failing and passing test cases that do **not** execute it (where $N_f = e_f + n_f$ and $N_p = e_p + n_p$):

| Formula | Equation | Best Used For |
| :--- | :--- | :--- |
| **Ochiai** (Default) | $\frac{e_f}{\sqrt{(e_f + n_f) \cdot (e_f + e_p)}}$ | High precision in isolating single-fault sub-expressions and statements |
| **Tarantula** | $\frac{e_f / (e_f + n_f)}{e_f / (e_f + n_f) + e_p / (e_p + n_p)}$ | Balanced suspiciousness across varying pass/fail ratios |
| **DStar ($D^*$)** | $\frac{e_f^*}{e_p + n_f}$ ($*=2$) | Emphasizing probes executed almost exclusively by failing runs |

---

## Commands & Settings

### Commands (`Ctrl + Shift + P`)
- `MC/DC-SBFL: Run Fault Localization` — Instruments shadow files, executes all configured tests, and updates the heatmap and sidebar.
- `MC/DC-SBFL: Create .vscode/mcdc-sbfl.json Config` — Scaffolds a starter test configuration in your workspace.
- `MC/DC-SBFL: Switch Formula (Tarantula / Ochiai / DStar)` — Re-ranks suspects live without recompiling or re-running tests.
- `MC/DC-SBFL: Clear Heatmap Highlights` — Removes all inline suspiciousness decorations from the editor.
- `Jump to Suspect Probe` — Navigates directly to the selected `[COND]` or `[STMT]` probe in the editor.

### Extension Settings
- `mcdcSbfl.activeFormula`: Default SBFL metric (`"Ochiai"`, `"Tarantula"`, or `"DStar"`).
- `mcdcSbfl.topKDisplay`: Maximum number of ranked suspect probes (sub-conditions and statements) shown in the sidebar (default: `100`).

---

## Project Architecture

```text
├── src/
│   ├── extension.ts            # VS Code command & view lifecycle registration
│   ├── instrumenter.ts         # C89-safe MC/DC condition & statement probe injector
│   ├── runner.ts               # Shadow compilation & parallel test execution
│   ├── sbflEngine.ts           # Ochiai, Tarantula, and DStar spectrum scoring & rank deltas
│   ├── decorator.ts            # Inline editor heatmap, tooltips & rank annotations
│   ├── suspectTreeProvider.ts  # Activity Bar ranked suspects tree view
│   └── types.ts                # Core interfaces for probes, spectra, and config
├── package.json
└── tsconfig.json
```

---

## License

Released under the [MIT License](LICENSE) © 2026 Prashasti Singh.