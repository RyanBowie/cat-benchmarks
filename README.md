# Cat Benchmarks

An informal, fun benchmark: the same one-shot prompt given to several AI models at their highest reasoning setting (except Claude Sonnet 5.6, which ran at Extra High rather than Max).

> Using no folder/local file context or previous session context Create a new realistic interactive 3d cat with three.js from scratch.

| Model | Tool | Score /10 (provisional) | AI credits |
|---|---|---|---|
| GPT-6.3 Astra | GitHub Copilot | 6.3 | 2,155 |
| Claude Opus 5.6 | GitHub Copilot | 6.2 | 3,578 |
| Claude Opus 5.5 | GitHub Copilot | 5.9 | 3,309 |
| Claude Opus 5.5 | Microsoft Cowork | 5.8 | 2,314 |
| Claude Sonnet 5.5 | GitHub Copilot | 5.7 | 2,175 |
| Claude Sonnet 5.6 (Extra High) | GitHub Copilot | 5.6 | 1,231 |
| Fable 5.2 | GitHub Copilot | 5.5 | ~$11 (not in credits) |
| GPT-6.2 Astra | GitHub Copilot | 5.4 | 961 |
| GPT-6 Astra | GitHub Copilot | 5.3 | 832 |
| GPT-6.2 Sol | GitHub Copilot | 5.2 | 161 |
| GPT-6.1 Sol | GitHub Copilot | 5.0 | 179 |
| Gemini 4 Carbon | GitHub Copilot | 4.3 | 658 |
| MAI Code 2 | GitHub Copilot | 3.9 | 42 |
| GPT-5.5 | Microsoft Cowork | 3.5 | 105 |
| Gemini 4 Neon | GitHub Copilot | 3.4 | 501 |
| Qwen4 35B-A3B (UD-Q3_K_XL GGUF) | Local model | 3.2 | n/a (~14.7M tokens, 66 min) |
| Grok 4.7 | GitHub Copilot | 2.5 | 848 |
| Gemini 4 Argon | GitHub Copilot | 2.2 | 252 |
| GPT-5.6 Sol | GitHub Copilot | 1.8 | 201 |
| Claude Sonnet 5 | GitHub Copilot | 1.4 | 1,395 |

Scores are a weighted 0–10 average of seven criteria: anatomy 25%, fur 15%, animation 15%, interactivity 15%, face 10%, scene 10%, performance 10%. They are first-pass and editable in the `SCORES` table in `index.html`.

Each result lives in `cats/<model>/index.html`, with a short preview clip in `videos/<model>.mp4`. The showcase is `index.html`, served with GitHub Pages.

Results are unedited model output (single files, or bundled builds of the model's project). Some load three.js from a CDN.
