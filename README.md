# singularity-news

> [!IMPORTANT]
> Report bugs and request features in the
> [Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

News for the [Singularity Desktop Environment](https://github.com/singularityos-lab): read the latest from your favorite sites.

## Requirements

- Foundation SDK
- [Meson](https://mesonbuild.com/) ≥ 0.59 and Ninja
- [SIT](https://github.com/singularityos-lab/sit) and [libsinty](https://github.com/singularityos-lab/libsinty)

## Build & Install

```sh
meson setup build
meson compile -C build
meson install -C build
```

The Foundation workspace is at the repository root. Meson builds the
`singularity-news` member by default. Distributors can pass an existing executable
with `-Dfoundation_binary=/absolute/path/to/singularity-news`.

## Tests

The tests cover the feeds, the store and the reader without a display.

```sh
foundationc test news
```

## License

GPL-3.0-only - see [LICENSE](LICENSE).

## Use of Generative AI

Maintainers may use generative AI tools as assistants while working on singularity-news. Non-trivial assisted commits disclose the tool, model, and scope of the work.

AI tools may assist with code comments, documentation, repetitive code, and issue triage. Maintainers make project decisions and review every assisted change before it is merged.

Use these trailers for non-trivial assisted commits:

```plain
Assisted-by: <tool>:<model-version>
AI-Scope: <what the tool generated and the prompt or a short prompt summary>
```

Single-line completions, renames, and formatting changes do not need trailers.

Coding agents must also follow [AGENTS.md](AGENTS.md) before changing files,
creating commits, or opening pull requests.
