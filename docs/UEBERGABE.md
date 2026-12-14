# Übergabe an die nächste Session: Lenzen-Prototyp (Stand 14.12.2026)

Eine neue Session sieht den bisherigen Gesprächsverlauf nicht. Alles Nötige steht in `AGENTS.md`,
`docs/BAUPLAN.md` und hier. Der Plan entstand in einer Session im Repository `Uboat-Smutje`.

## Ziel dieser Session

Schritt 1 aus `docs/BAUPLAN.md`, Abschnitt 14: **Lenzen-Prototyp ohne Twitch.** Die Mod lädt im Spiel, findet
Pumpe und Zentrale und lenzt auf Tastendruck so, als hätte eine Gruppe von `n` Zuschauern `!lenzen` geschrieben.
Das Ergebnis erscheint im Spiel und im Log.

Twitch, Server-Anbindung, `!mannen`, Ersatzteile und `!pervitin` kommen später. Sie gehören nicht in diese
Session.

## Was für das Lenzen gilt (Nutzer, 14.12.2026)

Vollständig in `docs/BAUPLAN.md`, Abschnitte 1 und 5.

**Wirkung:**
- Ein `!lenzen` bringt so viel, wie die Lenzpumpe in 15 s schafft.
- Die Pumpe pumpt aus der **Zentrale** nach draußen, und nur dort wirkt `!lenzen`.
- Wasser aus anderen Abteilungen fließt im Spiel in die Zentrale. Später kommt `!mannen` dazu.

**Gruppe:**
- Das erste `!lenzen` öffnet ein 5-s-Fenster; alle im Fenster bilden eine Gruppe.
- Bonus `B` = 0 bei n < 3, sonst min(50 %, n × 5 %).
- Menge: `V` = n × 15 s × `Q` × (1 + B), mit `Q` = aktuelle Förderleistung der Pumpe in m³/s.
- Entfernt wird min(`V`, Wasser in der Zentrale), über einige Sekunden verteilt, damit es sichtbar ist.

**Kraft:**
- Jeder Zuschauer hat eine Aktion pro Stunde, gemeinsam mit `!mannen`.
- Wer ohne Wasser lenzt, verschwendet seine Kraft.
- Es gibt keinen Befehl des KaLeu im Chat; er sagt das Lenzen im Stream an.

**Spielstand:** Die Mod speichert nichts im Spielstand.
- Das Wasser wird direkt geändert (`Water`), nicht über Modifikatoren an der Pumpe.
- Die Müdigkeit kommt später in eine eigene Datei.

## Bekannt aus dem Spiel

Version 2026.1 Patch 21, Unity 2021.3.45f2, laut `output_log (previous).txt`.

**Code-Mods:**
- Eine Mod liefert nur C#-Quellen (`Source/*.cs`) und `Manifest.json`. Das Spiel übersetzt sie selbst zu einer
  DLL im `persistentDataPath`, laut Spiel-Log.
- Vorlage für den Aufbau: Workshop-Mod 3768412570 („Type IX Flooding Fix“, nur lesen, CC BY-NC, keinen Code
  übernehmen).
  - Manifest mit `name`, `version`, `description`, `author`, `supportedGameVersions`, `assemblyName`,
    `permissions` und `steamFileId`.
  - Einstieg `IUserMod.OnLoaded()` (`DWS.Common.InjectionFramework`); die Mod-Klasse trägt
    `[NonSerializedInGameState]`.
  - Harmony: `new Harmony("…").PatchAll()`.
  - Szenen-Ereignisse über `SceneEventsListener.OnSceneAwake`; die Spielszene heißt `"Main Scene"`.
- Welche C#-Sprachversion der Compiler des Spiels kann, ist [UNGEKLÄRT]. Am Anfang einfache Syntax nehmen und
  im Log auf Übersetzungsfehler achten.

**Spielklassen** (aus `com.uboat.game.dll` per Reflexion, [geprüft]):

| Klasse | Inhalt |
|---|---|
| `UBOAT.Game.Scene.Items.TrimPump` | `litresPerSecond` (privat, `Parameter`, `.Value`), `litresPerSecondPressureModifier`, `tanks` (`ConnectedTank[]` mit `Tank`, `PerformanceModifier`, `MaxDepth`), `IsWaterLeft` |
| `UBOAT.Game.Scene.Items.Compartment` (erbt von `UBOAT.Game.Scene.Physics.Tank`) | `Water` (double, m³, schreibbar), `Capacity`, `Holes`, Ereignis `WaterAmountChanged` |
| `UBOAT.Game.Scene.Items.PlayerShipInterior` | `Compartments` |
| `UBOAT.Game.Scene.Items.Hatch` | `LeftCompartment`, `RightCompartment`, `Locked` (erst für `!mannen`) |
| `UBOAT.Game.Scene.Items.LeakableEquipment` | `IsLeaking`, `Compartment` (erst für die Einbruchsmeldung) |

**Weitere Hinweise:**
- Die Zentrale heißt vermutlich `Control Room`. Mod 3768412570 führt die Räume über den GameObject-Namen,
  z. B. `"Control Room"`, `"Bow Torpedo Room"`. Das ist [Vermutung] und im Log zu bestätigen.
- Benachrichtigungen im Spiel: Die Mod 3729673507 baut eigene über `UBOAT.Game.UI.Notifications`. Wie genau,
  ist noch nicht gelesen; für den ersten Prototyp genügt das Log.
- Spielobjekte nur im Haupt-Thread anfassen, z. B. im Postfix von `PlayableSubmarine.FixedUpdate`.

## Aufgaben dieser Session

1. **Gerüst:**
   - Mod-Ordner im Repository (Vorschlag: `mod/TwitchCompanion-UBOAT/` mit `Manifest.json` und `Source/`).
   - `permissions`: vorerst `["Reflection", "IO"]`. `Net` kommt erst mit der Server-Anbindung.
   - `supportedGameVersions`: `["2026.1", "2026.1 Patch 21"]`.
   - Version 0.1.0 im Manifest und im CHANGELOG.
2. **Erkunden:**
   - Beim Laden einer Karriere einmal ins Log schreiben: alle Räume (Name, `Water`, `Capacity`).
   - Jede `TrimPump` mit `litresPerSecond.Value` und den Namen ihrer `tanks`.
   - Damit bestätigen, welcher Raum die Zentrale ist und dass die Pumpe aus ihr lenzt.
3. **Lenz-Logik als reine Klasse ohne Spielbezug:** Fenster, Bonus, Menge.
   - Mit Unit-Tests: .NET SDK 8.0.428 ist installiert.
   - Für das Spiel muss die Klasse ohne neue Sprachmittel übersetzbar bleiben.
4. **Testauslöser:**
   - Eine Taste (Vorschlag: F9, Wert in der Einstellungsdatei) simuliert eine Gruppe mit einstellbarem `n`.
   - Ausgabe ins Log: n, Bonus, `Q`, `V`, tatsächlich entfernte m³, Wasser vorher und nachher.
   - Das Abpumpen über einige Sekunden verteilen.
5. **Anzeige im Spiel:** wenn es einfach geht, eine Benachrichtigung des Spiels; sonst vorerst nur das Log.
6. **Spieltest durch den Nutzer:**
   1. Mod-Ordner nach `%USERPROFILE%\AppData\LocalLow\Deep Water Studio\UBOAT\Mods\` kopieren.
   2. Im Launcher aktivieren.
   3. Mit einer Kopie eines Spielstands: laden, Wasser in der Zentrale, Taste drücken, Log prüfen.
   4. Speichern, Mod abschalten, neu laden (Abschnitt 12 im Bauplan).

## Umgebung beim Nutzer

**Repositorys:** `C:\Users\winne\OneDrive\KI-Baustellen\Github\` (dieses Repository, dazu `Uboat-Smutje`,
`Twitch-Companion-JS-server`, `TwitchCompanion_RimWorld`).

**Spiel:** `C:\SteamLibrary\steamapps\common\UBOAT`
- Spiel-DLLs: `UBOAT_Data\Managed\`
- Tabellen: `UBOAT_Data\Data Sheets\*.xlsx`

**Workshop:** `C:\SteamLibrary\steamapps\workshop\content\494840`

**Spieldaten:** `%USERPROFILE%\AppData\LocalLow\Deep Water Studio\UBOAT`
- `Mods\`
- `modlist.txt`: lokale Mods über den Ordnernamen
- `output_log.txt`, `output_log (previous).txt`
- Die Mod „Auto Clearing Cache“ (3735644604) löscht nach dem Beenden die übersetzten Mod-DLLs.

**Werkzeuge:**
- Git ist in PowerShell nicht im PATH. GitHub Desktops Git:
  `%LOCALAPPDATA%\GitHubDesktop\app-3.7.1\resources\app\git\cmd\git.exe`.
- Pushen kann nur der Nutzer, über GitHub Desktop; die Session hat keine Zugangsdaten.
- Python 3.12: `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`.
- Spielklassen untersucht man per PowerShell-Reflexion: `[Reflection.Assembly]::LoadFrom(...)` auf
  `com.uboat.game.dll`, Felder mit `BindingFlags` `Instance, Static, Public, NonPublic, DeclaredOnly`. Ohne
  eigenen `AssemblyResolve`-Handler; mit einem solchen stürzte PowerShell ab (StackOverflow). Nur lesen.

**Mods beim Nutzer:**
- Aktiv sind 21 Workshop-Mods.
- Die Koop-Mod 3815285055 ist nicht aktiv. Gleichzeitiges Spielen mit ihr ist vorerst kein Thema.

## Regeln (Kurzfassung, verbindlich ist `AGENTS.md`)

- Am Server `Twitch-Companion-JS-server` nur lesen. Bedarf wird ein Issue nach der Vorlage „Serveranforderung“,
  erst nach Freigabe des Nutzers. Der erste Bedarf ist die Chat-Funktion `uboat`; nicht in dieser Session.
- Aus Workshop-Mods keinen Code übernehmen, nur Klassen- und Feldnamen nachsehen.
- Ergebnisse trennen: statisch geprüft, Unit-Test, Spieltest des Nutzers, Vermutung.
- Spielordner und Workshop-Ordner nur lesen.
- In `Uboat-Smutje` steht ein Aufräumauftrag (dort `docs/UEBERGABE.md`, „Später“). Er gehört nicht in diese
  Session.

## Startnachricht für die neue Session

> Lies `AGENTS.md`, `docs/BAUPLAN.md` und `docs/UEBERGABE.md`. Wir bauen den Lenzen-Prototyp ohne Twitch
> (Bauplan Abschnitt 14, Schritt 1). Fang mit dem Gerüst der Mod und dem Erkundungs-Log an.
