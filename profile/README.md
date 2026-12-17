# OpenInline

OpenInline brings local autocomplete to VS Code, with a focus on Go. It reads the code on both sides of your cursor. When you type `user.`, OpenInline can use `gopls` to suggest fields from a `User` type defined in another file. [Guided Setup](https://docs.openinline.dev/configuration/#guided-setup) lets you enable Markdown, Rust, Python, Java, JavaScript and TypeScript.

Choose your own model and run it locally with [oMLX](https://docs.openinline.dev/providers/omlx/) or [llama.cpp](https://docs.openinline.dev/providers/llama-cpp/). The extension requires no account and collects no telemetry.

[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=nick-rose-gh.openinline) · [Read the docs](https://docs.openinline.dev/)

## Models

- **Go autocomplete** · Start with [Go FIM 1.5B](https://huggingface.co/collections/OpenInline/openinline-go-fim-15b-6b1d998a0118c08cae07283f) or try the [7B release candidate](https://huggingface.co/collections/OpenInline/openinline-go-fim-7b-6b1dde33d5c4f52b0228a924).
- **English documentation, notes and reports** · Try [Markdown FIM 7B v0.1.0-rc1](https://huggingface.co/collections/OpenInline/openinline-markdown-fim-7b-6b20529447368bb50a6228ff) as a [separate writing model](https://docs.openinline.dev/configuration/#use-a-different-model-for-writing). Check suggested facts, especially when the document leaves a question unanswered.

Each collection includes a LoRA for the matching Qwen2.5-Coder Base and standalone MLX, GGUF and BF16 models.

## Datasets

- [OpenInline FIM](https://huggingface.co/datasets/OpenInline/OpenInline-FIM) provides 287,211 natural insertions across seven languages in the `all` configuration. The default includes 283,282.
- [Markdown Decisions](https://huggingface.co/datasets/OpenInline/Markdown-Decisions) contains 3,456 fictional examples for studying when to complete a fact and when to stay silent. The [R4-public guide](https://github.com/OpenInline/training/blob/main/docs/training/recipes/markdown-r4.md) combines both datasets into two matched studies.

## Repositories

- [OpenInline](https://github.com/OpenInline/OpenInline) contains the VS Code extension, documentation, and completion benchmarks.
- [training](https://github.com/OpenInline/training) provides data preparation scripts, training recipes and evaluation tools.
