# OpenInline

OpenInline brings local autocomplete to VS Code, with a focus on Go. It reads the code on both sides of your cursor. When you type `user.`, OpenInline can use `gopls` to suggest fields from a `User` type defined in another file. [Guided Setup](https://docs.openinline.dev/configuration/#guided-setup) lets you enable Markdown, Rust, Python, Java, JavaScript and TypeScript.

Choose your own model and run it locally with [oMLX](https://docs.openinline.dev/providers/omlx/) or [llama.cpp](https://docs.openinline.dev/providers/llama-cpp/). The extension requires no account and collects no telemetry.

[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=nick-rose-gh.openinline) · [Read the docs](https://docs.openinline.dev/)

## Models

Browse our [Hugging Face collections](https://huggingface.co/OpenInline/collections) for the 1.5B release and 7B release candidate of our Qwen2.5-Coder models for Go autocomplete. Each collection includes a LoRA adapter and standalone models in MLX and GGUF formats.

## Datasets

- [OpenInline FIM](https://huggingface.co/datasets/OpenInline/OpenInline-FIM) provides 287,211 natural insertions across seven languages in the `all` configuration. The default includes 283,282.
- [Markdown Decisions](https://huggingface.co/datasets/OpenInline/Markdown-Decisions) contains 3,456 fictional examples for studying when to complete a fact and when to stay silent. The [R4-public guide](https://github.com/OpenInline/training/blob/main/docs/r4-public.md) combines both datasets into two matched studies.

## Repositories

- [OpenInline](https://github.com/OpenInline/OpenInline) contains the VS Code extension, documentation, and completion benchmarks.
- [training](https://github.com/OpenInline/training) provides data preparation scripts, training recipes and evaluation tools.
