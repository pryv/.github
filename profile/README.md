
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-pryv-dark.png">
    <img alt="Pryv" src="assets/logo-pryv-light.png" width="220">
  </picture>
</p>

<p align="center"><strong>Personal data &amp; privacy management — open source</strong></p>

<p align="center">
  <a href="https://digitalpublicgoods.net/registry/pryv-io.html"><img alt="Digital Public Good" src="assets/dpg-badge.png"></a>
</p>

<p align="center">
  🌐 <a href="https://pryv.github.io/www">Website</a> ·
  📖 <a href="https://pryv.github.io">Developer docs &amp; API reference</a> ·
  🇨🇭 Made in Switzerland
</p>

---

## What is Pryv?

Pryv.io is a **data privacy management solution** designed to collect, store and
share personal data in compliance with privacy regulations (**GDPR, HIPAA, LPD**).
It provides a RESTful API for managing user data organized into **streams**
(hierarchical categories) and **events** (timestamped data points), with
fine-grained access controls and real-time notifications.

It serves as the backend for applications in health, quantified self, smart cities,
and any domain requiring **data sovereignty and consent management**. Each user's
data is isolated and access-controlled independently.

- **Privacy by design** — consent, access scoping, and audit are first-class.
- **Self-hostable & open** — run your own core; no vendor lock-in.
- **Standards-friendly** — JSON over HTTPS, OAuth2-style authorization, typed events.
- **A [Digital Public Good](https://digitalpublicgoods.net/registry/pryv-io.html).**

## Start here

| I want to… | Go to |
|---|---|
| 🚀 **Run a Pryv.io server** | [**open-pryv.io**](https://github.com/pryv/open-pryv.io) — the open-source v2 API server (single binary / Docker) |
| 💻 **Build an app against Pryv** | [**lib-js**](https://github.com/pryv/lib-js) — the `pryv` JavaScript client (Node + browser) |
| 📚 **Read the API & guides** | [**dev-site**](https://github.com/pryv/dev-site) → [pryv.github.io](https://pryv.github.io) |
| ✅ **Check regulatory coverage** | [**compliance-matrix**](https://github.com/pryv/compliance-matrix) — GDPR / HIPAA mapping |

## Extend it

- [**pryv-datastore**](https://github.com/pryv/pryv-datastore) — SDK to plug external data stores into a core.
- [**data-types**](https://github.com/pryv/data-types) — canonical event-type JSON Schemas.
- [**app-web-auth3**](https://github.com/pryv/app-web-auth3) — the customizable authorization / login web app.
- [**pryv-account-backup**](https://github.com/pryv/pryv-account-backup) — subject data export (DSAR / right-to-portability).

## Quick taste (lib-js)

```js
import Pryv from 'pryv';

const conn = new Pryv.Connection('https://<token>@<username>.pryv.me');
await conn.api([
  { method: 'events.create',
    params: { streamId: 'weight', type: 'mass/kg', content: 72.3 } }
]);
```

## For AI agents 🤖

Pryv's documentation is published in the [llms.txt](https://llmstxt.org) format:

- [**pryv.github.io/llms.txt**](https://pryv.github.io/llms.txt) — orientation index
- [**pryv.github.io/llms-full.txt**](https://pryv.github.io/llms-full.txt) — single-page technical reference (read this before driving the API)

## Community & support

- 📖 Documentation: **https://pryv.github.io**
- 🐛 Issues: open one on the relevant repository above.
- 🔒 Security: see [`SECURITY.md`](https://github.com/pryv/.github/blob/main/SECURITY.md) for responsible disclosure.

<p align="center"><sub>BSD-3-Clause / open-source across most repositories · © Pryv</sub></p>
