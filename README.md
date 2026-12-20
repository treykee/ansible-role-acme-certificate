# Ansible Role: ACME certificate

Obtains and renews TLS certificates from any [RFC 8555](https://www.rfc-editor.org/rfc/rfc8555)
ACME certificate authority, using only `community.crypto` on the managed host —
no certbot, acme.sh or lego to install and keep updated.

- **Any ACME CA.** ZeroSSL by default; Let's Encrypt (and its staging
  endpoint), Google Trust Services and Buypass by setting one variable.
- **External Account Binding** for CAs that require it (ZeroSSL, Google).
- **DNS-01 via Cloudflare** — the host needs no inbound access from the
  internet, and wildcard names work. Records are created, checked on every
  authoritative name server, and removed again.
- **HTTP-01 via a webroot** for hosts that are reachable on port 80.
- **Renewal** by re-running the role: nothing is requested until a certificate
  is missing, within `remaining_days` of expiry, or no longer matches its key
  or domain list.
- **Reloads** the services that use a certificate, only when it changes.

## Requirements

The managed host needs Python 3 with `cryptography` and, for DNS-01,
`dnspython`; the role installs both on Debian, Ubuntu, RHEL and its rebuilds,
Fedora and Alpine (`acme_certificate_install_prerequisites`).

Collections, pinned to the last majors that support ansible-core 2.16 (what
Ubuntu 24.04 and Debian 13 ship):

```yaml
collections:
  - name: community.crypto
    version: ">=2.18.0,<3.0.0"
  - name: community.dns
    version: ">=3.0.0,<4.0.0"
  - name: community.general
    version: ">=9.0.0,<12.0.0"
```

## Role Variables

Defaults live in `defaults/main.yml`, where each one is documented. The ones
you will set:

```yaml
# Certificate authority (ZeroSSL by default)
acme_certificate_directory: https://acme.zerossl.com/v2/DV90
acme_certificate_terms_agreed: false     # must be true to register
acme_certificate_account_email: ""
acme_certificate_eab_kid: ""             # ZeroSSL/Google: External Account Binding
acme_certificate_eab_hmac_key: ""

# What to issue
acme_certificate_certificates:
  - name: console
    domains:
      - console.example.com
    reload_services:
      - nginx

# How to prove control of the domain
acme_certificate_challenge: dns-01       # or http-01
acme_certificate_dns_provider: cloudflare
acme_certificate_cloudflare_api_token: ""
acme_certificate_dns_zone: ""            # derived from each domain when empty
acme_certificate_webroot: /var/www/acme-challenge   # http-01 only

# Renewal and layout
acme_certificate_remaining_days: 30
acme_certificate_base_dir: /etc/ssl/acme
```

Every key in a certificate entry except `name` and `domains` is optional and
falls back to the role-wide variable of the same name: `key_type`,
`key_curve`, `rsa_key_size`, `challenge`, `dns_provider`, `dns_zone`,
`webroot`, `remaining_days`, `reload_services`.

Directory URLs for the CAs above are in `acme_certificate_directories`
(`vars/main.yml`), so `acme_certificate_directory: "{{ acme_certificate_directories.letsencrypt }}"`
works.

Set `acme_certificate_obtain: false` to create keys and CSRs without
contacting the CA.

### Files

For a certificate named `console`:

| Path | Contents | Mode |
| --- | --- | --- |
| `/etc/ssl/acme/account.key` | ACME account key (shared) | `0600` |
| `/etc/ssl/acme/console/privkey.pem` | Private key | `0600` |
| `/etc/ssl/acme/console/cert.pem` | Leaf certificate | `0644` |
| `/etc/ssl/acme/console/chain.pem` | Intermediates | `0644` |
| `/etc/ssl/acme/console/fullchain.pem` | Leaf + intermediates — what web servers want | `0644` |
| `/etc/ssl/acme/console/request.csr` | CSR | `0644` |

### Secrets

The EAB HMAC key and the DNS API token are credentials. Do not commit them in
plain text: use Ansible Vault, or a root-only vars file on the host loaded with
`include_vars`/`-e @file`. The account registration task is `no_log` when an
EAB key is set, and `community.general.cloudflare_dns` hides its token.

### Cloudflare token

Create an API token (not the global key) at *My Profile › API Tokens* with
**Zone › DNS › Edit**, limited to the zone you are issuing for. The record
names come from the CA (`_acme-challenge.<domain>`). The role trims stray
whitespace and a pasted `Bearer ` prefix, and stops before opening an order if
the value is the Global API Key (37 hex characters), which Cloudflare rejects
with error 6111. The zone defaults to the
last two labels of each domain, so set `acme_certificate_dns_zone` for
suffixes like `co.uk`.

## Renewal

The role is idempotent: re-running it does nothing until a certificate is due.
Schedule it more often than `acme_certificate_remaining_days` — daily is usual
— with cron, a systemd timer, ansible-pull or AWX. Each run that issues or
renews a certificate reloads that certificate's `reload_services`; services
that are not installed are skipped.

## Dependencies

None.

## Example Playbooks

ZeroSSL, DNS-01 through Cloudflare, for a host that is not reachable from the
internet:

```yaml
- hosts: console
  vars_files:
    - secrets.vault.yml   # acme_certificate_eab_* and the Cloudflare token
  vars:
    acme_certificate_terms_agreed: true
    acme_certificate_account_email: admin@example.com
    acme_certificate_certificates:
      - name: console
        domains: [console.example.com]
        reload_services: [nginx]
  roles:
    - treykee.acme_certificate
```

Let's Encrypt, HTTP-01, served by
[treykee.nginx_reverse_proxy](https://github.com/treykee/ansible-role-nginx-reverse-proxy)
from the same webroot:

```yaml
- hosts: web
  vars:
    acme_certificate_directory: "{{ acme_certificate_directories.letsencrypt }}"
    acme_certificate_terms_agreed: true
    acme_certificate_account_email: admin@example.com
    acme_certificate_challenge: http-01
    acme_certificate_certificates:
      - name: www
        domains: [example.com, www.example.com]
        reload_services: [nginx]
  roles:
    - treykee.nginx_reverse_proxy   # serves /.well-known/acme-challenge on :80
    - treykee.acme_certificate
```

## Development

Open the repo in the devcontainer, then:

```console
make converge    # one Debian 13 container, run the role
make verify      # assertions against the live container
make test        # full sequence, single container
make test-all    # Debian 13, Ubuntu 24.04, Rocky 9, Fedora 42
make lint        # yamllint + ansible-lint
make check       # offline validators
```

Molecule runs everything short of contacting a CA (`acme_certificate_obtain:
false`); see `docs/build-log.md`.

## License

MIT

## Author Information

This role was created in 2026 by [Trey Keenon](https://www.treykee.me/).
