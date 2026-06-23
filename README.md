# luci-app-zapret

Minimal LuCI panel for the upstream **[`bol-van/zapret`](https://github.com/bol-van/zapret)** project on OpenWrt / GL.iNet routers.

This repository provides a compact LuCI front-end for deployments based on **`zapret`**. It does **not** replace or bundle the upstream project itself; it complements it with an operational web panel.

Originally built and tested on:
- **GL.iNet Flint 2 (GL-MT6000)**
- **OpenWrt 25.12.2**
- manual `zapret` install in **`/opt/zapret`**
- init service at **`/etc/init.d/zapret`**

## What it shows

Menu path:
- **Services → Zapret**

The panel displays:
- service state;
- autorun state;
- running instance count;
- PIDs;
- `nfqws` version;
- active `nfqws` command line;
- current queue rules (`list_table` output);
- current `/opt/zapret/config`.

It also provides basic control buttons:
- Enable / Disable autorun
- Start / Restart / Stop
- Refresh
- Copy current command / rules / config sections

## Localization

The panel is runtime-localized and currently supports:
- **English** — default/base language
- **Russian** — automatically selected when the current LuCI / browser locale starts with `ru`

There is no manual language switch in the panel itself.
The UI language is chosen automatically from the current LuCI page language (with browser locale as fallback).

## Important scope

This package is a **LuCI companion panel for the upstream `bol-van/zapret` project**.
It is **not** a full-featured upstream GUI for `zapret`, and it does not attempt to replace the upstream runtime or its strategy tooling.

It is meant for setups where:
- upstream `zapret` is already installed manually;
- config lives in `/opt/zapret/config`;
- LuCI only needs status + basic control + visibility into the active runtime.

## Requirements

The panel expects the following paths to exist on the router:
- `/etc/init.d/zapret`
- `/opt/zapret/config`
- `/opt/zapret/nfq/nfqws`

## Repository layout

```text
.
├─ htdocs/
│  └─ luci-static/resources/view/zapret/status.js
├─ root/
│  └─ usr/share/
│     ├─ luci/menu.d/luci-app-zapret.json
│     └─ rpcd/acl.d/luci-app-zapret.json
├─ Makefile
└─ README.md
```

## Buildroot packaging

This repository is structured like a standard LuCI package.
You can place it into an OpenWrt feed or package tree and build it with the rest of the image.

## Manual installation on a running router

If you only want to install the panel files on a router that already has `zapret`, copy these files:
- `root/usr/share/luci/menu.d/luci-app-zapret.json` → `/usr/share/luci/menu.d/`
- `root/usr/share/rpcd/acl.d/luci-app-zapret.json` → `/usr/share/rpcd/acl.d/`
- `htdocs/luci-static/resources/view/zapret/status.js` → `/www/luci-static/resources/view/zapret/`

Then reload LuCI components:

```sh
rm -f /tmp/luci-indexcache /tmp/luci-modulecache/* 2>/dev/null || true
/etc/init.d/rpcd reload || /etc/init.d/rpcd restart
/etc/init.d/uhttpd reload || /etc/init.d/uhttpd restart
```

## Notes

- This panel is intentionally read-mostly, with only basic service control.
- It does not try to edit `zapret` strategy internals yet.
- It assumes LuCI JS views and rpcd ACLs available on modern OpenWrt builds.

## License

MIT
