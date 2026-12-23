<p align="center">
  <img src="https://services.stux.dev/assets/img/services/stux-dev-status.png" height="100" alt="Stux.Dev Status icon">
</p>

# Stux.Dev Status

### *Live status of Stux.Dev's website, services and Labs, powered by [GitHup](https://githup.stux.group).*

**Status page:** [status.stux.dev](https://status.stux.dev)

<!-- A live badge: reads the overall status straight from data/summary.json. -->
[![Stux.Dev status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FStuxDev%2FStatus%2Fmain%2Fdata%2Fsummary.json&query=%24.status&label=status&style=for-the-badge)](https://status.stux.dev)

## Current status

Updated by GitHup whenever the status page is rebuilt (hourly, and when a status changes).

<!-- githup:start -->
<!-- This table is written by GitHup (https://github.com/StuxGroup/GitHup); edits here are overwritten. -->

**Partial outage** · [Live status page](https://status.stux.dev/)

| Group | Monitor | Status | Uptime (24 h) | Uptime (7 d) | Uptime (30 d) | Response time (24 h) |
| ----- | ------- | ------ | ------------- | ------------ | ------------- | -------------------- |
| | [Stux.Dev](https://stux.dev/) | **Down** | 88.88% | 83.18% | 92.25% | 426 ms |
| | [Stux.Dev Services](https://services.stux.dev/) | Up | 100.00% | 100.00% | 100.00% | 170 ms |
| | [Stux.Dev Media CDN](https://global.media.stux.dev/icon.png) | Up | 100.00% | 100.00% | 100.00% | 223 ms |
| Services | [Stuxs.Tools](https://stuxs.tools/) | **Down** | 88.88% | 83.18% | 92.09% | 1047 ms |
| Services | [Downl.one](https://downl.one/api/health.php) | Up | 100.00% | 100.00% | 100.00% | 2006 ms |
| Services | [Sm.lol](https://sm.lol/) | Up | 100.00% | 100.00% | 100.00% | 306 ms |
| Services | [Sm.lol Certificates](https://tiny1.servers.uk.stuxedo.net/certificates-ok.txt) | Up | 100.00% | 100.00% | 100.00% | 419 ms |
| Labs | [Stux.Dev Labs](https://labs.stux.dev/) | **Down** | 88.88% | 83.18% | 92.09% | 879 ms |
| Labs | [AutoScroll](https://autoscroll.stux.dev/) | Up | 100.00% | 100.00% | 100.00% | 392 ms |
| Templates | [Stux.Dev Soonpage](https://soonpage.stux.dev/) | Up | 100.00% | 100.00% | 100.00% | 144 ms |
| Templates | [Stux.Dev Maintenancepage](https://maintenancepage.stux.dev/) | Up | 100.00% | 100.00% | 100.00% | 138 ms |
| Templates | [Stux.Dev Servicepage](https://servicepage.stux.dev/) | Up | 100.00% | 100.00% | 100.00% | 123 ms |
| Templates | [Stux.Dev GitHub Pages Redirect](https://stuxdev.github.io/) | Up | 100.00% | 100.00% | 100.00% | 96 ms |
<!-- githup:end -->

## What's monitored

GitHup checks each monitor in [`.githup.yml`](.githup.yml) regularly. The workflow asks GitHub for a run every 5 minutes, but GitHub runs schedules best-effort and often less often (when a run is late it checks up to 4 times, 5 minutes apart, to fill the gap); the status page shows the real check rhythm over the last 24 hours:

- **Stux.Dev** and the **Stux.Dev media CDN**, at the top of the page
- **Stux.Dev:** the website, Stux.Dev Services and the media CDN
- **Services:** Stuxs.Tools, Downl.one and Sm.lol, plus the certificates on Sm.lol's server (tiny1)
- **Labs:** Stux.Dev Labs and AutoScroll
- **Templates:** Stux.Dev Soonpage, Maintenancepage, Servicepage and GitHub Pages Redirect

To add a service, add a monitor to the right group there (or a new group).

When a service goes down, GitHup opens an Issue on this repository (labelled `githup`,
`incident`, `status` and the monitor's slug) and closes it with the downtime when it recovers.
To announce planned maintenance, open an Issue yourself with the `githup` and `incident` labels
(plus the monitor's slug to link it); it shows on the status page.

## How it works

- **`.github/workflows/status.yml`** asks GitHub to run a GitHup `check` every 5 minutes (best-effort, so often less often; with `fill-gaps`, up to 4 checks when the schedule is late) and commits the
  results to `data/` as `github-actions[bot]`. When a status changes, hourly, and on pushes, it
  builds the GitHup status page into `_site` (with `site-dir`), and deploys it with `actions/deploy-pages`.
- **`legal:` in `.githup.yml`** (operator, company, contact, host, effective date) makes GitHup
  generate the **Boring Legal Stuff** hub at `/legal/` with its six sub-pages, a themed `404.html`, a
  `/sitemap/` page, `sitemap.xml` and `robots.txt` (the base URL is `site.url`). Nothing is hand-made: the
  footer shows only **Powered by GitHup vX.Y.Z**, linking to
  [GitHup's changelog](https://githup.stux.group/changelogs/#githup), so GitHup's is the one version and
  changelog on the page. This repo's own `CHANGELOG.md` and `VERSION.md` are for this repo only.
- **`data/`** is the monitoring history, created by the first check. Don't edit it by hand.
- **The status table above** is written by GitHup's `readme` mode between the
  `<!-- githup:start -->` and `<!-- githup:end -->` markers. Don't edit inside them.

## Local development

```bash
./dev-server.sh                 # or dev-server.bat on Windows; add a port as the last argument
./dev-server.sh --no-dev-mode   # production rendering
./dev-server.sh --lan           # also open it from a phone on your network
```

Add `--lan` to open it from a phone or another device on your local network: it listens on all interfaces instead of `127.0.0.1` only, and prints the addresses to open (usually the `192.168.x.x` one; allow Python through the firewall if asked).

`dev-server` generates 90 days of example data, builds the status page into `.dev/public` with
`DEV_MODE` on, with its legal pages, 404 and sitemap, and serves it at
`http://127.0.0.1:8000`. It uses GitHup from `$GITHUP_PATH`, a sibling `../GitHup` checkout, or
a fresh clone in `.dev/GitHup`.

## Hosting

GitHub Pages, deployed by Actions (**Settings → Pages → Source: GitHub Actions**), with the custom
domain `status.stux.dev` set in the Pages settings. DNS: a `CNAME` record for `status` pointing
at `stuxdev.github.io`. The repository is public, so the page's live refresh can read
`data/summary.json` straight from GitHub.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

Work and releases happen on the `test` branch. Changes reach `staging` and then `main` (live) only through pull requests: `test` → `staging` → `main`. Release commits and tags are made on `test` (`git push origin test --tags`) and go live when the `staging` → `main` pull request is merged.

## License

The code in this repository is MIT, copyright © Stux.Group, see [LICENSE](LICENSE). The
Stux.Dev and Stux.Group names, logos and branding are not covered by the license.

---

*Built & Maintained by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.dev/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.dev/icon-dark.png"><img src="https://global.media.stux.dev/icon-dark.png" height="14" alt="Stux.Dev" valign="middle"></picture> [Stux.Dev](https://stux.dev), Hosted by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stuxedo.com/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stuxedo.com/icon-dark.png"><img src="https://global.media.stuxedo.com/icon-dark.png" height="14" alt="Stuxedo" valign="middle"></picture> [Stuxedo](https://stuxedo.com).  
Stux.Dev is a part of the <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture> Stux.Group brand of businesses.*
