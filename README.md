# Brave Search Plugin

A no-code [OpenTalon](https://github.com/opentalon/opentalon) plugin that adds web search via the [Brave Search API](https://brave.com/search/api/). Implemented as a request package — pure YAML, no compiled binary.

## Installation

### Option 1: Download by name (recommended)

In your OpenTalon `config.yaml`:

```yaml
request_packages:
  skills:
    - name: brave-search
      github: opentalon/brave-plugin
      ref: master
```

### Option 2: Local skills directory

Clone the repo into your skills directory:

```bash
git clone https://github.com/opentalon/brave-plugin.git skills/brave-search
```

Then in `config.yaml`:

```yaml
request_packages:
  skills_path: ./skills
```

### Option 3: Inline

Copy the contents of `request.yaml` directly into your `config.yaml` under `request_packages.inline`.

## Configuration

Set your Brave Search API key as an environment variable:

```bash
export BRAVE_API_KEY="your-api-key"
```

Get an API key at [brave.com/search/api](https://brave.com/search/api/).

## Actions

### `search`

Search the web using Brave Search.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | The search query string |
| `count` | No | Number of results to return (1-20, default 20) |
| `country` | No | 2-character country code for localized results (e.g. US, DE, GB) |
| `language` | No | ISO 639-1 language code for content language filtering (e.g. en, de, fr) |
| `ui_lang` | No | Language preference for response metadata (e.g. en-US, de-DE) |
| `freshness` | No | Time filter: `pd` (past day), `pw` (past week), `pm` (past month), `py` (past year), or date range `YYYY-MM-DDtoYYYY-MM-DD` |

> **Note:** Optional parameters require the `cleanURLParams` enhancement in OpenTalon core ([opentalon/opentalon#25](https://github.com/opentalon/opentalon/pull/25)). Without it, only the `query` parameter is supported.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
