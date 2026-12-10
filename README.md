# transcriber

In-browser transcription tool for NOCELLCOVERAGE — turns field recordings into
text blocks to chop up for the blog.

- Whisper runs entirely in the browser via transformers.js (WebGPU, CPU fallback).
  **Audio never leaves the machine** — this repo only hosts the page's code.
- Model weights download from huggingface.co on first use and are cached by the browser.
- Grammar suggestions via the free LanguageTool API (text only, on request).
- Styled after nocellcoverage.xyz.

Live at: https://nocellcoverage.github.io/transcriber/
