# Scoop Bucket Template

<!-- Uncomment the following line after replacing placeholders -->
[![Tests](https://github.com/WordlessEcho/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/WordlessEcho/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/WordlessEcho/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/WordlessEcho/scoop-bucket/actions/workflows/excavator.yml)

PR from me doesn't accepted by Scoop yet.

## Install

```pwsh
scoop bucket add echo https://github.com/WordlessEcho/scoop-bucket
scoop install echo/<manifestname>
```

## Packages
### natmap (migrated)
This project is used to establish a TCP/UDP port mapping from an ISP NAT public address to local private address.

[ScoopInstaller/Main#7481](https://github.com/ScoopInstaller/Main/issues/7481)

~~scoop install echo/natmap~~

```pwsh
scoop install main/natmap
```

### sctl
Control your real browser and ScriptCat from the CLI, AI clients (MCP) and scripts: tabs, browser data, page automation, debugging, raw CDP, and userscript management — one cross-platform binary.

[ScoopInstaller/Main#8918](https://github.com/ScoopInstaller/Main/issues/8918)

```pwsh
scoop install echo/sctl
```
