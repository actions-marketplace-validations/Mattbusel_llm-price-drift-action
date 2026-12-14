# LLM price drift check

Fails CI when LLM API prices hard-coded in your repo drift from the official Anthropic, OpenAI, Gemini and DeepSeek pages.

This repository is the GitHub Marketplace listing for [Mattbusel/llm-prices](https://github.com/Mattbusel/llm-prices). It forwards every input and output to that action unchanged.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Mattbusel/llm-price-drift-action@v1
```

## Inputs

| Input | Description | Required |
| --- | --- | --- |
| `paths` | Globs to scan, comma or newline separated. Default: the whole repo. | no |
| `exclude` | Globs to skip, comma or newline separated. node_modules, target, dist, build, vendor and .git are always skipped. | no |
| `providers` | Providers to check: anthropic, openai, google, deepseek (comma separated). Default: all. | no |
| `fail-on` | drift: fail when a hard-coded price differs from the official page. missing: also fail when a model used in quotes has no price anywhere in the scanned files. never: report only. | no |
| `tolerance` | Relative difference allowed before a price counts as drift. 0.01 means 1%. | no |
| `include-tests` | Also scan test files and Rust #[cfg(test)] modules (true/false). Off by default because tests often use made-up prices. | no |
| `show-matches` | Also list every price that matched (true/false). | no |
| `annotations` | Post each drifted price as an error annotation on its line (true/false). | no |
| `working-directory` | Directory to scan. Default: the workspace root. | no |
| `pro-key` | Optional llm-prices Pro API key (pass it from a secret). With a key the check runs against the live table, refreshed every hour, instead of the table bundled with this action release, so a provider repricing fails CI the same day. Keys: https://prices.tensorust.com/?channel=action | no |

Full documentation: https://github.com/Mattbusel/llm-prices

## Paid tier

llm-prices Pro: live LLM API prices, price history, alerts and a cost optimizer: https://prices.tensorust.com/?src=gh-marketplace

License: MIT.
