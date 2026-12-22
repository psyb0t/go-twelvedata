# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.13.0, 2026-12-22

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown` and its fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`. Code that names the removed type must change.
- Added the fields `PaymentDate`, `RecordDate`, `DeclarationDate` and `Type` to `DividendsCalendarItem` and `GetDividends200ResponseDividendsInner`. All are optional `*string` values, `nil` when unknown. `Type` is `regular`, `special` or `regular_and_special`.

## v0.12.0, 2026-12-20

- Added the type `ResponseMutualFundWorldCompositionBondBreakdown`, with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type for this field must change.

## v0.11.0, 2026-12-15

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown` and its fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`. Code that names the removed type must change.

## v0.10.0, 2026-12-11

- Added the type `ResponseMutualFundWorldCompositionBondBreakdown`, with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type for this field must change.
- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes standard library vulnerabilities found by govulncheck, including GO-2026-7049 in `net/http`.
- Moved the development image `Dockerfile.dev` to `golang:1.26.12-trixie` and updated the Go version in the agent setup reference.

## v0.9.0, 2026-12-07

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown` and its fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`. Code that names the removed type must use the new one.

## v0.8.0, 2026-12-03

- Added the type `ResponseMutualFundWorldCompositionBondBreakdown`, with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type for this field must change.
- Updated the doc comments of the `Page` and `PageSize` fields on the list params such as `GetBondsParams`, `GetCommoditiesParams`, `GetCryptocurrenciesParams`, `GetEtfParams` and `GetForexPairsParams`. Pages start at 1, and `PageSize` accepts 1 to 1000.
- Updated the doc comment of `GetETFsListParams.OutputSize`. It accepts 1 to 50, or up to 1000 on the Enterprise plan.

## v0.7.1, 2026-11-27

- Updated the doc comments of the `Isin` and `Cusip` fields on `EtfResponseItem`, `FundResponseItem` and `StocksResponseItem`. Returning these values needs the ISIN Data or CUSIP Data add-on.
- Updated the doc comment example of `ExchangesResponseItemAccess.PlanBusiness` from Basic to Venture.
- No exported API changes.

## v0.7.0, 2026-11-23

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown`. Code that names it must use `GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` instead.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`.

## v0.6.0, 2026-11-21

- Added the type `ResponseMutualFundWorldCompositionBondBreakdown` back, with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `GetMutualFundsWorld200ResponseMutualFundComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type must change.
- Updated the doc comments of `GetApiUsage` and `GetApiUsageWithResponse`. Usage is counted in API credits per minute on every plan, and only the Basic plan has a daily cap of 800 credits.
- Updated the doc comments of the API usage response fields `DailyUsage` and `PlanDailyLimit`. Both are returned only on the Basic plan.
- Updated the doc comments of `GetSplitsCalendar` and `GetSplitsCalendarWithResponse` to say the endpoint lists past stock splits.

## v0.5.1, 2026-11-20

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11. Go 1.26.11 fixes GO-2026-6859, a `net/http` bug that affected `http.Client.Do`, which the client calls.
- Updated the development image in `Dockerfile.dev` to `golang:1.26.11-trixie` with its new digest.
- Updated the Go version note in the setup reference of the `go-twelvedata` skill.
- No exported API changes.

## v0.5.0, 2026-11-08

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown` and its fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`. Code that names the removed type must change.
- Updated the doc comments of `GetGrowthEstimates200ResponseGrowthEstimates` fields `CurrentQuarter`, `NextQuarter`, `CurrentYear`, `NextYear`, `Next5YearsPA` and `Past5YearsPA`. Growth values are EPS growth as decimals (0.1 = 10%), not percentages. `Next5YearsPA` is derived from consensus EPS estimates and is `null` when fewer than 3 analysts cover the company.
- Updated the doc comments of `GetGrowthEstimates` and `GetGrowthEstimatesWithResponse` to describe consensus EPS growth estimates.

## v0.4.0, 2026-11-07

- Added the type `ResponseMutualFundWorldCompositionBondBreakdown` back, with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type must change.

## v0.3.0, 2026-11-06

- Removed the type `ResponseMutualFundWorldCompositionBondBreakdown` and its fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*ResponseMutualFundWorldCompositionBondBreakdown` back to `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown`. Code that names the removed type must change.

## v0.2.0, 2026-11-03

- Changed the type of `ResponseMutualFundWorldComposition.BondBreakdown` from `*GetMutualFundsWorld200ResponseMutualFundCompositionBondBreakdown` to `*ResponseMutualFundWorldCompositionBondBreakdown`. Code that names the old type must change.
- Added the type `ResponseMutualFundWorldCompositionBondBreakdown` with the fields `AverageMaturity`, `AverageDuration` and `CreditQuality`.
- Updated the doc comments of the `Isin` and `Cusip` parameters on the time series and indicator params types. Lookup by ISIN or CUSIP is available on all plans, and returning those values in responses needs the matching data add-on.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Generated doc comments keep the API's own description text. The spec patch no longer rewrites dashes or wording in descriptions.
- `make sec` uses Semgrep 1.181.0. Its pinned requirements now hash every published file, so the development image also builds on arm64.

## v0.1.0, 2026-10-17

- Added `twelvedata`, a REST client generated with oapi-codegen from the Twelve Data API specification, version 0.0.1, OpenAPI 3.1.0. It covers all 187 paths: prices, quotes, time series, technical indicators, fundamentals, instrument metadata, calendars and batch requests.
- Number schemas map to `float64`. String price fields retain their string representation.
- `make generate` downloads [the public spec](https://api.twelvedata.com/doc/swagger/openapi.json), converts schema `examples` arrays to a single `example`, declares OpenAPI 3.0.3 for the generator and removes component-level `x-go-name` overrides that cause duplicate Go type names. Property and parameter names stay intact. No operations are removed. The spec is not committed.
- Spec prose annotations have typographic dashes and promotional wording normalized before generation. Wire schemas stay intact.
