# Orbitech Domain Security Scanner

DomainPosture is a passive **domain security scanner** you can run on demand or on a schedule in GitHub Actions. It checks a public domain for **SPF, DKIM and DMARC** email authentication records, then looks at DNSSEC, TLS certificates, HSTS and other HTTP security headers. The resulting domain posture assessment gives you a score from 0 to 100, a grade and recommended fixes. DKIM checks cover a set of common selectors and may not find custom ones.

**Free trial:** Each GitHub owner (user or organization) gets **25 free checks as a lifetime total**, shared across both Orbitech Actions. No card or signup required. These free checks do not cover Supplier Check.

**Upgrade this action:** Buy one-time prepaid credits: [1,000 credits for $29](https://api.orbitechllc.com/buy/domain-posture/starter?src=gh-domain), [5,000 for $99](https://api.orbitechllc.com/buy/domain-posture/pro?src=gh-domain), or [20,000 for $299](https://api.orbitechllc.com/buy/domain-posture/scale?src=gh-domain).

**Separate product:** [Supplier Check](https://api.orbitechllc.com/supplier-check) combines sanctions screening, business verification and domain security (when a domain is provided) in one API call. Monthly plans: [1,000 checks for $49/month](https://api.orbitechllc.com/buy/supplier-check/monthly-1000?src=gh-domain) or [4,000 checks for $149/month](https://api.orbitechllc.com/buy/supplier-check/monthly-4000?src=gh-domain).

See all APIs and documentation at [https://api.orbitechllc.com](https://api.orbitechllc.com).

Related action: [Orbitech SBOM Vulnerability and License Check](https://github.com/marketplace/actions/orbitech-sbom-vulnerability-and-license-check).

## Quick start with the free trial

Save this as `.github/workflows/domain-security.yml` in your repository. Replace `example.com` with your domain. Then commit it and run the workflow from the **Actions** tab.

```yaml
name: Domain security check
on:
  workflow_dispatch:
  schedule:
    - cron: '0 8 * * 1'

permissions:
  contents: read

jobs:
  domain:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
    steps:
      - name: Check domain
        uses: orbitechllc/github-action-orbitech-domain-security@v1
        with:
          domain: example.com
```

Each GitHub user or organization gets **25 free checks in total**, shared across all of that owner's repositories and both Orbitech Actions. No card, signup, or repository secret is needed. GitHub provides a short-lived identity token, which Orbitech exchanges for a temporary API key that expires after one hour. The action masks both in the logs.

## Which domains can be checked

Provide a public, bare domain name such as `example.com` or `www.example.com`, without `https://`, a port, or a path. The check reads public DNS records and makes passive connections to your website. It does not modify DNS or your website.

## What gets sent to Orbitech

The action sends the **domain name** to `https://api.orbitechllc.com`. Orbitech then queries public DNS and website information for that domain. The action does not upload your source code. **Do not send real patient data** or other sensitive personal information.

During the free trial, the action also sends GitHub's OIDC identity token to Orbitech to verify which GitHub account or organization is running the workflow. That token identifies the repository and workflow run. Your workflow's GitHub token is used only with GitHub's API and is never sent to Orbitech.

## Sample report

![Sample data: example domain security report in the Orbitech workflow summary format](examples/sample-report.png)

*Sample data, generated in the tool's actual workflow summary format for illustration. This is not a customer report.*

## Domain security results and code review

Every run adds a readable report to the workflow run's **Summary** page. Completed checks also create GitHub annotations and a **SARIF 2.1.0** file, available through the `sarif-path` output. SARIF includes the domain issues and their recommended fixes.

To publish results to GitHub code scanning and keep one updated comment on each pull request, enable the optional features below.

```yaml
name: Domain security on pull requests
on:
  pull_request:
  workflow_dispatch:

jobs:
  domain:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - name: Check domain
        id: security
        uses: orbitechllc/github-action-orbitech-domain-security@v1
        with:
          api-key: ${{ secrets.ORBITECH_API_KEY }}
          domain: example.com
          domain-min-score: '70'
          upload-sarif: 'true'
          pr-comment: 'true'
```

Replace `example.com` with your domain. To use the free trial instead, remove `api-key` and add `id-token: write` to the job permissions. Remove either optional feature and its permission if you do not need it.

- **Code scanning:** set `upload-sarif: 'true'`. Alternatively, keep this off and pass `sarif-path` to another SARIF upload step; use the `always()` condition if you want to upload results after a failed threshold. Findings are attached to README.md or another available file. Use `report-location` to choose a different file after checking out the repository.
- **Pull request comments:** set `pr-comment: 'true'`. The action creates one comment and updates that same comment on later runs. Use different `comment-id` values if several steps use this action in the same pull request.
- Pull requests from forks normally receive read-only GitHub tokens and cannot request OIDC tokens. If an optional upload or comment cannot be published, the action warns you and keeps the results in the job summary. Do not run untrusted pull request code with elevated permissions to work around this.

Without failure thresholds, findings are reported without failing the job. Invalid inputs and API errors always fail the job.

## Permissions

| Use | Minimum job permissions |
| --- | --- |
| Free trial | `id-token: write` |
| Paid key | `permissions: {}` |
| Optional code scanning | `security-events: write` |
| Optional pull request comment | `pull-requests: write` |
| Optional checkout for report location | `contents: read` |

The `v1` tag follows compatible version 1 releases. To pin an exact version, use a full release tag or commit SHA instead.


## Pricing

| Pack | Credits | Price | Buy |
| --- | --- | --- | --- |
| Free trial | 25 lifetime checks per GitHub owner | Free | No card required |
| Starter | 1,000 | $29 | [Buy Starter](https://api.orbitechllc.com/buy/domain-posture/starter?src=gh-domain) |
| Pro | 5,000 | $99 | [Buy Pro](https://api.orbitechllc.com/buy/domain-posture/pro?src=gh-domain) |
| Scale | 20,000 | $299 | [Buy Scale](https://api.orbitechllc.com/buy/domain-posture/scale?src=gh-domain) |

Each domain check uses 1 credit. Paid packs are one-time prepaid purchases through Stripe. One key works across all eight Orbitech APIs, and paid credits do not expire. See [Orbitech pricing](https://api.orbitechllc.com/domain-posture#pricing) for current details.

After payment, copy your key from the confirmation page. The key is shown only once, so save it immediately. In your repository, open **Settings → Secrets and variables → Actions** and add a repository secret named `ORBITECH_API_KEY`.

```yaml
name: Domain check with paid credits
on:
  workflow_dispatch:

permissions: {}

jobs:
  check:
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - uses: orbitechllc/github-action-orbitech-domain-security@v1
        with:
          api-key: ${{ secrets.ORBITECH_API_KEY }}
          domain: example.com
          domain-min-score: '70'
```

If you supply an invalid or expired API key, the action reports an error; it does not switch to the free trial.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api-key` | Free trial | Optional Orbitech API key from a repository secret. Leave empty to use the free trial (requires id-token: write). |
| `domain` | Required | Public bare domain to check, such as example.com. Each check uses 1 credit. |
| `domain-min-score` | Empty | Fail if the domain security score is below this value (0 to 100). Leave empty to disable. |
| `github-token` | `${{ github.token }}` | Workflow token used to read from and report to this GitHub repository. Never sent to Orbitech. |
| `upload-sarif` | `false` | Upload findings to GitHub code scanning. Requires security-events: write. A SARIF file is generated even when this is false. |
| `report-location` | Empty | Workspace file to attach code scanning findings and annotations to. Defaults to a relevant dependency file or README. |
| `pr-comment` | `false` | Create or update one pull request comment with the results. Requires pull-requests: write. |
| `comment-id` | `default` | Optional identifier to keep separate pull request comments when using this action more than once. |

## Outputs

| Output | Description |
| --- | --- |
| `domain-score` | Domain security score from 0 to 100. |
| `domain-grade` | Domain security grade. |
| `domain-risk` | Domain risk tier. |
| `threshold-exceeded` | true if any configured threshold was exceeded; otherwise false. |
| `report-path` | Path to a temporary JSON file containing the full reports. |
| `sarif-path` | Path to a temporary SARIF 2.1.0 file for GitHub code scanning. |
| `sarif-upload-id` | GitHub code scanning upload ID, when SARIF upload is enabled and accepted. |
| `trial-remaining` | Free trial checks remaining, updated after checks when the API reports the remaining amount. |

## Tests

```sh
node --test tests/*.test.js
```

If this action helped you, please consider giving this repository a star.

## Terms and disclaimer

Use of this action and of the Orbitech API is governed by the [Orbitech Terms of Service](https://api.orbitechllc.com/terms), which are the end user agreement for this product, and by the [Orbitech Privacy Policy](https://api.orbitechllc.com/privacy). The action's own code is provided under the MIT License.

Results are informational software outputs. They are not legal, security-certification or compliance advice, and they do not certify compliance with any law or standard. Review findings before acting on them. Do not send real patient data or protected health information; Orbitech does not offer a HIPAA business associate agreement.

## Links

- [API documentation and pricing](https://api.orbitechllc.com)
- [Orbitech SBOM Vulnerability and License Check on GitHub Marketplace](https://github.com/marketplace/actions/orbitech-sbom-vulnerability-and-license-check)
- [Privacy policy](https://api.orbitechllc.com/privacy)
- [Terms of service](https://api.orbitechllc.com/terms)

Check your remaining credits with `GET https://api.orbitechllc.com/v1/billing/balance`.

Publisher: Orbitech LLC. Support: support@orbitechllc.com.

License: [MIT](LICENSE).
