# cosmos-refind

Graphical boot manager: OS icon tiles with a cursor triangle, tool-icon row, help line at the bottom.

Atlas package `com.cosmos.bootloader.refind` (`kind: tool`). Install and select in Cosmos tty1:

```sh
atlas install refind
bootloader set refind
```

Default config templates (upstream formats) live in `.config/` in this repo;
the installed copy is under `app/.config/`.
