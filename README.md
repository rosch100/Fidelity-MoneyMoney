# Fidelity — MoneyMoney-Erweiterung

Depot, Umsätze und Kontoauszüge von Fidelity in MoneyMoney.

Version: **0.93** (Beta)
Repository: https://github.com/rosch100/Fidelity-MoneyMoney
Gemeinsame Infos: https://github.com/rosch100/moneymoney-extensions

## Installation

Website-Download (signiert, Version **0.93**):
[moneymoney.app/extensions](https://moneymoney.app/extensions/)

Aus diesem Repository (unsigniert, Version **0.93**, neuerer Code, Signatur ausstehend):
[Fidelity.lua](https://raw.githubusercontent.com/rosch100/Fidelity-MoneyMoney/main/Fidelity.lua)

Datei nach
`~/Library/Containers/com.moneymoney-app.retail/Data/Library/Application Support/MoneyMoney/Extensions`
kopieren, oder im Klon `./link_ext.sh` ausführen.

Unsignierte Plugins: MoneyMoney-**Beta**, Signaturprüfung unter
*MoneyMoney → Einstellungen → Erweiterungen* ausschalten.

## Einrichten

*Konto hinzufügen* → *Andere* → **Fidelity**.

Anmeldung per Cookie-Import (direktes Username/Passwort im Plugin ist derzeit
nicht möglich): Im Browser einloggen, Portfolio-Übersicht öffnen, Cookies mit
dem MoneyMoney Helper kopieren und als Passwort einfügen (`COOKIE:…`).
Schritt-für-Schritt: [Hub — Cookie-Import](https://github.com/rosch100/moneymoney-extensions#cookie-import-beta-extensions).

## Nutzung

Nach dem Einrichten den Zugang aktualisieren. Ist die Sitzung abgelaufen, zeigt
MoneyMoney das Passwortfeld: dort die frischen Cookies als `COOKIE:…` eingeben.

Der Cookie-Import bleibt gespeichert, solange die Sitzung gültig ist. Nach einem
Neustart von MoneyMoney ist dann kein neuer Import und kein neuer Login mit
SMS-Code nötig. Ist die gespeicherte Sitzung gültig, wertet die Erweiterung das
Passwortfeld nicht aus. Ohne in MoneyMoney gespeichertes Passwort fragt MoneyMoney
nach einem Neustart trotzdem nach dem Passwort.

Kontostand und Positionen kommen aus dem Portfolio. Umsätze liest die Erweiterung
seit dem letzten Abruf, höchstens für die letzten 91 Tage. Kontoauszüge stehen
als PDF über *Konto → Kontoauszüge* bereit.

## Fehler & Ideen

Issues bitte über GitHub melden:
[Neues Issue](https://github.com/rosch100/Fidelity-MoneyMoney/issues/new/choose).
Keine MoneyMoney-Logdateien anhängen — Details stehen im Bug-Formular.

## Buy me a coffee

Gefällt dir diese Erweiterung? Dann lade mich gerne auf einen Kaffee ein! ☕ Deine Unterstützung hilft mir dabei, weiter an coolen Features zu arbeiten.

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=rosch100&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/rosch100)

## Lizenz

MIT — siehe [LICENSE](LICENSE).
