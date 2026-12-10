# monetlisa

Terminal image generation powered by OpenAI subscription auth.

`monetlisa` is a small Go CLI derived from `blitz`. It uses the same OpenAI/Codex subscription login flow, but sends prompts to the Responses API with the `image_generation` tool enabled and writes the generated image to disk.

## Auth

Implementation: `cmd/monetlisa/main.go#loadCodexLikeAuth`.

Use your OpenAI/Codex subscription login:

```sh
monetlisa login
```

Open the printed URL, enter the code, and `monetlisa` saves OAuth tokens to:

```sh
~/.monetlisa/auth.json
```

It also falls back to an existing Codex CLI login at:

```sh
~/.codex/auth.json
```

## Usage

Implementation: `cmd/monetlisa/main.go#run`.

```sh
monetlisa "A tiny oil painting of a corgi astronaut on the moon"
monetlisa -o cover.webp "Editorial cover art: a calm robot gardener"
monetlisa --size 1024x1536 --quality high --format webp "Tall art nouveau poster of a fox magician"
monetlisa --image screenshot.png --action edit -o mockup.webp "Modernize this UI while preserving layout"
cat prompt.txt | monetlisa --output images/generated.webp
monetlisa status
```

The command prints the saved image path. Relative output paths resolve from the directory where you call `monetlisa`, not from `~/.monetlisa`.

## Image input and edits

Implementation: `cmd/monetlisa/main.go#loadInputImages`.

Pass one or more reference images with `--image` / `-i`. Local files are encoded as `input_image` data URLs; HTTP(S) image URLs and `data:image/...` URLs are passed through. Supported local file types are PNG, JPEG, WEBP, and GIF.

```sh
monetlisa --image screenshot.png --action edit -o mockup.webp \
  "Modernize this dashboard while preserving the information architecture"
monetlisa -i before.png,logo.png --image-detail high -o redesign.webp \
  "Create a cleaner SaaS UI using these references"
```

Use `--action edit` to force image editing/reference behavior. The default `--action auto` lets the model decide whether to generate or edit based on the prompt and attached images.

## Output paths

Implementation: `cmd/monetlisa/main.go#effectiveOutputPath`.

If `-o` / `--output` is omitted, `monetlisa` uses your configured `default-output-path` when set:

```sh
monetlisa config set default-output-path images/latest.webp
```

If neither is set, it writes a timestamped file in the current directory:

```text
monetlisa-YYYYMMDD-HHMMSS.webp
```

## Defaults and config

Implementation: `cmd/monetlisa/main.go#initialConfig`.

Defaults:

- model: `gpt-5.5`
- image tool size: `auto`
- quality: `auto`
- format: `webp`
- background: `auto`
- image generation action: `auto`
- input image detail: `high`
- fast mode: enabled (`service_tier: priority`)
- timeout: `10m`

Configure persistent defaults in `~/.monetlisa/config.json`:

```sh
monetlisa config set model gpt-5.5
monetlisa config set default-output-path images/latest.webp
monetlisa config set size 1024x1024
monetlisa config set quality high
monetlisa config set format webp
monetlisa config set background auto
monetlisa config unset default-output-path
```

Supported config keys include: `model`, `codex-home`, `skills-dir`, `prompt`, `default-output-path`, `size`, `quality`, `format`, `background`, `reasoning`, `max-output-tokens`, `timeout`, and `fast`.

## Supported combinations

The CLI rejects transparent backgrounds locally (`cmd/monetlisa/main.go#validateImageSettings`). The historical provider sweep and WebP rationale, including the limits of that evidence, are preserved in [ADR 0001](docs/adr/0001-subscription-cli.md#derivation-and-output-format).

## Flags

Implementation: `cmd/monetlisa/main.go#printUsage`.

```text
-model             model name, default gpt-5.5
-o, -output        output image path; relative paths resolve from current directory
-default-output-path fallback output image path when -output is omitted
-size              auto, 1024x1024, 1024x1536, 1536x1024
-quality           auto, low, medium, high
-format            webp, png, jpeg
-background        auto, opaque
-action            auto, generate, edit
-image-detail      auto, low, high, original
-i, -image         input image path, URL, or data URL (repeatable, comma-separated)
-prompt            optional system prompt
-skills-dir        directory of skill markdown prompts
-fast              request Fast mode via service_tier=priority; default true
-timeout           request timeout, default 10m
-codex-home        Codex home containing auth.json
-monetlisa-home    Monetlisa home containing auth.json and config.json
```

Environment variables:

```text
MONETLISA_MODEL
MONETLISA_PROMPT
MONETLISA_DEFAULT_OUTPUT_PATH
MONETLISA_SIZE
MONETLISA_QUALITY
MONETLISA_FORMAT
MONETLISA_BACKGROUND
MONETLISA_SKILLS_DIR
MONETLISA_REASONING_EFFORT
MONETLISA_HOME
CODEX_HOME
```

## Build

Use Go compatible with `go.mod`; development and verification are documented in [the development guide](docs/agents/development.md).

```sh
go test ./...
go build -o monetlisa ./cmd/monetlisa
```

## License

MIT
