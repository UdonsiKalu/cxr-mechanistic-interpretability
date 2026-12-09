# FOLFOX selective steering (v18)

Static mechanistic-interpretability demo for gated residual edits on **Qwen2.5-7B-Instruct** (frozen).  
**Primary UI: Soft gate + `steer_d`** — few controls on purpose (Soft / status / OFF, one write, α).

## What this shows

1. **Soft gate (default):** `g_status × (1 − g_contra)` admits the L20 steer on intended FOLFOX notes and closes contradiction-shaped leaks (#4/#12) that status alone false-opens.
2. **Gate OFF:** same write hits everything — collateral visible (why Soft exists).
3. **Status ON:** older gate; panel leaks still visible for contrast.
4. **Layer-27 SAE atlas** for the highlighted note (before / after / delta).

No live model is required: margins and SAE activations are precomputed in `v18_data.json`.

## Run locally

```bash
python3 -m http.server 8080 --bind 127.0.0.1
# open http://localhost:8080/
```

## Math / claims (unified)

| Doc | Role |
|-----|------|
| [docs/Unified_Mathematical_Justification_Simple.pdf](docs/Unified_Mathematical_Justification_Simple.pdf) | Plain-language A→B→C story |
| [docs/Unified_Mathematical_Justification_Advanced.pdf](docs/Unified_Mathematical_Justification_Advanced.pdf) | Equations: factorization, Soft, η/FISC |
| [docs/Current_State_Mathematical_Justification.pdf](docs/Current_State_Mathematical_Justification.pdf) | Short B∪C locked spine |

**Locked product story:** Soft + `steer_d` is the working selective controller. Nullspace / FISC diagnose why write-only Gate-OFF does not replace Soft on this testbed — they are not the main demo.

## Files

| Path | Role |
|------|------|
| `index.html` | Interactive UI (**v18**, Soft default) |
| `v18_data.json` | Precomputed Soft/status/OFF runs + SAE atlas |
| `export_summary.json` | Export metadata (panel α=16 Soft vs status) |
| `archive/v17/` | Prior status-gate-only snapshot |
| `docs/` | Unified math PDFs |

## Note

Research / teaching visualization — not a clinical product. FOLFOX is the experimental testbed for gated representation edits.
