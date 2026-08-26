# agentcomposer-releases

Download-Artefakte für **AgentComposer**, den maind-Fork von VS Code.

Dieses Repo enthält **nur die gebauten Dateien** — keinen Quellcode, kein
Build-Rezept. Das Rezept (`product.json`-Overrides, Patches, Build-Skripte)
lebt im privaten `maind-dev/agentcomposer`.

## Warum das öffentlich ist

Der Update-Kanal von AgentComposer holt seine Downloads **anonym**: der
eingebaute Updater (Squirrel.Mac bzw. der Windows-Installer) und die
Update-Notification der maind-Extension senden keine Credentials mit. Ein
Release-Asset in einem privaten Repo antwortet ihnen mit 404 — der Client
bekäme also brav sein „Update verfügbar" und scheiterte still am Laden.

Dieses Repo existiert genau deshalb: damit die Assets erreichbar sind, ohne
dass das Build-Rezept öffentlich werden muss.

## Was hier liegt

Pro Release ein ZIP je Plattform, dazu die SHA-256-Summe in den Release-Notes.
Der Update-Server (`app.maind.dev/api/update/...`) verweist auf genau diese
URLs und liefert dieselbe Prüfsumme mit — der Client verifiziert sie vor dem
Austausch.

Die Release-Identität ist **nicht** der Tag, sondern der `commit` in den
Release-Notes: er entspricht dem HEAD des Build-Repos und ist der Wert, den
`product.commit` im Bundle trägt und den der Update-Server vergleicht.

## Diese Builds sind unsigniert

Closed Beta. Es gibt keine Apple-Notarisierung und keine
Windows-Code-Signatur:

- **macOS:** beim ersten Start Rechtsklick auf die App → *Öffnen*. Ein
  Doppelklick zeigt stattdessen „kann nicht geöffnet werden".
  Der **automatische** Update-Weg funktioniert auf macOS unsigniert
  grundsätzlich nicht — Squirrel.Mac verweigert unsignierte Apps. Bis zur
  Signatur meldet die gebündelte maind-Extension neue Versionen, und der
  Austausch ist Handarbeit: App beenden, ZIP entpacken, nach `/Applications`
  ziehen. Einstellungen und Extensions überleben das, sie liegen in
  `~/.agentcomposer`.
- **Windows:** SmartScreen warnt beim ersten Start.

Releases sind als **Pre-Release** markiert, solange das so ist.

## Lizenz

Die Builds sind **proprietär** (kein Open Source). Download und Nutzung
gemäß [LICENSE](./LICENSE) (AgentComposer End User License) und den
[MAIND Terms of Service](https://maind.dev/terms).

AgentComposer basiert auf Microsofts „Code - OSS" (MIT); die
Open-Source-Attributionen liegen im App-Bundle (`ThirdPartyNotices.txt`)
und bleiben von der End User License unberührt.

## Fehler melden

Issues bitte im Produkt-Repo, nicht hier — hier liegen nur Dateien.
