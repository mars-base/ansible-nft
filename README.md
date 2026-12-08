# ansible-nft

A generic Ansible role and playbook for managing host firewalls with nftables.

Supports Debian family (Debian, Ubuntu) and RedHat family (Fedora, Rocky Linux).

## Features

- **Variable driven** — SSH sources, ports, named address sets and custom rules are all injected through variables; nothing is hardcoded.
- **Input validation** — variable types and formats are checked before anything is applied (IPv4/CIDR regex, set-name syntax, set-name uniqueness). A bad input aborts the run instead of breaking the host.
- **SSH lockout protection** — the role refuses to run when `nftables_ssh_sources` is empty and `nftables_ssh_allow_all` is not explicitly enabled, so you cannot lock yourself out.
- **Exclusive ownership** — ufw is disabled, firewalld is stopped and masked, and the iptables persistence packages are removed, so two packet managers never fight over the ruleset.
- **Config pre-validation** — the rendered template is checked with `nft -c -f` before it is written, so an invalid config never goes live.
- **Foreign tables untouched** — only the role's own `inet _filter` and `inet _nat` are deleted and recreated; Docker's tables and other unrelated ones are left alone. On the RedHat family the config is loaded with `nft -f` rather than `systemctl reload`, avoiding `flush ruleset`.
- **Reusable package install** — other roles can `include_role` the `install.yml` task file when they only need the nftables package, not the managed ruleset.

## Layout

```
.
├── ansible.cfg.example              # Ansible config sample
├── hosts.ini.example                # inventory sample
├── pyproject.toml                   # project metadata and dependencies
├── uv.lock                          # locked dependency versions
├── playbooks/
│   └── nftables.yaml                # entry playbook
├── group_vars/
│   └── nftables/
│       └── main.yml.example         # variable sample (the real main.yml is gitignored)
└── roles/
    └── nftables/
        ├── defaults/main.yml        # variable defaults
        ├── handlers/main.yml        # restart / reload
        ├── meta/main.yml            # galaxy metadata
        ├── tasks/
        │   ├── main.yml             # validate + apply
        │   └── install.yml          # package only (includable from elsewhere)
        ├── templates/
        │   └── nftables.conf.j2     # ruleset template
        └── README.md                # detailed role documentation
```

## Quick start

```bash
# 1. Install dependencies into .venv
uv sync

# 2. Create local config
cp ansible.cfg.example ansible.cfg
cp hosts.ini.example hosts.ini
cp group_vars/nftables/main.yml.example group_vars/nftables/main.yml

# 3. Add target hosts to hosts.ini
# 4. Fill in group_vars/nftables/main.yml — at minimum nftables_ssh_sources,
#    which must include the Ansible control node itself

# 5. Syntax check and dry run
uv run ansible-playbook playbooks/nftables.yaml --syntax-check
uv run ansible-playbook playbooks/nftables.yaml --check --diff

# 6. Apply
uv run ansible-playbook playbooks/nftables.yaml

# Target a subset of hosts
uv run ansible-playbook playbooks/nftables.yaml -e HOSTS=web01
```

Run from the repository root: `ansible.cfg` sets `roles_path = roles`, which is what lets the playbook find `roles/nftables`.

`uv run` executes inside the project virtualenv, so no manual activation is needed. Add dependencies to `pyproject.toml` and re-run `uv lock`; `uv.lock` is committed so every checkout resolves to the same versions.

## Read this first: SSH sources

`nftables_ssh_sources` decides which sources may open **new** SSH connections. With the default `nftables_ssh_allow_all: false`:

- sources outside the list are dropped on `nftables_ssh_ports`, **even if they appear in `nftables_sets`**;
- the role refuses to run with an empty list (unless `nftables_ssh_allow_all: true` is set explicitly);
- established SSH sessions survive (established/related traffic is accepted), but new connections are refused.

Before the first run, make sure the list contains the control node and that the ports match what `sshd` actually listens on.

## Variables

| Variable | Default | Description |
|---|---|---|
| `nftables_ssh_sources` | `[]` | Source IPv4/CIDR list allowed to establish SSH |
| `nftables_ssh_allow_all` | `false` | Accept SSH from any source (emergency switch) |
| `nftables_ssh_ports` | `[22]` | Host SSH port list |
| `nftables_sets` | `[]` | Named address sets, `{name, subnet}` |
| `nftables_rules` | `[]` | Raw nft rules inserted into the named chains |
| `filter_forward_default_policy` | `drop` | Default policy of the FORWARD chain |
| `net_postrouting_default_policy` | `accept` | Default policy of the POSTROUTING chain |
| `nftables_remove_iptables_persistent` | `true` | Remove the iptables persistence packages |
| `nftables_disable_ufw` | `true` | Disable ufw when it is installed and active |
| `nftables_disable_firewalld` | `true` | Stop and mask firewalld (RedHat family) |

`nftables_rules` supports four chains: `filter_default`, `filter_forward`, `nat_prerouting`, `nat_postrouting`. A rule that references an undefined set is skipped, so placeholders cannot render an invalid ruleset.

Full variable semantics, the rendered chain structure, the built-in chains (`deny` / `nolimit` / `switch` kill switch) and the caveats are documented in [`roles/nftables/README.md`](roles/nftables/README.md).

## Example

```yaml
nftables_ssh_sources:
  - 10.0.0.0/8
  - 192.168.10.0/24
nftables_ssh_ports:
  - 22

nftables_sets:
  - name: cloud_inner
    subnet:
      - "10.5.0.0/16"

nftables_rules:
  - chain: filter_default
    rules:
      - ip saddr $cloud_inner counter jump nolimit
      - tcp dport 50001-50999 counter jump nolimit
  - chain: nat_prerouting
    rules:
      - tcp dport 52001 counter dnat ip to 192.168.1.2:8080
  - chain: nat_postrouting
    rules:
      - ip daddr 192.168.1.2 tcp dport 8080 counter masquerade
```

## Kill switch

The template ships a `switch` chain that can be toggled at runtime without touching the config:

```bash
# Block
sudo nft add rule inet _filter switch counter jump deny
# Release
sudo nft flush chain inet _filter switch
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
