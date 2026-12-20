<p align="center">
  <a href="https://panoptid.online">
    <img src="./assets/logo.svg" width="96" height="96" alt="PanoptID" />
  </a>
</p>

<h1 align="center">PanoptID</h1>

<p align="center">
  <strong>Self-hosted, pseudonymous OTP/SMS antifraud &amp; IP intelligence.</strong>
</p>

<p align="center">
  <a href="https://panoptid.online"><img src="https://img.shields.io/badge/Website-panoptid.online-16a3e8?style=flat-square" alt="Website" /></a>
  <a href="https://panoptid.online/#demo"><img src="https://img.shields.io/badge/Live%20Demo-NetIntel%20API-2ec4b6?style=flat-square" alt="Live Demo" /></a>
  <a href="https://panoptid.online/docs/"><img src="https://img.shields.io/badge/Docs-Integration%20Guide-0f172a?style=flat-square" alt="Integration Guide" /></a>
  <a href="https://t.me/PanoptID"><img src="https://img.shields.io/badge/Telegram-%40PanoptID-26A5E4?style=flat-square" alt="Telegram Channel" /></a>
</p>

---

### What We Build

**PanoptID Argus** is a low-latency, self-hosted antifraud engine and network intelligence service designed to stop SMS/OTP pumping, credential stuffing, and network abuse — completely inside your own infrastructure.

- **Zero Direct PII Storage:** User identifiers are hashed client-side using domain-separated, key-versioned `HMAC-SHA256` (`v1:<64-hex>`). Raw phone numbers (`phone_prefix >= 8` digits) are rejected at the API boundary (`422 pii_rejected`), and audit IPs are truncated to `/24` and `/48`.
- **Sub-5 ms Evaluation & Compact Footprint:** Single static Go binary (`CGO_ENABLED=0`), local `mmap` Geo/ASN/NetType databases, 2-RTT Valkey/Redis velocity windows with fail-open circuit breaker, and `< 100 MiB` total stack RAM.
- **License-Clean Datasets:** Built exclusively from allow-listed sources — DB-IP City Lite (`CC BY 4.0`), RIPE NCC RIS Whois, Tor Project exit list, and official AWS / GCP / Cloudflare ranges. Zero MaxMind or ShareAlike obligations.
- **Zero-Risk Shadow → Enforce Rollout:** Measure statistical 95% upper-bound false-positive rates (`UCB95 FPR < 0.5%`) and prevented SMS spend on live traffic before promoting individual rules to `enforce`, with instant `SIGHUP` rollback.

---

### Official Open-Source Client SDKs

| Language / Framework | Repository | Package | Highlights |
| --- | --- | --- | --- |
| **PHP (7.4 – 8.5), Yii2, Yii3** | [`panoptid/argus-php`](https://github.com/panoptid/argus-php) | [`panoptid/argus-php`](https://packagist.org/packages/panoptid/argus-php) (Packagist) | Zero required runtime deps, Yii2 & Yii3 adapters, fail-open circuit breaker, `bin/argus-doctor` |
| **Go (1.22+)** | [`panoptid/argus-go`](https://github.com/panoptid/argus-go) | [`github.com/panoptid/argus-go`](https://pkg.go.dev/github.com/panoptid/argus-go) | Zero external deps, HTTP/2 keep-alive pooling, context deadlines, `cmd/argus-doctor` |
| **C# / .NET (`netstandard2.0` + `.NET 8+`)** | [`panoptid/argus-dotnet`](https://github.com/panoptid/argus-dotnet) | [`Panoptid.Argus`](https://www.nuget.org/packages/Panoptid.Argus) (NuGet) | Zero deps on .NET 8+, `AddArgusClient()` + `IHttpClientFactory`, `IDistributedCache` breaker, `argus-doctor` |
| **Any Other Language** | [Integration Guide](https://panoptid.online/docs/) | Direct HTTPS REST + HMAC | Golden HMAC-SHA256 test vectors, RTT timeout matrix, downloadable OpenAPI 3.1.0 |

---

### Links & Pilot Access

- **Product & Live NetIntel Inspector:** [panoptid.online](https://panoptid.online)
- **Integration Docs & OpenAPI 3.1.0:** [panoptid.online/docs](https://panoptid.online/docs/)
- **Updates & Engineering Notes:** [t.me/PanoptID](https://t.me/PanoptID)
- **Request a Shadow Pilot:** [panoptid.online/#pilot](https://panoptid.online/#pilot)
