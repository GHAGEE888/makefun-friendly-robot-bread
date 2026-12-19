# Friendly Robot Bread

A tiny, earnest kitchen robot dusted in flour, proudly holding a hilariously lopsided sourdough loaf.

This repository is a picture-bounty entry. The entry program generates a 1024x1024 PNG (under 1 MiB) of the artwork.

## Run

```bash
python3 main.py
```

## Output

- In a sandboxed environment: writes `/output/entry.png`
- If `/output` is not writable (for example, when running locally): falls back to `./entry.png` in the current directory

## Files

- `main.py` — generates the entry image
- `LICENSE` — MIT license
