# yoDEV Mail: Stalwart source code

yoDEV Mail (mail.yodev.dev) runs [Stalwart](https://github.com/stalwartlabs/stalwart), which is licensed under the
GNU Affero General Public License v3.0. As section 13 of that license requires, the complete source code of the
exact build we run is published here.

Each [release](https://github.com/yoDEV-dev/stalwart-source/releases) holds:

- `stalwart-yodev-<commit>-source.tar.gz`: the complete source of that build
- `SHA256SUMS`: checksums of the source archive and of the binary built from it

## What we changed

Our build is upstream Stalwart with one change: the Stalwart logo in calendar invitation and reminder emails, the
calendar reply page and the login page is replaced with the yoDEV {yo} icon, which those two pages also use as
their favicon. `YODEV.md` in each archive describes the change.

| Release | Upstream base | Running on mail.yodev.dev since |
|---|---|---|
| `v1.0.3-yodev-52a7ff1` | v1.0.3 | 2026-12-16 |
| `v1.0.1-yodev-229410d` | v1.0.1 | 2026-11-25 |

## License

Stalwart is © Stalwart Labs LLC, licensed under AGPL-3.0 (`LICENSE` here; `LICENSES/` inside each archive).
Our changes are released under the same license. The yoDEV name and {yo} logo are not covered by it.
