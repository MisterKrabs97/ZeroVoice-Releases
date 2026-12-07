# ZeroVoice

**Privater Sprachchat für dich und deine Freunde – direkt von PC zu PC, mit möglichst wenig Verzögerung.**

Keine Konten, keine Server für eure Stimmen, kein Chat und keine Werbung. Raum erstellen, Code an Freunde schicken, reden.

![Ein ZeroVoice-Raum mit fünf Personen](docs/raum.png)

## Herunterladen

**[→ Neueste Version herunterladen](https://github.com/MisterKrabs97/ZeroVoice-Releases/releases/latest)**

1. Öffne den Link und klicke unter **Assets** auf **ZeroVoice-Setup.exe**.
2. Starte die Datei. ZeroVoice installiert sich nur für dein Windows-Konto; Administratorrechte sind nicht nötig.
3. Meldet Windows „Der Computer wurde durch Windows geschützt“, klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Der Hinweis erscheint, weil der Installer (noch) nicht signiert ist.

Danach aktualisiert sich ZeroVoice selbst: Gibt es eine neue Version, erscheint links unten **Auf … aktualisieren**. Ein Klick genügt; Einstellungen bleiben erhalten. Sofort nachsehen kannst du unter **Einstellungen → Nach Updates suchen**.

**Vorabversionen:** Experimentelle Funktionen erscheinen manchmal zuerst als *Pre-release* auf der [Release-Seite](https://github.com/MisterKrabs97/ZeroVoice-Releases/releases). Das automatische Update bietet sie nicht an; wer sie ausprobieren will, installiert sie von Hand. Die nächste reguläre Version kommt danach wieder automatisch.

**Voraussetzungen:** Windows 10 (22H2) oder Windows 11, 64 Bit. Ein Headset wird empfohlen, damit kein Echo entsteht.

## So funktioniert's

1. Anzeigenamen eingeben, Mikrofon und Kopfhörer links auswählen. Mit **Mich selbst hören** prüfst du, wie du klingst.
2. **Raum erstellen** – ZeroVoice bringt dich automatisch hinein.
3. **Code kopieren** und an deine Freunde schicken. Sie fügen ihn mit **Einfügen** ein und klicken **Beitreten**.

Wer den Raum erstellt, ist Gastgeber: Sein ZeroVoice vermittelt die Verbindungen und sollte laufen, solange ihr redet. Eine Einladung gilt 15 Minuten und lässt sich im Raum erneuern.

## Funktionen

**Sprache**
- Direkte, verschlüsselte Verbindung zwischen den PCs (WebRTC) für bis zu fünf Personen.
- Auf geringe Latenz ausgelegt: Opus-Codec mit 5-ms-Blöcken und 64 kbit/s, Windows-Low-Latency-Modus, wenn der Treiber ihn bietet, und ein Empfangspuffer, der sich bei Aussetzern anpasst und danach wieder schrumpft.
- **Rauschunterdrückung** per Knopf: filtert Lüfter, Rauschen und Brummen, auch während du sprichst – ohne spürbare Verzögerung.
- **Echounterdrückung** zum Einschalten (Einstellungen → Mikrofon): Hören sich andere über dein Mikrofon selbst, etwa bei manchen Funk-Headsets, entfernt ZeroVoice dieses Echo – nur auf deinem PC und ohne zusätzliche Verzögerung.

**Steuerung**
- Mikrofon stummschalten, Raumton abschalten und Ausgabelautstärke direkt in der unteren Leiste.
- Drei Mikrofonmodi: immer an, Push-to-Talk (Strg + Alt + Leertaste) oder Sprachaktivierung mit einstellbarer Schwelle.
- Frei belegbare globale Hotkeys, die auch funktionieren, während ein anderes Programm oder Spiel im Vordergrund ist.
- Lautstärke und Stummschaltung für jede Person einzeln.
- Grüner Ring zeigt, wer gerade spricht.

**Sonstiges**
- Spotify-Steuerung: Titel, Cover, Wiedergabe und Spotify-Lautstärke direkt in ZeroVoice, ohne zusätzliche Anmeldung.
- **Spotify-Sync (experimentell):** Mit dem Knopf **Sync** in der Spotify-Karte hören alle im Raum Spotify an derselben Stelle, jeder mit dem eigenen Konto und ohne Spotify Jam. Alle starten dafür dieselbe Playlist ohne Zufallswiedergabe; der Gastgeber gibt den Takt vor. Anfangs aus, jederzeit ein- und ausschaltbar. Es wird keine Musik übertragen.
- Deutsch und Englisch.
- Automatische Updates aus diesem Repository, auf Wunsch auch sofort per **Nach Updates suchen**.
- Diagnoseprotokoll bei Problemen (**Erweitert → Diagnoseprotokolle öffnen**), ohne Namen, Raumcodes oder Adressen.

## Privatsphäre

- Kein Konto, keine Aufnahme, keine Telemetrie.
- Eure Stimmen gehen verschlüsselt direkt von PC zu PC. Über einen Relay-Server (TURN) läuft Audio nur, wenn ein eigener Raumserver mit Relay eingerichtet ist; auch dann bleibt es verschlüsselt.
- Für den Verbindungsaufbau startet ZeroVoice beim Gastgeber einen temporären HTTPS-Raumserver über Cloudflare. Raumserver und Cloudflare sehen Anzeigenamen, Raumname und IP-Adressen, aber keine Gespräche.
- ZeroVoice fragt beim Start und alle sechs Stunden bei GitHub nach einer neuen Version. Heruntergeladen wird nur nach deinem Klick, und der Installer wird vor dem Start anhand seiner Prüfsumme geprüft.

## Stand

ZeroVoice ist in aktiver Entwicklung und wird bisher im Freundeskreis getestet. Sitzen beide Seiten hinter sehr strengen Routern oder Mobilfunk-NAT, klappt die direkte Verbindung ohne eigenen Relay-Server eventuell nicht. Läuft etwas nicht rund, hilft das Diagnoseprotokoll der betroffenen Sitzung am meisten.

## Lizenz und Quellcode

ZeroVoice steht unter der **GNU GPL v3**. Jedes Release enthält den vollständigen Quellstand (**ZeroVoice-Source.zip**) samt verwendeter Bibliotheken. ZeroVoice baut auf [SonoBus](https://github.com/sonosaurus/sonobus) und AoO, [JUCE](https://juce.com), [Opus](https://opus-codec.org), [RNNoise](https://github.com/xiph/rnnoise), [libdatachannel](https://github.com/paullouisageneau/libdatachannel) und [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) auf. Deren Lizenzen liegen dem Programm im Ordner `licenses` bei.

---

**English:** ZeroVoice is a private, peer-to-peer voice chat for small groups of friends on Windows 10/11, tuned for low latency, with optional noise suppression and automatic updates. Download **ZeroVoice-Setup.exe** from the [latest release](https://github.com/MisterKrabs97/ZeroVoice-Releases/releases/latest). The app is available in German and English. Licensed under GPLv3; the full source is attached to every release.
