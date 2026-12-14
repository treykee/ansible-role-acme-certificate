# Build log

## 2026-12-13 — Initial role

Built to put a ZeroSSL certificate in front of a self-hosted UniFi OS Server
(with `treykee.nginx_reverse_proxy`), written to be useful for any ACME CA and
any service.

### Decisions

- **`community.crypto` instead of certbot/acme.sh/lego.** Nothing extra to
  install or keep patched on the host, idempotence comes from the modules, and
  every step is visible in the play output. The cost is that the role, not a
  daemon, owns renewal — so it must be scheduled.
- **Account registration in `acme_account`, not `acme_certificate`.**
  `acme_certificate`'s `modify_account` is deprecated and changes default in
  community.crypto 4.0. Registering once with `acme_account` is also where
  External Account Binding belongs.
- **EAB optional, asserted where required.** ZeroSSL and Google refuse
  registration without it; the role checks the directory host against
  `acme_certificate_eab_required_hosts` before contacting the CA.
- **DNS-01 first, Cloudflare first.** The motivating host is LAN-only, so
  HTTP-01 is impossible there. Providers are a task file each
  (`tasks/challenge-dns-01-<provider>.yml`) so adding Route 53 or others is a
  file, a list entry in `acme_certificate_supported_dns_providers`, and docs.
- **Wait on authoritative servers.** `community.dns.wait_for_txt` with
  `always_ask_default_resolver: false` checks every authoritative name server,
  avoiding the classic race where the CA queries one that has not caught up.
- **Force re-issue when the key or CSR changes.** `acme_certificate` only looks
  at the existing certificate's remaining days, so a changed key type or domain
  list would otherwise keep serving a mismatched certificate until renewal.
- **Clean-up never fails a run.** TXT records and http-01 tokens are removed in
  an `always:`; a failed removal only leaves a harmless record.
- **Collections pinned below the majors that dropped ansible-core 2.16.**
  community.crypto 3.0.0, community.dns 4.0.0 and community.general 12.0.0
  require 2.17+, which Ubuntu 24.04 and Debian 13 do not ship.
- **No backslashes inside Jinja.** ansible-core 2.16 doubles them before
  rendering; `tests/validate_role.py` rejects them.

### Not verified

No real order has been placed from CI: a test container is not reachable by a
CA and has no DNS zone. Molecule covers validation, prerequisites, keys and
CSRs across Debian 13, Ubuntu 24.04, Rocky 9 and Fedora 42. The first live
order is the UniFi OS Server host.
