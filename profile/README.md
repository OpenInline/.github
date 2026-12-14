# OpenInline

OpenInline brings local autocomplete to VS Code, with a focus on Go. It reads the code on both sides of your cursor. When you type `user.`, OpenInline can use `gopls` to suggest fields from a `User` type defined in another file. You can also enable Markdown suggestions for documentation, notes, and reports.

Choose your own model and run it locally with [oMLX](https://docs.openinline.dev/providers/omlx/) or [llama.cpp](https://docs.openinline.dev/providers/llama-cpp/). The extension requires no account and collects no telemetry.

[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=nick-rose-gh.openinline) · [Read the docs](https://docs.openinline.dev/)

## Models

Browse our [Hugging Face collections](https://huggingface.co/OpenInline/collections) for 1.5B and 7B versions of Qwen2.5-Coder fine-tuned for Go autocomplete. Each collection includes a LoRA adapter and standalone models in MLX and GGUF formats.

## Repositories

- [OpenInline](https://github.com/OpenInline/OpenInline) contains the VS Code extension, documentation, and completion benchmarks.
- [training](https://github.com/OpenInline/training) provides scripts to prepare and verify datasets for fine-tuning small autocomplete models.
