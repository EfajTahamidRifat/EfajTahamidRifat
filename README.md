<img width="960" height="270" alt="efaj-github-banner" src="https://github.com/user-attachments/assets/167e3619-a794-49ea-b6e1-b4b068364d77" />

# Dewan Efaj Tahamid Rifat

Software developer and AI engineer. I build software for clients, and I design **AIDOT**, a small AI unit for
RISC‑V processors: one instruction does sixteen 4‑bit × 8‑bit multiply‑adds, so on‑device AI runs in far fewer cycles.

Based in Rangpur, Bangladesh. Founder of [The Code Bros](https://thecodebros.xyz).

## Now: AIDOT, RISC‑V AI hardware

AIDOT plugs into a RISC‑V core through the standard CORE‑V eXtension Interface. Results so far, from
cycle‑accurate RTL simulation and a first FPGA test (not on a manufactured chip yet):

- **11×** faster INT4 matrix‑vector on the unmodified 32‑bit OpenHW CV32E40X than the fastest plain code
- **6.6×** faster TensorFlow Lite Micro int8 layer on the 64‑bit CVA6, outputs bit‑identical to the reference
- **6 billion** random results checked on a real Xilinx Artix-7 FPGA at 100 MHz, 0 errors
- **123 / 123** CPU tests pass; formal proofs of the arithmetic
- **0.011 mm²**, about **350 MHz** worst case and **1 mW** at 100 MHz on a real 55 nm process (before layout)

| Repository | What it is |
| :--- | :--- |
| [**xgrow**](https://github.com/EfajTahamidRifat/xgrow) | The AIDOT series: results, roadmap and how each number was measured ([website](https://efajtahamidrifat.github.io/xgrow/)) |
| [**aidot-model-checker**](https://github.com/EfajTahamidRifat/aidot-model-checker) | Open source: reads a TensorFlow Lite model in the browser and shows which layers AIDOT speeds up ([try it](https://efajtahamidrifat.github.io/aidot-model-checker/)) |

The AIDOT design itself is licensed IP. For the datasheet: efajtahamid@gmail.com

## Software development

Through [The Code Bros](https://thecodebros.xyz) I build software for businesses, remote and in writing:

- **Web apps and SaaS:** multi‑tenant dashboards, APIs and admin tools (Next.js, React, Node.js, FastAPI, PostgreSQL)
- **AI integrations:** LLM features, agents and document pipelines built into existing products
- **Automation:** Telegram bots, lead and workflow automation, integrations between business tools
- **Android apps:** offline‑first apps in Kotlin and Jetpack Compose, published on Google Play

Most client work is under NDA, so it is not public here. Ask me for a walkthrough.

## Open-source projects

| Repository | What it is |
| :--- | :--- |
| [**WebLab**](https://github.com/EfajTahamidRifat/WebLab) | Native Android web IDE: editor with syntax highlighting, local Node.js runtime, terminal and live preview (Kotlin, Jetpack Compose) |
| [**erc8004-agent-auth**](https://github.com/EfajTahamidRifat/erc8004-agent-auth) | Authentication and signed attestations for AI agents on Ethereum and Base, built on ERC‑8004 (Python) |
| [**Linkrot**](https://github.com/EfajTahamidRifat/Linkrot) | Zero‑dependency Node CLI that finds dead links and broken social previews in docs and READMEs |

## How I work

I use AI tools to build faster, and I check everything they produce: unit tests, random stress tests, formal
proofs for hardware, and scripts that reproduce every result with one command. Numbers I publish say how they
were measured.

**Software:** TypeScript, Python, Kotlin, C · Next.js, React, Node.js, FastAPI, Flask, PostgreSQL, Supabase ·
Jetpack Compose · Docker, Linux, GitHub Actions

**Hardware:** SystemVerilog, Verilog · Verilator, Yosys, OpenSTA, SymbiYosys, gem5 · RISC‑V (CVA6, CV32E40X)

## Contact

[efajtahamid@gmail.com](mailto:efajtahamid@gmail.com) · [efajtahamid.monster](https://efajtahamid.monster) ·
[X @et_rifat](https://x.com/et_rifat) · [ORCID 0009‑0001‑6025‑6070](https://orcid.org/0009-0001-6025-6070)
