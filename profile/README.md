# Cue

**A local-first, zero-knowledge application for capturing what matters, processing it deliberately, and keeping every calendar in one place — with no account, and with no one else able to read your data.**

---

## Overview

Cue is built for the moment a thought arrives at the wrong time: someone mentions a date in passing, a task occurs to you while you are away from your desk, a detail surfaces that you cannot afford to lose. Most note and task applications either add friction at exactly that moment, or quietly bury what you captured in an ever-growing pile you never return to.

Cue takes a different position. Capture is instantaneous and requires no decisions. Everything you record lands in a single inbox. You then process that inbox **one item at a time**, making a clear choice for each, instead of staring at a long list and triaging endlessly. Above that sits a unified calendar that merges every source you use, and an assistant that can answer questions about your own data — all running on your devices, under your control.

The project is open source. A separate, optional paid service exists only to provide zero-setup synchronization for people who do not wish to self-host. The application itself is fully functional without it.

---

## Design principles

These constraints shape every decision in the project.

- **Local-first.** Your data lives on your devices and is fully usable offline. The application never blocks on a network request, and it does not require a server to function.
- **Zero-knowledge.** Identity is a cryptographic key pair generated on your device. There is no account to create. Synchronization, when enabled, moves only encrypted data that the relay cannot read.
- **You own your storage.** Devices synchronize directly over your local network or through a node you run yourself. The hosted relay is a convenience, never a requirement.
- **One language end to end.** The entire codebase is TypeScript, so a contributor who knows the web platform can work on any part of it — engine, interface, or synchronization.
- **Convenience is the product, not access.** The open-source build is complete. The subscription sells effortless cross-network sync and backup, not features withheld from everyone else.

---

## What Cue does

### Capture

A single, always-available input records a note in well under two seconds. No fields are required, no category must be chosen, nothing interrupts the thought. Captured items collect in one inbox, ready to be dealt with later. On desktop this is a global shortcut; on mobile, the system share sheet; in the browser, a one-click extension.

### Process

The defining feature. Rather than presenting a list to be sorted, Cue shows you a single item at a time and asks for one decision:

- **Do now** — complete it immediately and move on.
- **Schedule** — assign it a time; it becomes a reminder and appears on your calendar.
- **Delegate** — record who is responsible and hand it off.
- **Drop** — discard it deliberately.

Items are presented oldest first, with the option to promote anything to the front of the queue. This turns an overwhelming backlog into a short, finite sequence of deliberate choices.

### Master calendar

Cue imports your existing calendars — Google, Outlook, Apple, or any standard calendar feed — and merges them into one view. Imported events are shown as read-only references, visually distinct and color-coded by source. Your own Cue events and scheduled tasks sit on top as a fully editable layer. The result is a single, authoritative picture of your time, regardless of how many calendar accounts you actually use.

### Assistant

An optional assistant can answer questions about your own schedule and notes — for example, what your week looks like, or whether you ever recorded a particular detail. It runs on your device: structured data such as your calendar and tasks is queried directly for precise answers, while free-text notes are retrieved through on-device search. You may connect a local model, supply your own provider key, or use the managed option in the paid tier. In every case, the reasoning happens with data decrypted on your device, never on a server that can read it.

### Secure sharing and file transfer

Notes and files can be shared with specific people through encrypted shared spaces. Each space carries its own key, granted to a recipient by encrypting it to their public key; access can later be revoked. Sending a file securely is simply the smallest case of this mechanism — encrypt it, grant one recipient access, and let the space expire. No third party can read the contents at any point.

---

## Privacy and synchronization

Cue's architecture is what makes its privacy claims true rather than aspirational.

Every device holds a complete, independent copy of your data. Edits made on different devices — even while offline — merge automatically and without conflict when the devices reconnect, using conflict-free replicated data types. There is no central source of truth that must be online for the system to work, and your data is safe the instant it exists on more than one device.

Synchronization is offered in tiers, and you choose how far your data travels:

| Tier | How devices connect | Infrastructure | What a server can see |
| --- | --- | --- | --- |
| Local only | A single device | None | Nothing |
| Local network | Directly, over your Wi-Fi | None | Nothing |
| Self-hosted node | Through a node you run | A small machine you control | Encrypted data only |
| Hosted relay (paid) | Anywhere, with no setup | Operated for you | Encrypted data only |

The hosted relay never receives readable data. It forwards encrypted updates it cannot decrypt and keeps an encrypted backup. Self-hosters can achieve the same reach at no cost by running their own node.

---

## Platforms

Cue is designed to be present wherever you are. The platform applications share a single core, so behavior is consistent everywhere and a fix in one place applies to all.

| Platform | Status |
| --- | --- |
| Web | In development (first surface) |
| Desktop (Windows, macOS, Linux) | Planned |
| Mobile (iOS, Android) | Planned |
| Browser extension | Planned |
| Self-hosted synchronization node | Planned |

Devices are linked to one another by scanning a QR code, which establishes a shared encryption key without any account or password.

---

## Repositories

| Repository | Visibility | Purpose |
| --- | --- | --- |
| [cue](https://github.com/cuenest/cue) | Public | The core monorepo: shared engine, shared interface components, and every platform application |
| [.github](https://github.com/cuenest/.github) | Public | This profile and the organization-wide community guidelines |
| cue-cloud | Private | The hosted, zero-knowledge synchronization and billing service that funds the project |
| docs | Private | The user-facing documentation site |

The boundary between public and private is the boundary between the software and the business. Everything that touches your data, and every feature, is open and runs on your device. Only the optional hosted relay and billing are kept private.

---

## Project status and roadmap

Cue is in early development. The work is organized into phases, each independently usable.

| Phase | Scope | State |
| --- | --- | --- |
| 0 | Single-device capture and the processing queue | In progress |
| 1 | Multi-device synchronization, QR linking, self-hosted node | Planned |
| 2 | Master calendar with multi-source import | Planned |
| 3 | Shared spaces, per-person permissions, secure file transfer | Planned |
| 4 | On-device assistant | Planned |

Follow the [cue](https://github.com/cuenest/cue) repository to track progress.

---

## Technology

The project is TypeScript throughout. The web and shared interface are built with React. Platform applications wrap the shared core for native distribution, and the browser extension reuses the same components. Local state is modeled as a conflict-free replicated data type and persisted to each device. The hosted relay is a lightweight service that handles only encrypted data.

---

## License

The open-source `cue` repository is intended to be released under the GNU Affero General Public License v3.0, which keeps the project open even when run as a network service. The hosted service remains proprietary. Final license terms are being confirmed prior to the first public release.

---

## Contributing and community

Cue is built in the open and welcomes contributors. The most approachable place to start is the shared engine, where the core logic lives independently of any interface. Please read the [contributing guidelines](https://github.com/cuenest/.github/blob/main/CONTRIBUTING.md) before opening a pull request, and feel free to open an issue to discuss larger changes first.

Community channels and contact details will be listed here as they are established.
