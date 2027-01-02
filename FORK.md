# Fork-Pflege

Branch `external-links` = offizielles Release + eigene Commits.

- `origin`: eigener Fork (`budul100/Watcharr`)
- `upstream`: Original (`sbondCo/Watcharr`)

## Einmalig einrichten (pro Klon)

```powershell
git remote add upstream https://github.com/sbondCo/Watcharr.git
git config rerere.enabled true   # remembers resolved conflicts
```

Prüfen mit `git remote -v`.

## Bei einem neuen Release

```powershell
git switch external-links
git status                              # must be clean
git fetch upstream --tags

$old = git describe --tags --abbrev=0   # release the branch is based on
$new = "v4.7.0"                         # <-- set the new release here

git rebase --onto $new $old

codetidy hide
codetidy clean
git status                              # no tracked files changed or deleted?

git push --force-with-lease
```

Dann auf dem Server den `data`-Ordner sichern und neu bauen:

```
docker compose up -d --build
```

## Bei Konflikten

1. `git status` zeigt die betroffenen Dateien.
2. Konflikte auflösen (Visual Studio / VS Code).
3. `git add <Datei>`, dann `git rebase --continue`.
4. Abbrechen und alten Stand wiederherstellen: `git rebase --abort`.

## Kurz testen

Film, Serie und Person öffnen: Such-Icons vorhanden? Cast, Similar und Activity eingeklappt?
