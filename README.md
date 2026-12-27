# R.F.X.

My own agentic AI assistant: a self-hosted automation system running on a home Proxmox server with n8n, powered by an LLM agent and reachable through Telegram.

## Overview

R.F.X. is my attempt at building a personal agentic AI assistant from scratch. It isn't just a chatbot: it can reason through multi-step tasks, call tools, and act on my homelab. It runs on a Dell OptiPlex that's part of my home server setup. An Anthropic model, called through an n8n AI Agent node, monitors infrastructure and runs workflows, and I talk to it from my phone through Telegram.

> Note: earlier drafts of this README listed Gemini as the AI layer. The running system uses Anthropic.

![Proxmox VE summary for the debian-docker VM running n8n and R.F.X.](screenshots/rfx-proxmox-vm-101.png)

*The Proxmox VE summary for VM 101 (debian-docker), where Docker and n8n run R.F.X.*

## Stack

- **Hardware:** Dell OptiPlex 3060 Micro
- **Hypervisor:** Proxmox
- **VM:** Debian 13 ("debian-docker") running Docker
- **Orchestration:** n8n
- **AI layer:** Anthropic model via an n8n AI Agent node, callable as a tool from n8n workflows
- **Interface:** Telegram bot (working)

```
OptiPlex (Proxmox host) -> Debian VM (Docker) -> n8n -> Anthropic AI Agent <-> Telegram
```

## A Bug I Hit and Fixed: Realtek NIC Link-Flapping

Early on, the OptiPlex kept dropping its network link intermittently, with nothing obviously wrong at a glance. Proxmox's web UI, SSH access and every VM's network traffic all ride on that one link, so a flap doesn't just look like a blip: it can drop management access mid-task.

**Diagnosis.** Checking `dmesg` showed a repeated pattern with no correlation to network load:

```
dmesg | grep -i eth
```

The output showed repeated cycles of `r8169 0000:00:1f.6 eth0: Link is Down` followed by `Link is Up - 1Gbps/Full - flow control off`. There was no cable issue, no switch-side problem and no load pattern, which pointed to a negotiation issue rather than a physical fault.

The OptiPlex uses a Realtek RTL8168h chipset, which has a known history of instability with EEE (Energy Efficient Ethernet), a power-saving feature that renegotiates link state during idle periods. On some Realtek chips that renegotiation is unreliable and produces exactly this kind of flap. I checked the setting with:

```
ethtool --show-eee eth0
```

**Root cause:** EEE negotiation instability on the RTL8168h. The NIC and the switch weren't reliably agreeing on a low-power link state.

**The fix.** `ethtool --set-eee eth0 eee off` solves it immediately, but it doesn't survive a reboot. For a server meant to run unattended that isn't good enough, so I built a systemd oneshot unit that applies it at every boot, at `/etc/systemd/system/disable-eee.service`:

```ini
[Unit]
Description=Disable EEE on eth0 to prevent Realtek NIC link flapping
After=network.target
Wants=network.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool --set-eee eth0 eee off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Enabled with:

```
systemctl daemon-reload && systemctl enable --now disable-eee.service
```

**Why this shape:** `Type=oneshot` with `RemainAfterExit=yes` is the correct systemd pattern for a run-once configuration task rather than a long-lived daemon. `After=network.target` avoids a race where the service fires before `eth0` exists. `WantedBy=multi-user.target` ties it to normal boot, so there's no manual step and no cron job, and it can be inspected with `systemctl status` like any other service. No recurring drops since.

## Current Status

- **Telegram integration:** working. I can talk to R.F.X. through the bot.
- **Proxmox API integration (read-only host and VM monitoring):** working and validated end to end.
- **Access scope:** a dedicated API token with read-only permissions. No write capability yet, deliberately.
- **Known constraint:** the OptiPlex only has 8 GB RAM, which caps how much I can run alongside the VM.

## Key Decisions So Far

- n8n Merge nodes run in Append mode.
- Code nodes are JavaScript-only (Python 3 isn't installed on this box).
- HTTP Request nodes have Continue on Fail enabled, so one bad response doesn't kill a whole workflow.
- Read-only API access first. Write capability comes later, once the monitoring side is trustworthy.

## What's Next

- Introduce write capabilities once read-only monitoring is solid.
- Scale beyond the OptiPlex.

## Related

- [homelab-infrastructure](https://github.com/raafae-sj/homelab-infrastructure): the hardware, networking and services behind R.F.X.
- [proxmox-web-interface-troubleshooting](https://github.com/raafae-sj/proxmox-web-interface-troubleshooting): other real errors from this homelab, with fixes.

## Repository layout

```
README.md         this write-up
screenshots/      screenshots referenced by the README
LICENSE           MIT licence
```

## Licence

MIT — see [LICENSE](LICENSE).
