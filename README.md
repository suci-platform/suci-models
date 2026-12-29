# suci-models

Model files for Sūci, kept apart from suci-server so the server repository stays small and is not rebuilt or re-pushed when a model changes.

- One folder per model: `pieces.json`, pieces of 49,000,000 bytes (`<file>.part-NN`), `card.md`, `LICENSE`, and provenance.
- Sūci joins the pieces into `<suci.home>/cache/models/<model>/<sha256>/` and checks the SHA-256 in `pieces.json` before use; suci-server pins the same `pieces.json` and refuses a copy that differs.
- Sūci finds this folder through `suci.models.dir` (env `SUCI_MODELS_DIR`), then `models` beside the jar, then a sibling `suci-models` checkout.
- A model folder never changes once pushed; a new revision is a new folder.

Design: suci-docs `design/Bundled_LLM.md`.

| Model | Role | Licence |
|---|---|---|
| multilingual-e5-small (rev 614241f622f53c4eeff9890bdc4f31cfecc418b3) | embedding (default) | MIT |
| phi-4-mini-instruct-q4km (rev cfbefacb99257ffa30c83adab238a50856ac3083, GGUF Q4_K_M, our conversion) | language model (bundled default, S13; Tier 3 in English only) | MIT |

`runtime/` is reserved: `runtime/<runtime>/<platform>/` holds the program that runs a model, not a model. `runtime/llama-server-v1.2.0/<platform>/`
is llama.cpp's `llama-server` (MIT) for the bundled language model: `llama-runtime.zip`, `runtime.json` (every file in the zip with its SHA-256),
`LICENSE`, `THIRD-PARTY.txt`, `PROVENANCE.txt` and `pieces.json`. How each is built: suci-server `tools/llama-runtime/README.md`.
