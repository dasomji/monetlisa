# 0001: Keep the subscription CLI boundary

## Context and decision

The maintained README describes monetlisa as a small Go CLI using subscription OAuth. Preserve that boundary rather than adding an API-key deployment or a dependency-heavy application during contract adoption. The request/auth paths are `cmd/monetlisa/main.go#codexRequestBody` and `cmd/monetlisa/main.go#loadCodexLikeAuth`; standard-library dependencies are expressed in `go.mod`.

Migration documentation decision: agent: gpt-6.1-sol, high, Codex in T3 Code, 2026-12-10. This records the existing design, not new product scope or an invented historical approval. Limitation: upstream subscription behavior is outside local test guarantees.

## Derivation and output format

The original README credits blitz as the starting point. Keep that provenance: this is a derived CLI rather than an upstream merge branch.

The original README reports a provider sweep in which WebP files were substantially smaller than PNG while retaining good quality. That historical observation motivated WebP as the default (`cmd/monetlisa/main.go#initialConfig`, `cmd/monetlisa/main_test.go#TestDefaultGeneratedOutputPathUsesWebP`). Limitation: the sweep's raw evidence is unavailable in this repo; this is historical rationale, not a measured guarantee for future images.

The same README reported that auto and opaque backgrounds worked across exposed size/quality/format combinations, while transparent backgrounds were rejected by the subscription model. Limitation: provider compatibility was not rechecked during migration. The local transparent-background guard is tested by `cmd/monetlisa/main_test.go#TestParseRunFlagsRejectsTransparentBackground` and enforced by `cmd/monetlisa/main.go#validateImageSettings`.
