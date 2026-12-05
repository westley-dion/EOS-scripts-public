# EOS-scripts-public

> **Origin:** based on [philippebureau/EOS-scripts-public](https://github.com/philippebureau/EOS-scripts-public) by Philippe Bureau (Arista Networks). I added SWIX packaging, release automation and new scripts. Original commit history is preserved.

EOS scripts that can be used manually or in conjunction with event-handler.

## Installation

From EOS enable mode:
```
copy https://github.com/wdion-arista/EOS-scripts-public/releases/download/v1.0.5/pingLldpIP-1.0.5-1.noarch.swix extension:
extension pingLldpIP-1.0.5-1.noarch.swix
show extensions
```

### Persist across reboots

```
copy installed-extensions boot-extensions
```
