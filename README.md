<div align="center">

<img src="bilder/banner.webp" alt="TimzTV: Fernsehen, Filme und Serien in einem Player, für Windows, Fire TV, Android-Tablet und iPad" width="100%">

<br><br>

<a href="https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-Windows.zip"><img src="bilder/btn-windows.webp" alt="Windows: ZIP herunterladen" width="250"></a>
<a href="https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-Android.apk"><img src="bilder/btn-android.webp" alt="Fire TV und Android: APK herunterladen" width="250"></a>
<a href="https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-iPad.ipa"><img src="bilder/btn-ipad.webp" alt="iPad: IPA herunterladen" width="250"></a>

<br>

**[Funktionen](#funktionen)** · **[Installieren](#installieren)** · **[Updates](#updates)** · **[Bedienung](#bedienung)** · **[Abgleich](#abgleich-zwischen-geräten)** · **[Hilfe](#hilfe-und-logs)**

**[Neueste Version und was neu ist](https://github.com/timz1337/TimzTV-Releases/releases/latest)**

</div>

<br>

TimzTV spielt deine eigene Playlist ab: Live-TV mit Programm, Filme und Serien,
auf PC, Fernseher und Tablet. Es sind **keine Sender enthalten**. Du trägst den
Zugang deines Anbieters selbst ein.

<br>

<img src="bilder/live.webp" alt="Live-TV mit Kategorien, Vorschau und Programm als Zeitstrahl" width="100%">

<div align="center"><sub>Live-TV: Kategorien, Vorschau und Programm auf einen Blick</sub></div>

<br>

<table>
<tr>
<td width="50%"><img src="bilder/start.webp" alt="Startseite mit großem Titelbild und Weiterschauen"><br><b>Start</b><br>Weiterschauen und Vorschläge in deiner Sprache.</td>
<td width="50%"><img src="bilder/player.webp" alt="Player mit Cover, Zeitleiste und Knöpfen"><br><b>Player</b><br>Cover, Zeit und ein Lichtstrahl als Zeitleiste.</td>
</tr>
<tr>
<td><img src="bilder/filme.webp" alt="Filme als Kacheln"><br><b>Filme</b><br>Mit Cover, Sprache, Bewertung und deinem Stand.</td>
<td><img src="bilder/serie.webp" alt="Seite einer Serie mit Staffeln und Folgen"><br><b>Serien</b><br>Staffeln und Folgen mit Bild und Beschreibung.</td>
</tr>
<tr>
<td><img src="bilder/suche.webp" alt="Suche über Sender, Filme und Serien"><br><b>Suche</b><br>Sender, Programm, Filme und Serien zugleich.</td>
<td><img src="bilder/kategorien.webp" alt="Eigene Kategorie mit Flagge und Regel"><br><b>Eigene Kategorien</b><br>Eine Regel wie „DE |“ sammelt alles Deutsche ein.</td>
</tr>
</table>

<sub>Aufnahmen aus der App im Design „Ice“. Alle Titel, Sender und Bilder darin sind erfunden.</sub>

<br>

<img src="bilder/film.webp" alt="" width="100%">

## Funktionen

<table>
<tr>
<td width="50%" valign="top">

**Live-TV**

- Programm als Zeitstrahl neben den Sendern, mit Vorschau
- Öffnet in der Kategorie, in der du zuletzt warst
- Eigene Kategorien mit Flagge und Regel, Favoritenordner
- Sender umbenennen, sortieren und ausblenden
- Zurückspulen, Archiv des Anbieters und Aufnahmen nach Plan
- Erinnerungen an Sendungen, eigene XMLTV-Programme

</td>
<td width="50%" valign="top">

**Filme und Serien**

- Weiterschauen an der richtigen Stelle, nächste Folge von selbst
- Intro überspringen: TimzTV lernt es am Ton der Folgen, die du schaust
- Fehlende Cover werden gesucht
- Downloads, auch ganze Staffeln
- Trailer, Entdecken-Seite und Untertitel aus dem Netz, mit eigenem kostenlosem Schlüssel

</td>
</tr>
<tr>
<td valign="top">

**Player**

- Senderliste neben dem laufenden Bild
- Tonspur, Untertitel, Tempo, Bildformat und Versatz
- Verbindet sich nach Abbrüchen von selbst wieder
- Sleep-Timer und Bildschirmfoto
- Eigenes Fenster, das vorne bleibt (Windows), Bild im Bild (Android-Tablet)

</td>
<td valign="top">

**Für dich eingerichtet**

- Mehrere Playlists, einzeln oder kombiniert
- Profile, Jugendschutz mit PIN, Sicherung in eine Datei
- Sechs Designs: Gold, Ice, Luna, Ruby, Jade, Violet, dazu eigene zum Teilen
- VPN per WireGuard-Datei, etwa Surfshark, oder SOCKS5 und HTTP-Proxy, nur für TimzTV
- Deutsch, Englisch und Arabisch

</td>
</tr>
</table>

**Quellen:** Xtream Codes, M3U (Adresse oder Datei), Stalker/MAG, Jellyfin, Emby,
Plex und Ordner im Heimnetz. Den Zugang kannst du auch per QR-Code am Handy
eintippen.

Trakt, Simkl und der Discord-Status sind eingebaut, aber noch nicht mit echten
Konten erprobt.

<br>

## Installieren

<details open>
<summary><b>Windows</b></summary>
<br>

1. [TimzTV-Windows.zip](https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-Windows.zip) laden.
2. Rechtsklick auf die ZIP, **Eigenschaften**, unten **Zulassen** anhaken, **OK**.
   Sonst warnt Windows beim Start, weil TimzTV nicht signiert ist.
3. In einen festen Ordner entpacken, zum Beispiel `C:\TimzTV`.
4. `TimzTV.exe` starten.

Kommt die Warnung trotzdem: **Weitere Informationen**, dann **Trotzdem ausführen**.

</details>

<details>
<summary><b>Fire TV Stick</b></summary>
<br>

1. Im Amazon-Store die App **Downloader** (von AFTVnews) installieren und einmal öffnen.
2. **Einstellungen → Mein Fire TV → Entwickleroptionen** öffnen. Fehlt der Punkt:
   unter **Mein Fire TV → Info** siebenmal auf den Namen des Sticks drücken.
3. **Unbekannte Apps installieren** öffnen und **Downloader** einschalten.
4. In Downloader diese Adresse eingeben und auf **Go** drücken:

   ```text
   github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-Android.apk
   ```
5. Nach dem Laden auf **Installieren**, danach die Datei mit **Delete** wegräumen.

Das geht nur auf Sticks mit Fire OS, zum Beispiel dem 4K Max. Sticks mit Vega OS
nehmen keine fremden Apps an: 4K Select, HD (2. Generation) und 4K (3. Generation).
[Liste bei AFTVnews](https://www.aftvnews.com/these-are-the-fire-tvs-that-dont-support-sideloading-or-downloader-due-to-vega-os-replacing-fire-os/)

</details>

<details>
<summary><b>Android-Tablet</b></summary>
<br>

1. Am Tablet [TimzTV-Android.apk](https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-Android.apk) laden.
2. Die Datei antippen. Fragt Android nach, dem Browser die Installation erlauben.
3. Auf **Installieren** tippen.

</details>

<details>
<summary><b>iPad</b></summary>
<br>

Ab iPadOS 15. TimzTV ist nicht im App Store, du signierst die Datei mit deiner
eigenen Apple-ID. Mit [Sideloadly](https://sideloadly.io) am PC:

1. [TimzTV-iPad.ipa](https://github.com/timz1337/TimzTV-Releases/releases/latest/download/TimzTV-iPad.ipa) laden.
2. iPad per Kabel anschließen und dem Computer vertrauen.
3. Die Datei in Sideloadly ziehen, Apple-ID eintragen und starten.
4. Am iPad unter **Einstellungen → Allgemein → VPN und Geräteverwaltung** deiner
   Apple-ID vertrauen.
5. Ab iPadOS 16 zusätzlich **Datenschutz und Sicherheit → Entwicklermodus** einschalten.

Mit einer kostenlosen Apple-ID läuft die App sieben Tage. Sideloadly kann sie von
selbst erneuern, wenn der PC an ist und das iPad im WLAN oder am Kabel findet.
[SideStore](https://github.com/SideStore/SideStore) ist die Alternative, die auf dem
iPad selbst erneuert.

Am iPad fehlen: VPN per WireGuard-Datei, Bild im Bild, Intros am Ton erkennen und
Aufnahmen im Hintergrund.

</details>

<br>

## Updates

TimzTV sucht beim Start nach einer neuen Version, zeigt, was neu ist, und fragt,
bevor es etwas tut. **Schließen** lässt alles, wie es ist. Playlists, Favoriten und
Einstellungen bleiben erhalten.

| | So kommt das Update an |
|---|---|
| Windows | TimzTV lädt es und bietet an, neu zu starten |
| Fire TV, Android | TimzTV lädt es, du bestätigst die Installation |
| iPad | Mit SideStore direkt, sonst die neue Datei mit derselben Apple-ID in Sideloadly ziehen |

Von Hand suchen oder abschalten: **Einstellungen → Updates und Hilfe**. Alle
Versionen und was sich geändert hat, stehen unter [Releases](https://github.com/timz1337/TimzTV-Releases/releases).

<br>

## Bedienung

### Fernbedienung

| Taste | Was passiert |
|---|---|
| OK auf einem Sender | Vorschau, noch einmal OK macht sie groß |
| OK halten | Menü zum Sender, zur Kategorie oder Folge, in „Weiterschauen“ Titel entfernen |
| Links | Von den Sendern zur Kategorie, noch einmal links ins Menü |
| Zurück | Schritt für Schritt zur Startseite, dort zweimal zum Beenden |
| Home | Schließt TimzTV, außer es läuft eine Aufnahme |

Bei laufendem Live-TV im Vollbild:

| Taste | Was passiert |
|---|---|
| Hoch, runter, Kanaltasten | Sender wechseln |
| Ziffern | Sendernummer direkt eingeben |
| Links | Senderliste, oder zurückspulen, wenn das eingeschaltet ist |

Erscheint **Intro überspringen**, genügt OK.

### Tastatur und Maus

| Taste | Was passiert | Taste | Was passiert |
|---|---|---|---|
| <kbd>Strg</kbd> + <kbd>F</kbd> | Alles durchsuchen | <kbd>Leertaste</kbd> | Pause |
| <kbd>F</kbd> oder Doppelklick | Vollbild | <kbd>J</kbd> / <kbd>L</kbd> | 10 Sekunden zurück / vor |
| Mausrad, <kbd>M</kbd> | Lautstärke, stumm | <kbd>G</kbd> | Senderliste |
| <kbd>P</kbd> | Eigenes Fenster | <kbd>I</kbd> | Technische Werte |
| Rechtsklick | Wie OK halten | <kbd>Esc</kbd> | Zurück |

Alle Tasten des Players lassen sich in den Einstellungen ändern.

### Tablet und iPad

Tippen blendet die Leiste ein und aus. Rechts hoch und runter wischen regelt die
Lautstärke, links die Helligkeit. Seitlich wischen wechselt den Sender oder spult,
Doppeltippen springt 10 Sekunden.

<br>

## Abgleich zwischen Geräten

Auf dem Fernseher anfangen, auf dem Tablet weiterschauen: Verlauf, Favoriten,
Kategorien, Profile und die meisten Einstellungen bleiben überall gleich.

- **Zuhause:** Geräte mit derselben Playlist finden sich im Heimnetz von selbst.
  Dafür müssen beide gleichzeitig offen sein.
- **Über deinen eigenen Server:** Damit klappt es auch unterwegs und wenn die Geräte
  nie gleichzeitig an sind. Das kleine Skript
  [`timztv-sync.sh`](https://github.com/timz1337/TimzTV-Releases/releases/latest/download/timztv-sync.sh) richtet auf einem Linux-Server einen
  eigenen Dienst ein und zeigt danach Adresse und Code. Beides trägst du einmal unter
  **Einstellungen → Geräte und Sicherung → Eigener Server** ein, die anderen Geräte
  bekommen es zuhause von selbst.

Die Geräte verschlüsseln alles selbst. Auf dem Server liegt nur ein Stand, den er
nicht lesen kann, und nie ein Video. Bild, Ton, Netzwerk und PIN bleiben je Gerät.

<br>

## Hilfe und Logs

Unter **Einstellungen → Updates und Hilfe**:

- **Protokolle ansehen** zeigt, was die App zuletzt gemeldet hat, auf Wunsch nur
  Probleme. Der Text lässt sich kopieren.
- **Logs auf meinen Server** erscheint, sobald ein eigener Server eingetragen ist,
  und ist dann eingeschaltet. Die App hält gedrückte Tasten, Sender, Puffern und
  Fehler fest und schickt sie verschlüsselt dorthin. Zugangsdaten und Getipptes sind
  nie dabei, nach 3 Tagen wird gelöscht. Ausgeschaltet geht nichts an den Server.

<br>

<img src="bilder/film.webp" alt="" width="100%">

<div align="center">

[Alle Versionen](https://github.com/timz1337/TimzTV-Releases/releases)

<sub>Auf Basis von <a href="https://github.com/abdelaziz-mahdy/iptv_player">abdelaziz-mahdy/iptv_player</a></sub>

</div>
