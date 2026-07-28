# ansible-drift-control

Configuration drift detection and gated remediation for Linux fleets, built on Ansible check mode and GitLab CI scheduled pipelines.

This is a **reference implementation** distilled from production experience operating bare-metal and VM fleets. Hostnames, inventory, and thresholds are examples — adapt them to your environment.

## The problem

Servers drift: someone tunes a sysctl by hand during an incident, a package upgrade rewrites a config, chrony ends up pointing at the wrong pool. Unnoticed drift turns the next "routine" apply into a surprise. The fix is to make drift *visible* every day and make remediation a deliberate, reviewed action — not an automatic overwrite at 3 a.m.

## The workflow

```
 nightly schedule            on demand / after review
┌──────────────────┐        ┌──────────────────────────┐
│ drift-check      │        │ remediate (manual gate)  │
│ --check --diff   │──────▶ │ same playbook, real run  │
│ report artifact  │  human │ serial rollout           │
│ fails if drifted │ review │                          │
└──────────────────┘        └──────────────────────────┘
```

1. **Nightly check** — a scheduled pipeline runs `playbooks/drift-report.yml` (check mode is forced inside the playbook). Nothing is changed on the hosts.
2. **Report** — full `--diff` output is saved as a CI artifact; the job **fails when drift is detected**, so drift shows up as a red pipeline and can page or notify.
3. **Gated remediation** — the `remediate` job runs `playbooks/baseline.yml` for real, but only when a human clicks the manual action after reviewing the diff. Rollout is serialized (`serial: 25%`) to limit blast radius.

## What the baseline enforces

The `baseline` role covers three representative concerns (extend with your own):

- **Kernel tuning** — sysctl values for connection-heavy services (`somaxconn`, port range, TCP keepalives, `vm.swappiness`, ...), persisted in `/etc/sysctl.d/`.
- **Time sync** — chrony installed, configured against a defined NTP pool, enabled and running. Correct time is a hard prerequisite for TLS, logs, and distributed systems.
- **Metrics** — Prometheus `node_exporter` installed from an official release tarball, with a dedicated system user and a systemd unit.

Every task is written to be **check-mode safe and diff-friendly**, which is what makes the drift report trustworthy.

## Repository structure

```
.
├── playbooks/
│   ├── baseline.yml            # apply the baseline (remediation)
│   └── drift-report.yml        # same baseline, check mode forced (detection)
├── roles/baseline/
│   ├── tasks/main.yml
│   └── defaults/main.yml       # all tunables in one place
├── inventory/
│   └── production.example.ini  # example inventory layout
├── .gitlab-ci.yml              # lint → nightly check → manual remediate
└── ansible.cfg
```

## Usage

```bash
# Detect drift (changes nothing on the hosts)
ansible-playbook playbooks/drift-report.yml -i inventory/production.example.ini

# Remediate (after reviewing the diff)
ansible-playbook playbooks/baseline.yml -i inventory/production.example.ini
```

In CI, create a **pipeline schedule** (e.g. nightly at 02:00) with variable `DRIFT_CHECK=true`; the `drift-check` job runs on that schedule, and `remediate` is available as a manual action on the same pipeline.

## Requirements

- Ansible >= 2.15 (`ansible-core`), collections: `ansible.posix`, `community.general`
- SSH access to targets with `become` privileges
- Debian/Ubuntu or RHEL-family targets (package names handled per family)

## License

MIT — see [LICENSE](LICENSE).
