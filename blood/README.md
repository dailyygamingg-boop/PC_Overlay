# PC Overlay in Blood

Neufassung von `../pcoverlay.py` in [Blood](https://github.com/anomalyco/blood). Gleiche Oberfläche,
gleiche `config.json`, aber ein einzelnes Programm ohne Python und `pip`.

> Blood ist sehr neu ("early pre-alpha") und ändert sich noch stark. Der Compiler ist deshalb in
> `package.blood` auf 0.0.26 festgelegt. Nur im LAN oder per VPN benutzen.

## Bauen und starten

Zum Bauen: Linux x86-64 oder arm64, Clang 16+. Zum Ausführen: `ssh` (OpenSSH 8.4+), `flock`, `setsid`, GNU
`find`/`tar`/`coreutils` (auf den SSH-Zielen auch, außer `flock`, `setsid` und `ssh`).

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.26/tools/install/install.sh
sh install.sh --version 0.0.26
export PATH="$HOME/.blood/bin:$PATH"

cd blood
blood build -o pcoverlay      # ältere CPUs: BLOOD_CPU=generic blood build -o pcoverlay
./pcoverlay --lang de
```

Beim ersten Start werden Bind-IP, Port, Benutzer und Passwort abgefragt. Eine vorhandene
`config.json` der Python-Version lässt sich weiterverwenden: `./pcoverlay --config ../config.json`.
Optionen: `--config DATEI`, `--lang de|en|ru|ja|ko|zh`, `--reset`. Tests: `blood test`.

## Unterschiede zur Python-Version

- SSH läuft über das `ssh` des Systems. Hostschlüssel werden beim ersten Verbinden in `known_hosts`
  neben der `config.json` gemerkt. Ändert sich ein Schlüssel, wird die Verbindung abgelehnt.
- Verbindungen aus nicht erlaubten Netzen werden sofort geschlossen, statt mit 403 beantwortet.
- Dateigröße: kein festes Limit (an der 256-GiB-Marke getestet). Uploads kommen in 8-MiB-Stücken und
  landen direkt als `.pcoverlay-upload-….part` im Zielordner. Bricht einer ab, dieselbe Datei einfach
  noch einmal hochladen: er wird fortgesetzt. Wer das nicht will, löscht die `.part`-Datei.
- Downloads werden gestreamt, auch per SSH. ZIP-Downloads entstehen dagegen im Arbeitsspeicher und
  eignen sich nicht für sehr große Dateien.

## Aufbau

| Datei | Inhalt |
|---|---|
| `src/main.blood` | Start, Ersteinrichtung, Server |
| `src/server.blood` | Login, CSRF-Schutz, alle `/api`-Routen |
| `src/guard.blood` | Zugriff nur aus erlaubten Netzen |
| `src/exec.blood` | Befehle lokal oder per SSH ausführen |
| `src/files.blood`, `src/system.blood` | Dateien, System, Prozesse, Dienste |
| `src/config.blood`, `src/state.blood` | Konfiguration, gemeinsamer Zustand |
| `src/assets.blood` | HTML/JS-Oberfläche und Übersetzungen |
