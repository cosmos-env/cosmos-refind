# cosmos-refind

Graphical boot manager: OS icon tiles with a cursor triangle, tool-icon row, help line at the bottom.

Atlas package `com.cosmos.bootloader.refind` (`kind: tool`). Preview the menu in Cosmos tty1:

```sh
atlas install refind
bootloader show refind
```

## Upstream (1:1 reference)

- Official repo/site: https://sourceforge.net/projects/refind/
- Upstream: rEFInd Boot Manager
- Screenshot: https://thumb.wikimedia.org/wikipedia/commons/thumb/8/8b/REFInd_boot_selection_screenshot.png/960px-REFInd_boot_selection_screenshot.png
- Screenshot page: https://commons.wikimedia.org/wiki/File:REFInd_boot_selection_screenshot.png

Default config templates (upstream formats) live in `.config/` in this repo;
the installed copy is under `app/.config/`.
