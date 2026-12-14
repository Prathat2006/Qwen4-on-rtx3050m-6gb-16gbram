# Qwen4 35B-A3B on 6GB VRAM — RTX 3050 Laptop Benchmark

Community speed benchmark page for running **Qwen4-35B-A3B GSQ-RCO IQ2_S** with
[PolyStrata](https://github.com/simplexai-labs/PolyStrata) on an RTX 3050
Laptop GPU (6 GB VRAM, 16 GB RAM, Windows 11).

Headline measured results (speed only — no quality/correctness test):

- Highest decode median: **45.3 tok/s** agent-session decode
- Long prompts: **27.9 tok/s** decode after a 126,307-token prompt
  (first token after 5 min 43 s)
- Short chat: 25.7 tok/s median decode, first token ~3.5 s

## View the page

Open `index.html` in a browser — it is a single self-contained file
(only external requests are Google Fonts). `og-image.svg` is the social
preview image.

## Model

GGUF pack: [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/)
(about 36 GB on disk).

## Reproduce

See “Run it yourself and compare” in `index.html` (`tools\BENCH.bat --long`,
`.venv\Scripts\python.exe strata.py bench run`) and the exact launch settings
(config tabs) on the page.
