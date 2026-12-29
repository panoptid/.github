# Contributing to PanoptID

Thank you for your interest in contributing to PanoptID open-source SDKs and tooling.

## Guidelines

1. **Branch & Pull Request workflow:** Fork the repository or create a dedicated feature branch (`feat/...`, `fix/...`, `docs/...`) from the repository's default branch (`master` or `main`) and open a Pull Request.
2. **Zero PII & Secret Hygiene:**
   - Never commit API keys, HMAC secrets, internal infrastructure hostnames, or real user phone numbers/IPs.
   - Use documentation IP ranges only — RFC 5737 for IPv4 (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) and RFC 3849 for IPv6 (`2001:db8::/32`) — and synthetic placeholder phone numbers in all tests and examples.
3. **Contract Parity:**
   - Keep wire payloads strictly compliant with the Argus OpenAPI 3.1.0 specification ([panoptid.online/docs/openapi.yaml](https://panoptid.online/docs/openapi.yaml)).
   - Verify HMAC-SHA256 implementations against the published golden test vectors at [panoptid.online/docs/#hmac](https://panoptid.online/docs/#hmac).
4. **Tests & CI:**
   - Every behavioral change or bug fix must include unit tests.
   - All GitHub Actions CI checks (linters, static analysis, and runtime test matrices) must pass before merge.

## License

By contributing, you agree that your contributions will be licensed under the repository's MIT License.
