# OpenInline

**Local autocomplete for VS Code, built for Go.** OpenInline reads the text on both sides of your cursor. Type `user.` and it can use `gopls` to suggest fields from a `User` type defined in another file.

[Install the VS Code preview](https://marketplace.visualstudio.com/items?itemName=nick-rose-gh.openinline) · [Get started](https://docs.openinline.dev/getting-started/) · [Extension source](https://github.com/OpenInline/OpenInline) · [Hugging Face](https://huggingface.co/OpenInline)

Run a model locally with [oMLX](https://docs.openinline.dev/providers/omlx/) or [llama.cpp](https://docs.openinline.dev/providers/llama-cpp/), or connect to a [compatible server](https://docs.openinline.dev/providers/compatible/). You choose where your code goes. The extension requires no account and collects [no telemetry](https://docs.openinline.dev/PRIVACY/).

Go is enabled by default. [Guided Setup](https://docs.openinline.dev/configuration/#guided-setup) also supports Markdown, Rust, Python, Java, JavaScript and TypeScript. Use one model across languages or [choose a model by language](https://docs.openinline.dev/configuration/#choose-a-model-by-language). For a single suggestion, you can [give the model instructions](https://docs.openinline.dev/configuration/#complete-with-instructions).

## Completion models

Our fill-in-the-middle models are fine-tuned from Qwen2.5-Coder Base. Choose a language for release notes and limitations, or a size for downloads on Hugging Face.

| Language | Typical uses | Downloads |
|---|---|---|
| [Go](https://github.com/OpenInline/training/blob/main/docs/models/go/README.md) | Expressions, function bodies and error handling | [1.5B](https://huggingface.co/collections/OpenInline/openinline-go-fim-15b-6b1d998a0118c08cae07283f) · [7B](https://huggingface.co/collections/OpenInline/openinline-go-fim-7b-6b1dde33d5c4f52b0228a924) |
| [Java](https://github.com/OpenInline/training/blob/main/docs/models/java/README.md) | Identifiers, method calls and conditions | [1.5B](https://huggingface.co/collections/OpenInline/openinline-java-fim-15b-6b22089f54f0c61b2a9d6ec0) · [7B](https://huggingface.co/collections/OpenInline/openinline-java-fim-7b-6b2208a058650957d6c0ee15) |
| [Markdown](https://github.com/OpenInline/training/blob/main/docs/models/markdown/README.md) | English documentation, notes and reports | [1.5B](https://huggingface.co/collections/OpenInline/openinline-markdown-fim-15b-6b206dce1e60ed0d4456d1e2) · [7B](https://huggingface.co/collections/OpenInline/openinline-markdown-fim-7b-6b20529447368bb50a6228ff) |

Use a LoRA with its matching base, or load a standalone BF16, MLX or GGUF build. [Compare formats](https://github.com/OpenInline/training/blob/main/docs/models/README.md).

## Datasets and research

- [OpenInline FIM](https://huggingface.co/datasets/OpenInline/OpenInline-FIM) offers 287,211 natural insertions across seven languages. The default configuration includes 283,282.
- [Markdown Decisions](https://huggingface.co/datasets/OpenInline/Markdown-Decisions) contains 3,456 fictional examples for studying when to answer and when to stay silent. [Reproduce the R4-public studies](https://github.com/OpenInline/training/blob/main/docs/training/recipes/markdown-r4.md).
- [Markdown Practice](https://huggingface.co/datasets/OpenInline/Markdown-Practice) adds 22,504 fictional requests. [Rebuild the R8 training inputs](https://github.com/OpenInline/training/blob/main/docs/training/recipes/markdown-r8.md) using all three datasets.

Explore the [training repository](https://github.com/OpenInline/training), read [what improved completion quality](https://github.com/OpenInline/training/blob/main/docs/research/findings.md), or check [which experiments you can reproduce](https://github.com/OpenInline/training/blob/main/docs/reference/reproducibility.md).
