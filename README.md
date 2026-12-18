# LLM price drift check

Find stale model prices in source code or turn usage rows into a per-customer cost report.

Omit `mode` to keep the original behavior. Set `mode: chargeback` for the new workflow below.

## LLM cost allocation by customer

Write one row per request using an alphanumeric or underscore account ID, provider, model, uncached input count and output count. The table is a snapshot. Unknown models fail the job. A 10% discount is 1000 basis points.

Copy [this runnable workflow](https://github.com/Mattbusel/llm-price-drift-action/blob/v1.1.0/examples/chargeback.yml) into `.github/workflows/chargeback.yml` on your default branch. Select **Run workflow** in Actions. This mode verifies the Linux x64 binary against a pinned SHA-256 and runs without an API key. Remove the upload step before using private data.

```yaml
name: LLM cost allocation by customer
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  chargeback:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
        with:
          persist-credentials: false
      - run: |
          printf 'acme openai gpt-4o 1000 200\n' > usage.txt
      - uses: Mattbusel/llm-price-drift-action@v1.1.0
        id: check
        with:
          mode: chargeback
          usage: 'usage.txt'
          discount_bps: '1000'
      - name: Save CSV
        if: always() && steps.check.outputs.report != ''
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
        with:
          name: chargeback
          path: ${{ steps.check.outputs.report }}
          retention-days: 3
```

[Run locally on Windows or Linux](https://github.com/Mattbusel/llm-prices#prebuilt-cli) · [Source and fixtures](https://github.com/Mattbusel/llm-prices/tree/83ef71dce8c3019ea3b35f4e723ef95a79a928d2)

## Default check

```yaml
steps:
  - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
  - uses: Mattbusel/llm-price-drift-action@v1.1.0
```

## Default inputs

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

## Hosted service

For hourly rates and alerts, [compare LLM Prices plans from $39/month](https://prices.tensorust.com/?utm_source=github_marketplace&utm_medium=action&utm_campaign=chargeback#pricing).

License: MIT.
