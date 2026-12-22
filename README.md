# ModSilicon

> A Git-native, modular ASIC/IC design management platform and declarative Hardware-as-Code toolchain designed to make silicon development composable, diffable, and signoff-ready.

---

## Why ModSilicon?

Traditional ASIC/IC workflows struggle under modern version control:
- **Noisy Diffs & Broken Reviews:** Generated Verilog, DEF/LEF, and SDC files churn across runs—timestamps, randomized instance names, and tool-specific formatting turn a small RTL or floorplan tweak into an unreviewable pull request.
- **Fragile Tape-out Reproducibility:** Hard macros, foundry PDKs, and timing constraints often live across disconnected folders and scripts, making it hard to guarantee that yesterday's signoff build matches today's silicon.
- **Uncontrolled ECOs:** Late-stage Metal ECOs and manual DEF patches get buried outside source control, risking silent regressions on the next synthesis or P&R pass.

**ModSilicon** brings the same **four-layer modular architecture**, **canonical intermediate representation (IR)**, and **Gitea-style collaboration platform** from board-level hardware to chip design—built around reproducible lockfiles, locked hard macros, and automated OpenROAD/GDS CI.

---

## Core Architecture

ModSilicon separates silicon engineering into four independently versioned, composable layers:

```text
┌──────────────────────────────────────────────────────────┐
│  4. Verification & Signoff (CI Runners / Tape-out Gate)  │
│     Lint · Formal/LEC · STA · DRC/LVS · Waiver Approval  │
├──────────────────────────────────────────────────────────┤
│  3. Physical & P&R (Floorplan, CTS, Routing & ECOs)      │
│     Placement Regions · Timing Guides · ECO Patch Lock   │
├──────────────────────────────────────────────────────────┤
│  2. Composition / SoC Layer (Top-Level Integration)      │
│     Bus Fabrics · Clock/Power Domains · Padring          │
├──────────────────────────────────────────────────────────┤
│  1. Block / Hard Macro Layer (Reusable Silicon IPs)      │
│     Typed Interfaces · PPA Targets · GDS/DEF Hash Lock   │
└──────────────────────────────────────────────────────────┘

```

### Key Design Principles

1. **Logical Intent vs. Physical Implementation**
RTL/interface contracts, clock/power domains, and timing budgets live separately from physical floorplans, placement regions, and routing guides. Refactoring a control block never scrambles unrelated macro placements.
2. **Canonical Serialization**
Every DSL compile and netlist normalization emits deterministic, sorted, timestamp-free output with stable hierarchical naming. `git diff` reflects real architectural and constraint changes—never generator noise.
3. **Manifest + Lockfile Reproducibility**
* `chip.toml` defines IP dependencies, target process node, synthesis/P&R profiles (`sim`, `fpga`, `tapeout`), and PPA budgets.
* `chip.lock` pins PDK versions, standard cell library digests, hard macro GDS/LEF/LIB checksums, and EDA container image hashes.


4. **First-Class Hard Macro Locks & ECO Patches**
Verified IP blocks (e.g., `sram-64k`, `pll-1ghz`, `serdes-pcie`) bundle locked physical views (`LEF/GDS/LIB`) as immutable artifacts. Late-stage Metal or logic ECOs are tracked as explicit, versioned **ECO Patches** with expiry and signoff metadata instead of ad-hoc manual edits.

---

## Example: `chip.toml` & Modular SoC Composition

```toml
[chip]
name    = "edge-rv64-soc"
version = "0.3.0"
process = "sky130A" # Or confidential foundry PDK via restricted runner

[dependencies]
cpu_core = { version = "1.2.0", source = "registry://modsilicon/ips/rv64-core" }
sram_64k = { version = "2.0.1", source = "registry://modsilicon/macros/sram-64k", lock = "hard-macro" }
pll_main = { version = "1.1.0", source = "registry://modsilicon/macros/pll-1ghz", lock = "hard-macro" }

[profiles.sim]
flow   = "verilator-cocotb"
macros = "behavioral"

[profiles.tapeout]
flow          = "openroad-librelane"
macros        = "hard-locked"
clock_mhz     = 500
drc_waivers   = "waivers/tapeout-v1.toml"

```

```hcl
# soc.msil (illustrative DSL / HDL wrapper)
macro "pll" {
  source = "pll_main"
  refclk = "PAD_CLK_25M"
  outclk = "CLK_SYS"
}

block "cpu" {
  source = "cpu_core"
  clk    = pll.outclk
  rst_n  = "PAD_RST_N"
}

macro "mem" {
  source = "sram_64k"
  clk    = pll.outclk
  bus    = cpu.axi_mem     # Typed bus interface
}

floorplan region("mem_bank") {
  members = ["mem"]
  anchor  = "north-west"
  halo_um = 20
}

```

---

## Platform Features (Git / Gitea Experience)

* **Layered Storage & NDA Isolation:** DSL/RTL, constraints, and canonical IR live in Git; binary physical artifacts (`GDSII`, `OASIS`, `SPEF`, `SDF`) live in LFS / Artifact Store. Restricted foundry PDKs stay isolated inside access-controlled CI runners—public repos hold only interfaces and behavioral models.
* **Black-Box to White-Box PR Review:**
* *Summary view:* Modified IP blocks, PPA delta (area, worst negative slack, dynamic/leakage power), and DRC/LVS violation counts.
* *Deep view:* Automated GDS/DEF polygon XOR layer diffs, congestion heatmaps, and timing path comparisons.


* **Headless OpenROAD / GDS CI Pipelines:** Push and PR hooks trigger containerized stages—Lint, Formal/LEC equivalence, Synthesis, OpenROAD/LibreLane P&R, STA across corners, DRC/LVS checks, and tape-out manifest generation.
* **Structured Waivers:** DRC/CDC/STA waivers are stored as reviewed, time-bounded records requiring explicit signoff approval before merge.

---

## Roadmap

* [ ] **Phase 1: Canonical IR & CLI**
* Define `ir-ic` schema (Hierarchy, Domains, Constraints, Floorplan, ECO Patches)
* Build deterministic Verilog / SystemVerilog / Veryl / Spade normalizer
* Implement `chip.toml` / `chip.lock` verification


* [ ] **Phase 2: Git Server & OpenROAD/GDS CI**
* Lightweight repo hosting (Gitea-compatible workflows with NDA runner isolation)
* Containerized OpenROAD / LibreLane CI templates
* Automated GDS XOR visual diff, congestion heatmap & PPA delta comments on PRs


* [ ] **Phase 3: Hard Macro Registry & ECO Management**
* Publish/consume versioned soft IPs and locked hard macros (`GDS/LEF/LIB` hashes)
* First-class ECO Patch lifecycle (create, validate, signoff, retire)


* [ ] **Phase 4: Unified Platform Bridge**
* Share Git/PR/Registry/Artifact infrastructure cleanly with `ModPCB`
* Support end-to-end Chip-to-Board package/pinout co-verification



---

## Repository Structure (Planned)

```text
modsilicon/
├── cmd/modsilicon/      # CLI entrypoint (init, build, diff, lock, eco, check)
├── core/ir/             # Canonical IR schema (Hierarchy, Constraints, Physical)
├── core/dsl/            # Parser & frontend adapters (Veryl, Spade, SV, Chisel)
├── adapters/openroad/   # OpenROAD / LibreLane flow runner & DEF/LEF sanitizer
├── engine/diff/         # GDS/OASIS XOR renderer, timing & PPA delta analyzer
├── engine/waivers/      # DRC/LVS/CDC waiver schema & approval checker
├── server/              # Git/Gitea-style web platform, registry & runner isolation
└── docs/                # IR spec, ECO lifecycle RFCs & PDK security model

```

---

## Contributing

This project is in the early architecture and specification phase. Open an issue or RFC in `docs/` to propose changes to the IR schema, ECO patch format, or CI runner isolation model.

## License

TBD (MIT / Apache-2.0 recommended for core IR & CLI; foundry PDKs and proprietary macros remain governed by their respective licenses).
