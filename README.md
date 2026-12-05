# FOLFOX selective steering (v17)

Static mechanistic-interpretability demo for the FOLFOX Yes/No bug on Qwen2.5-7B-Instruct.

## What this shows

- **Step 1:** Does adding a steering push (`α · d` at layer 20) flip the model's Yes/No answer on clinical notes?
- **Gate OFF vs Gate ON:** the layer-16 status gate opens only where the note looks like a FOLFOX question whose right answer is Yes, so Gate ON reduces collateral flips.
- **Step 2:** Layer-27 SAE feature map (131,072 features) for the highlighted note — before the push, after, and what changed.

## Run locally

```bash
python3 -m http.server 8080 --bind 127.0.0.1
# open http://localhost:8080/
```

No model download is required for the page: margins and SAE activations are precomputed in `v17_data.json`.

## Files

| File | Role |
|------|------|
| `index.html` | Interactive UI (v17) |
| `v17_data.json` | Precomputed runs, notes, SAE atlas |

## Note

This is a research / teaching visualization, not a clinical product.
