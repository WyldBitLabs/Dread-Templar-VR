# Dread Templar VR

**Kostenlose, inoffizielle OpenXR-Mod für [Dread Templar auf Steam](https://store.steampowered.com/app/1334730/)** · Öffentliche Beta **0.3.4** · [English](README.md)

Mit einer Pistole den Eingang im Blick behalten und mit der anderen in den Seitengang schießen. Jede Pistole folgt ihrem eigenen Controller und hat einen eigenen Abzug, Zielpunkt und eine eigene Schussspur. Du kannst dich beim Zielen frei umsehen und spielst in stereoskopischem 3D.

**[Download für Windows x64](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/download/v0.3.4/DreadTemplarVR-0.3.4-Windows-x64.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/tag/v0.3.4) · [Installation](#installation) · [Steuerung](#steuerung) · [Fehler melden](https://github.com/WyldBitLabs/Dread-Templar-VR/issues)

| Getrenntes Zielen | VR Settings | M10-Schussspur |
|:---:|:---:|:---:|
| [![Zwei 1911 auf unterschiedliche Ziele gerichtet](dual-1911.png)](dual-1911.png) | [![Englisches VR-Menü](vr-settings.png)](vr-settings.png) | [![Schuss mit der linken M10 quer durch den Gang](m10-trail.png)](m10-trail.png) |

*Testaufnahmen aus dem Spiel mit simulierten Controllern. Die Tutorialbilder stammen aus 0.3.3, das englische Menü aus 0.3.4.*

## Installation

Du brauchst die Steam-Version von Dread Templar, Windows x64, eine aktive OpenXR-Laufzeit und zwei VR-Controller. Die Mod wurde für Steam-Build `10486300` mit Direct3D 11 entwickelt.

1. Spiel schließen. In der Steam-Bibliothek mit der rechten Maustaste auf **Dread Templar** klicken und **Verwalten → Lokale Dateien durchsuchen** wählen.
2. Unter [Releases](https://github.com/WyldBitLabs/Dread-Templar-VR/releases/tag/v0.3.4) die Datei `DreadTemplarVR-0.3.4-Windows-x64.zip` herunterladen. Die automatischen *Source code*-Archive enthalten nur diese Projektseite und die Bilder.
3. Im ZIP den Ordner `Spielordner` öffnen und **seinen Inhalt** ins Spielverzeichnis kopieren. Danach liegt `winhttp.dll` neben `DreadTemplar.exe`. Der Loader ist enthalten.
4. Brille und Controller verbinden, das Spiel über Steam starten und geradeaus schauen. Beide Sticks kurz zusammen drücken und loslassen, um die Sicht zu zentrieren.

**BepInEx 5 x64 ist schon installiert?** Sichere deine Plugins. Bei kompatiblem Loader kopierst du nur `BepInEx/plugins/DreadTemplarVR` aus dem Ordner `Spielordner`. Behalte deine bisherigen Einstellungen und andere Plugins.

## Steuerung

| Eingabe | Aktion |
|---|---|
| Linker Stick | In Blickrichtung bewegen. Zum Ducken oder Abtauchen gedrückt halten. |
| Rechter Stick | Seitlich drehen, hoch oder runter die Waffe wechseln. |
| Rechter Trigger | Rechte Pistole abfeuern, mit anderen Waffen angreifen oder im Menü auswählen. |
| Linker Trigger | Linke Pistole abfeuern oder bei anderen Waffen den Modus wechseln. |
| Rechter Griff | Hebel betätigen und Speicherpunkte benutzen. |
| Linker Griff | Pause, zurück oder weiterspielen. |
| A / B | Springen / Dash. Im Menü bestätigen / zurück. |
| X / Y | Nachladen / Zeitlupe. |
| Rechten Stick drücken | Kurz zwischen 1911 und M10 wechseln, sobald beide außerhalb des Tutorials verfügbar sind. Halten zeigt die Monitoransicht. |
| Beide Sticks drücken | Kurz zentrieren. 1,2 Sekunden halten öffnet die VR-Einstellungen. |

**Doppelpistolen.** Halte einen Trigger für Feuer mit dieser Hand. Mit beiden Triggern schießen die Pistolen abwechselnd. Munition und Feuerrate gelten für das Paar.

**Katanas.** Mit dem rechten Controller zielen und mit dem rechten Trigger angreifen. Zum Werfen erst links und dann rechts abdrücken. Das Spiel nutzt seine Schlaganimationen.

## VR Settings

Wähle **VR Settings** unter dem Haupt- oder Pausenmenü oder drücke **F1**. Ziele auf einen Pfeil und drücke den rechten Trigger. Mit dem linken Stick kannst du auch eine Zeile wählen und ihren Wert ändern. Die Mod speichert die Änderungen automatisch.

- **Crosshair** — Form, Farbe und Größe auswählen. **Shape** auf **Off** blendet die Zielpunkte aus. Der Menüzeiger bleibt sichtbar.
- **Hands & Arms** — **Except Shotguns** blendet beide Arme an den Schrotflinten aus. **On** und **Off** gelten für alle Waffen. **Weapon Scale** ändert die Größe von Händen und Waffen.
- **HUD** — Leben, Rüstung und Munition oben oder unten anzeigen. **Off** blendet auch die Hinweise aus.
- **Turning** — Bei **Snap Turn** den Winkel von 5° bis 90° einstellen, bei **Smooth Turn** die Geschwindigkeit von 30°/s bis 360°/s.

## Hinweise zur Beta

Die Spielmenüs erscheinen auf einer virtuellen Leinwand. Im Level wechselt die Ansicht zu Stereo. Die Steuerung ist auf Rechtshänder ausgelegt. Die geschätzte Armhaltung kann je nach Waffe abweichen. Mit Version 0.3.3 wurde in der Brille bis E1M2 gespielt. Das englische Menü der 0.3.4 wurde im Spiel mit simulierten Controllern getestet. Für die gesamte Kampagne und weitere Headsets fehlen noch Erfahrungswerte.

- **Nur ein Bild am Monitor** — Aktive OpenXR-Laufzeit kontrollieren, Brille verbinden und mit **F9** erneut starten.
- **Bild steht auf dem Kopf** — **F2** dreht das Spielmenü um, **F3** beide Augenbilder.
- **Waffe zielt zu hoch oder zu tief** — **F6 / F7** ändern die Neigung. **Umschalt + F5** schaltet die Arme um und lässt die Waffen sichtbar.
- **Deinstallation** — Spiel schließen und `BepInEx/plugins/DreadTemplarVR` aus dem Plugin-Ordner herausnehmen. Gemeinsam verwendete Loaderdateien behalten.

Hilfreich für eine [Fehlermeldung](https://github.com/WyldBitLabs/Dread-Templar-VR/issues) sind Headset, Controller, OpenXR-Laufzeit, Level, Waffe und die Schritte zum Nachstellen. Entferne persönliche Pfade und Namen aus Protokollauszügen.

## Mitwirkende

Dies ist ein unabhängiges Fanprojekt. Das Spiel wird separat benötigt. Danke an [King-EJ](https://github.com/King-EJ/UNITY-VR-MOD-KIT) für das Unity VR Mod Kit, Astien für die OpenXR-Brücke sowie die Teams von [BepInEx](https://github.com/BepInEx/BepInEx) und [HarmonyX](https://github.com/BepInEx/HarmonyX). Die OpenXR-Brücke wird kostenlos unter ihren nichtkommerziellen Bedingungen weitergegeben. Die mitgelieferten Lizenzdateien und Hinweise im Paket belassen.
