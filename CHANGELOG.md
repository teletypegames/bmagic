# Changelog

## 0.1.1 — 2026-11-25

- Source documentation (Doxygen) with the release in the catalog; the program did not change

## 0.1.0 — 2026-10-13

First release: Boot Magic, a boot menu editor for DOS.

- Maps and edits the boot menu of `CONFIG.SYS` and `AUTOEXEC.BAT`: add, copy, rename, move, delete menu items, set the default, edit the lines of an item or a whole file
- The startup options of a Windows 95/98 `MSDOS.SYS`
- Changes only the lines it has to, keeping line ends and the EOF byte
- Shows a diff before saving and backs the files up to `BACKUP\NNN\`; backups can be listed, compared, restored and deleted
