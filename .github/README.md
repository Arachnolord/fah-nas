# FAH-NAS – eigenes NAS-Betriebssystem für Mini-PCs

FAH-NAS macht aus einem Mini-PC mit einer internen SSD ein vollwertiges NAS: Freigaben fürs Netz (auch als Time-Machine-
Ziel), Dateimanager im Browser, Schnappschüsse, Nutzer mit Rollen und Zwei-Faktor-Anmeldung, ein App-Katalog für Docker-
Apps, virtuelle Maschinen, Sicherung und Spiegelung auf andere Ziele – alles über eine aufgeräumte Oberfläche im Browser,
auch am Handy. FAH-NAS basiert auf Debian 13.

## ⬇️ Download

**[FAH-NAS-Installer herunterladen (ISO, ca. 0,9 GB)](https://github.com/Arachnolord/fah-nas/releases/latest/download/FAH-NAS-Installer.iso)**

Alle Versionen: [Releases](https://github.com/Arachnolord/fah-nas/releases) · für 64-Bit-PCs (x86-64), Start per UEFI (auch mit Secure Boot) oder BIOS

## So sieht es aus

*Aufgenommen mit erfundenen Beispieldaten (Konto „max“ = Max Mustermann, Nutzer „alex“, „kim“, „sam“, freie Blender-Filme, Demo-Musik).*

**Übersicht** – oben steht, was zu tun ist; darunter laufen CPU je Kern, Arbeitsspeicher, Netz, Temperatur und die Belegung von System- und Datenplatte live mit.

![Übersicht – Handlungsbedarf und Systemwerte live](../docs/screenshots/1-uebersicht.png)

**Dateien** – der Dateimanager im Browser mit Hochladen (auch ganze Ordner), Papierkorb, Ordnerrechten und Listen- oder Kachelansicht.

![Dateimanager](../docs/screenshots/2-dateien.png)

**Wiedergabeliste** – Musik und Videos laufen ab der angeklickten Datei durch den ganzen Ordner, mit Zurück/Weiter und Zähler; „Info“ öffnet sich darüber, ohne die Wiedergabe anzuhalten.

![Wiedergabeliste im Musikordner](../docs/screenshots/7-wiedergabeliste.png)

**Freigaben** – Ordner fürs Netz (SMB, auch als Time-Machine-Ziel) mit Belegung, Speicherort und Lese-/Schreibrechten je Nutzer.

![Freigaben](../docs/screenshots/3-freigaben.png)

**Nutzer** – Konten und Gruppen mit Rollen, Zwei-Faktor-Anmeldung, angemeldeten Geräten und automatischem Abmelden.

![Nutzer, Rollen, 2FA](../docs/screenshots/4-nutzer.png)

**Apps** – der Katalog installiert Docker-Apps per Klick: geprüfte eingebaute Vorlagen, der Unraid-Katalog, eigene Compose-Apps oder eine App als ZIP.

![App-Katalog](../docs/screenshots/5-apps-katalog.png)

**Schnappschüsse** – die Übersicht zeigt je Ziel, auf welcher Partition die Stände liegen und wie viele es sind; „Alle löschen“ wartet, bis btrfs den Platz wirklich freigegeben hat, und meldet die Belegung vorher und nachher.

![Schnappschüsse – Übersicht mit „Alle löschen“](../docs/screenshots/8-schnappschuesse.png)

**Ausnahmen** – jede Sicherung und Spiegelung nimmt Muster wie `node_modules/` oder `*.tmp` aus; was eine neue Ausnahme trifft, wandert im Ziel in den Papierkorb. Auch Geräte, die selbst auf das NAS schieben, holen ihre Ausnahmen von hier; den Zielordner wählt man wie überall per „Ordner wählen“. Laufende Spiegelungen zeigen Tempo und Restzeit, Spiegel auf exFAT- und NTFS-Platten legen Namen mit `? : * |` oder einem Punkt am Ende unter gleich aussehenden Ersatzzeichen ab.

![Ausnahmen eines eingehenden Spiegels bearbeiten](../docs/screenshots/9-spiegelung-ausnahmen.png)

**Festplatte klonen** – eine Platte auf eine größere kopieren, der Mehrplatz geht an eine Partition nach Wahl (z. B. Windows C:); die Vorschau zeigt Quelle und Ziel als Balken, gestartet wird erst nach Eingabe der Seriennummer des Ziels. Auch FAH-NAS selbst zieht so auf eine größere Systemplatte um.

![Festplatte klonen – Vorschau mit Quelle, Ziel und Mehrplatz](../docs/screenshots/10-klonen.png)

**S.M.A.R.T.** – die Plattengesundheit mit allen Prüfwerten; einen bekannten Wert quittiert man mit einem Klick (gewarnt wird erst wieder, wenn er steigt), einzelne Prüfwerte lassen sich wie bei Unraid für alle Platten oder je Platte abschalten.

![S.M.A.R.T. – quittierte USB-Platte mit ihren Prüfwerten und Schaltern „Warnen“](../docs/screenshots/11-smart.png)

**Bildschirm am NAS** – steckt ein Monitor oder Fernseher mit Tastatur und Maus am NAS, zeigt es seine Oberfläche dort im Vollbild, ganz ohne weiteres Gerät. Angemeldet wird wie im Browser mit Konto und Passwort, ohne Monitor läuft nichts davon; die Größe lässt sich für den Fernseher einstellen. Benutzt niemand Maus oder Tastatur, schaltet es den Monitor nach der eingestellten Zeit dunkel (ab Werk 10 Minuten) – ein Tastendruck oder eine Mausbewegung weckt ihn wieder.

![Bildschirm am NAS – Monitor an HDMI erkannt, Anzeige läuft mit 125 %, dunkel nach 10 Minuten ohne Eingabe](../docs/screenshots/12-bildschirm.png)

**Am Handy** – dieselbe Oberfläche, schmal gesetzt, die Bereiche liegen unten als Leiste.

<img src="../docs/screenshots/6-handy.png" alt="FAH-NAS am Handy" width="260">

## Das brauchst du

- Einen 64-Bit-PC (x86-64), am besten einen Mini-PC, mit **einer** internen Platte ab 64 GB (256 GB oder mehr empfohlen).
- 4 GB Arbeitsspeicher (8 GB empfohlen), Netzwerk per Kabel.
- Einen USB-Stick ab 2 GB für den Installer. Internet braucht die Installation nicht.

## Installieren

1. ISO herunterladen und auf einen USB-Stick schreiben, z. B. mit [balenaEtcher](https://etcher.balena.io), Rufus oder
   Ventoy. Vom Stick starten.
2. Der Installer prüft den Stick und fragt nach Platte, Rechnername, Benutzername und Passwort.
   **Achtung: Eine neue Platte wird komplett gelöscht.** Liegt darauf schon ein FAH-NAS, ist „Daten behalten, nur das System
   erneuern“ vorausgewählt. Bei mehreren Platten wählst du selbst aus, geraten wird nie.
3. Die Zusammenfassung zeigt, was passiert. Erst mit **„Installieren“** wird etwas geschrieben, das dauert rund fünf Minuten.
4. Stick abziehen, das Gerät startet neu und richtet sich in zwei bis drei Minuten fertig ein. Danach stehen **Adresse und
   Startcode auf dem Bildschirm**.
5. Adresse im Browser öffnen (z. B. `https://192.168.1.20:8443`), die Zertifikatswarnung bestätigen (selbst
   ausgestellt), Startcode eingeben und den ersten Admin anlegen. Fertig.

## Grafikkarte

Der Installer bringt keine NVIDIA-Treiber mit (das hält die ISO klein). Mit eingebauter NVIDIA-Karte in der Oberfläche
**System → Grafikkarte → „NVIDIA einrichten“** – FAH-NAS lädt Treiber und Container-Toolkit aus dem Internet und richtet
Docker dafür ein (danach einmal neu starten). Intel- und AMD-Grafik brauchen keine zusätzlichen Treiber.
Welche App die Grafikkarte nutzt, stellst du im App-Editor je Dienst ein.

## Was drin ist

- **Freigaben** fürs Netz (SMB), auch als **Time-Machine**-Ziel, mit Papierkorb und Kontingenten
- **Dateimanager** im Browser mit Vorschau für Bilder, Videos, Musik und Dokumente
- **Schnappschüsse** (btrfs) für System und Daten, Rückrollen per Klick
- **Nutzer und Rollen**, Zwei-Faktor-Anmeldung (TOTP), Ordnerrechte
- **App-Katalog** für Docker-Apps, eigene Apps aus einer Compose-Datei, Vorlagen aus dem Unraid-Katalog
- **Virtuelle Maschinen**, **Sicherung und Spiegelung** auf andere NAS, Platten oder Freigaben
- Externe Laufwerke, Energie-Zeitplan, Wake-on-LAN, USV, Benachrichtigungen
- **Bildschirm am NAS**: Monitor, Tastatur und Maus anstecken – die Oberfläche erscheint dort im Vollbild

## Gut zu wissen

- Updates kommen als Release-Archiv und werden mit `fahnas update <archiv>` eingespielt – vorher legt FAH-NAS
  automatisch einen Schnappschuss an, ein Rückweg ist also immer da.
- Persönliche Daten bleiben auf deinem NAS. Die Weltkarte der Übersicht wertet Adressen nur lokal aus.

## Fremdbestandteile

FAH-NAS basiert auf Debian 13, ist aber kein Produkt des Debian-Projekts. Debian ist eine eingetragene Marke der Software in
the Public Interest, Inc. Lizenzen und Fundstellen der Quelltexte: [LIZENZHINWEISE.txt](../iso/payload/LIZENZHINWEISE.txt). Ortsdaten: DB-IP.com Country/City Lite
(CC BY 4.0), Karte: Natural Earth (gemeinfrei) – Einzelheiten in [LICENSE-HINWEIS.md](../LICENSE-HINWEIS.md).

---

© 2026 Fabian Hammer – Alle Rechte vorbehalten. Inoffiziell; nicht verbunden mit dem Debian-Projekt, Unraid oder UGREEN.
