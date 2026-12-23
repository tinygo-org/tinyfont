# How to contribute

Thank you for your interest in improving TinyFont.

Please read these pages first. They apply to this repo too.

- [Contributing guide](https://tinygo.org/docs/guides/contributing/)
- [AI tool policy](https://tinygo.org/docs/guides/contributing/ai-tool-use/), if you use such tools

The rest of this page covers what is different for TinyFont.

## Add a font

- Make sure the license of the font allows it to be shared here. Add the license file to the folder of the font.
- Generate the font with [tinyfontgen](./cmd/tinyfontgen) for BDF files or [tinyfontgen-ttf](./cmd/tinyfontgen-ttf) for TTF files.
- Add the font to `cmd/fontpreview`, then run `go run ./cmd/fontpreview` to create its image.
- Add the font, its image, and its license to `README.md`.

## Branches

Start your branch from `dev` and open the pull request against `dev`. The `release` branch has the latest released version.

## How to run tests

You need TinyGo installed. This checks the format and builds the examples.

```
make fmt-check smoke-test
```
