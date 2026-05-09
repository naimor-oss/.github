# naimor-oss

Open-source workplace tooling from [Naimor, Inc.](https://naimormetalfabrication.com)
— a metal fabrication shop in Snohomish, WA. The repos here are the
in-house infrastructure tooling that keeps the shop floor running:
small Linux appliances, lab harnesses, and the cross-cutting docs
that hold them together.

The work is published as open source because the patterns are
generally useful for any small business with a similar shape:
- a hardened legacy Windows file server you can't replace overnight,
- a modern AD forest you have to integrate with,
- shop-floor devices (CNC machines, NAS units, HMIs) that all want
  to publish SMB shares directly to a small handful of operator
  workstations,
- one or two people who own the whole stack and need it to keep
  working without babysitting.

## What's here

| Repo | Purpose |
| --- | --- |
| [`dev-commons`](https://github.com/naimor-oss/dev-commons) | Cross-cutting docs, ADRs, templates, and tooling shared across the sibling repos. Read [`CONTEXT.md`](https://github.com/naimor-oss/dev-commons/blob/main/CONTEXT.md) first. |
| [`lab-kit`](https://github.com/naimor-oss/lab-kit) | Generic appliance lab orchestration: VM revert + scenario runner used by every appliance repo. |
| [`lab-router`](https://github.com/naimor-oss/lab-router) | Small Debian-based lab router VM: NAT + DHCP + DNS forwarder, built from a YAML config. |
| [`appliance-core`](https://github.com/naimor-oss/appliance-core) | Shared bash libraries (network detection, identity primitives, TUI, hostname, apt helpers, netconfig) vendored into each appliance image at prepare time. |
| [`samba-addc-appliance`](https://github.com/naimor-oss/samba-addc-appliance) | Samba AD DC appliance image: provision a new forest or join an existing one, with a console-first setup wizard. |
| [`smb-proxy-appliance`](https://github.com/naimor-oss/smb-proxy-appliance) | SMB1↔SMB3 protocol-version proxy appliance: front a legacy SMB1 file server and re-publish it as a modern AD-joined SMB3 share, with strict locking enforced at the proxy. |

## Posture

- **Single maintainer, AI-assisted.** These repos are built by one
  person working with AI agents (primarily Claude Code). The
  `AGENTS.md` files in each repo are vendor-neutral guides that any
  coding agent can use as a project brief; `CLAUDE.md` is a thin
  Claude-Code-convention pointer back to `AGENTS.md`.
- **Tested where it counts.** Each repo has unit tests for its pure
  shape-producing helpers and a lab-scenario runner that exercises
  end-to-end flows against real Hyper-V VMs. The discipline is
  deliberately small-shop-sized — no per-PR CI, no per-commit
  matrix; manual release-gate checklist plus fast unit tests.
- **Operator vs builder split.** Operator-facing surfaces (MOTD,
  console wizards, error messages) read as boring sysadmin; the
  bespoke nature stays on the builder-facing docs.

## Issues, contributions, contact

Per-repo issue trackers are open on each repository's GitHub page.
For org-level questions: <admin@naimorinc.com>.

Contributions are welcome but the maintainer will be slow — this is
infrastructure for a small shop's actual production environment,
and changes to the appliance images get reviewed against that
environment before landing.

## License

Each repo carries its own `LICENSE` file. Default is MIT.

---

Naimor, Inc. — Snohomish, Washington — <https://naimormetalfabrication.com>
