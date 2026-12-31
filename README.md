# KesselTech auf GitHub

Dieses Repository enthält das öffentliche Profil der Organisation
[KesselTech](https://github.com/kesseltech). Die Profilseite selbst steht in
[profile/README.md](profile/README.md).

## Inhalt

| Datei | Zweck |
|---|---|
| `profile/README.md` | Öffentliche Profilseite |
| `external/brand/release/` | Logos für helle und dunkle Darstellung und das Logo mit Fläche für E-Mail-Signaturen, unverändert aus einem Release von `brand` |
| `external/brand/logo/png/` | Dieselben Dateien unter den festen Adressen, kopiert von `scripts/publish-logos` |
| `vendir.yml`, `vendir.lock.yml` | Welche Dateien aus welchem Release (nur freigegebene, kein Manifest) und der genaue Commit |
| `renovate.json` | Renovate hebt das Release-Tag und holt die Dateien neu |
| `scripts/check` | Prüftor: jede im Profil verlinkte Datei existiert, die Logos passen zum Release |

## Logos

Die Logos kommen aus einem Release des privaten Repos `brand`. vendir holt davon nur die drei
freigegebenen Dateien nach `external/brand/release/` (Handbuch CODE-8), kein Manifest und nichts sonst,
weil dieses Repository öffentlich ist. `scripts/publish-logos` kopiert sie nach `external/brand/logo/png/`.
Diese Adressen und Dateinamen ändern sich nie, weil das Profil, eingerichtete Signaturen und schon verschickte
Mails sie laden. Das Logo mit Fläche (`kessel-logo-horizontal-navy-plate.png`) zeigt das Profil nicht; die
E-Mail-Signaturen aus `brand` laden es von hier, damit es im Dunkelmodus der Mail-Apps lesbar bleibt.

Neue Releases bringt Renovate als PR; dort `scripts/publish-logos` ausführen und mit committen, sonst schlägt
`scripts/check` an. Von Hand, mit Lesezugriff auf `brand` (etwa über `gh auth setup-git`): Tag in `vendir.yml` ändern,
`vendir sync`, `scripts/publish-logos`, `scripts/check`. Die Dateien werden nie bearbeitet. Eine weitere Datei kommt
nur nach ausdrücklicher Freigabe in `includePaths`.

## Pflege

Die Seite ist öffentlich: sachlich, ohne Emojis, im Wortlaut der Website. Die Bildadressen zeigen
absichtlich auf dieses Repository, damit die Seite unabhängig von privaten Repositories funktioniert.
