# Twitch-Chat greift ins Spiel ein (Bauplan, Stand 14.12.2026, nicht begonnen)

Zuschauer beeinflussen per Chat-Befehl das laufende Spiel, z. B. durch gemeinsames Lenzen. Vorbild ist die
RimWorld-Mod (`TwitchCompanion_RimWorld`). Sie spricht schon über den Twitch Companion JS server mit dem Chat.

**Herkunft:** Der Bauplan entstand am 14.12.2026 in einer Session im Repository `Uboat-Smutje`
und ist hierher umgezogen; dort wurde er nie committet. Die Mod entsteht in diesem Repository (Entscheidung des Nutzers).

**Kennzeichnung:**
- [geprüft]: im Code gelesen (Spiel-DLL per Reflexion, Workshop-Mods, Server-Specs)
- [Nutzer]: Angabe oder Entscheidung des Nutzers
- [Vermutung]: abgeleitet, nicht geprüft
- [UNGEKLÄRT]: offen

Im Spiel ist noch nichts getestet.

## 1. Festgelegt

### Lenzen [Nutzer, 14.12.2026]

**Meldung bei Wassereinbruch:** Erkennt die Mod einen Wassereinbruch, schreibt der Bot `derBdu` in den Chat:
„Wassereinbruch! Auf Befehl des KaLeu per !lenzen im chat gemeinsam gegenlenzen!“

**Kein eigener Befehl im Chat.**
- Der KaLeu sagt das Lenzen im Stream an.
- Die Zuschauer können jederzeit `!lenzen`, ob es gerade sinnvoll ist oder nicht.
- Wer ohne Wasser im Boot lenzt, verschwendet seine Kraft.

**Müdigkeit:** Jeder Zuschauer kann einmal pro Stunde `!lenzen`. Danach ist er 60 Minuten „müde“.

**Wirkung:**
- Ein `!lenzen` bringt so viel, wie die Lenzpumpe in 15 Sekunden schafft.
- Die Pumpe pumpt aus der Mittelsektion (Zentrale) nach draußen [Nutzer].
- Wasser aus den anderen Abteilungen fließt im Spiel in die Zentrale oder wird dorthin getragen [Nutzer].
  `!lenzen` wirkt deshalb nur in der Zentrale.

**Koordinationsbonus:**
- Wer innerhalb von 5 Sekunden zusammen lenzt, bekommt 5 % je Person, ab 3 Personen, höchstens 50 %.
- Damit gilt: 3 → +15 %, 6 → +30 %, ab 10 → +50 %.
- Beispiel: 10 Leute = 10 × 15 s × 1,5 = 225 s Pumpleistung.

**Anzeige:** Das Ergebnis erscheint im Spiel.

**Werte:** Sie werden später noch abgestimmt.

### Mannen [Nutzer, 14.12.2026]
- Zweiter Befehl **`!mannen`**: Zuschauer tragen Wasser aus den anderen Abteilungen in die Zentrale, wo
  `!lenzen` es hinauspumpt.
- Das Tragen dauert eine Weile, wie das Lenzen, und verbraucht ebenfalls Kraft.
- Aus **versiegelten Abteilungen** darf kein Wasser entfernt werden.
- Einzelheiten: Abschnitt 6.

### Weitere Funktionen
- **Ersatzteile herstellen**, ähnlich wie das Lenzen.
- **`!pervitin`:** Zuschauer schenken ihrem verknüpften Matrosen **Kaffee**.
  - Im Spiel ist nur das Bild des Kaffees durch Pervitin ersetzt (Mod Uboat-Smutje, eigenes Repository).
  - Bezahlt wird später mit Kanalpunkten.
  - Kanalpunkte kommen erst später und werden eine Funktion des Servers [Nutzer].

### Verworfen [Nutzer, 14.12.2026]
- **`!lenzbefehl` im Chat:** Der KaLeu sagt es im Stream an; gelenzt wird jederzeit.
- **Patenschaft** (Bot meldet Ereignisse des eigenen Matrosen): Das leistet schon die Stream-Kartei.
- **Torpedo-Wette:** Der Nutzer macht sie von Hand und will das so lassen.
- **Schleichfahrt** (Chat soll schweigen): Ziel ist mehr Beteiligung, nicht weniger.

## 2. Was es schon gibt

| Baustein | Stand | Quelle |
|---|---|---|
| Chat-Befehle empfangen | `GET /api/chat/stream` (Server-Sent Events), Anmeldung mit `client` und `commands` | Server, `docs/specs/chat-bruecke.md` [geprüft] |
| In den Chat schreiben | `POST /api/chat/send {feature, message}`; `feature` aus fester Liste (bisher `rimworld`, `coinflip`), legt Absender und Log-Präfix fest | ebenda; `modules/chat-bridge/index.js` [geprüft] |
| Zuschauer → Matrose | `uboat_crew_map.json` (Login → Name im Spiel), gepflegt mit `uboat map` | Server, `modules/uboat/AGENTS.md` [geprüft] |
| Zuschauer mit `!privat` | kommen mit `private: true` an; dürfen nicht verknüpft werden | Server [geprüft] |
| Stream-Kartei | öffentliche Website; RimWorld-Mod liefert über `POST /api/kartei/rimworld` (höchstens alle 10 min, nur bei Änderung) | Server, `docs/specs/stream-kartei.md` [geprüft] |
| C#-Code-Mods in UBOAT | `Source/*.cs` im Mod, Einstieg `IUserMod.OnLoaded()`, Harmony; Rechte im Manifest | Workshop-Mods 3768412570, 3815285055 [geprüft] |
| Netzwerk aus einer Mod | Recht `"Net"`, UDP auf `127.0.0.1` | Koop-Mod 3815285055 [geprüft] |
| Verbindung zum Server in C# | `ServerLink`, `SseParser`, `Json`, `ServerEvents`: zusammen etwa 900 Zeilen, nur `System.*`, nichts aus RICS oder RimWorld | RimWorld-Mod, `Source/TwitchCompanion/Core/` [geprüft] |

Grundsatz des Servers (ADR 0025): Spiellogik gehört in den Verbraucher, nicht in den Server. Zählen, Müdigkeit und
Bonus macht also die UBOAT-Mod.

## 3. Was das Spiel bietet

Gelesen aus `UBOAT_Data\Managed\com.uboat.game.dll` (installierte Version) per Reflexion, dazu der Code von
Workshop-Mods. Kein Code übernommen.

| Was | Wo im Spiel | Nutzen | Stand |
|---|---|---|---|
| Wasser in einem Raum | `Compartment` (erbt von `Tank`): `Water` (double, m³, schreibbar), `Capacity`, `Holes`, Ereignis `WaterAmountChanged` | Wasser abpumpen, Einbruch erkennen | [geprüft] |
| Lenzpumpe | `UBOAT.Game.Scene.Items.TrimPump`: `litresPerSecond` (Parameter), `litresPerSecondPressureModifier` (Abzug nach Tiefe), `tanks` (`ConnectedTank[]`), `IsWaterLeft` | Leistung für „15 s Pumpe“ | [geprüft] |
| Woraus die Pumpe lenzt | aus der Zentrale nach draußen | Lenzen wirkt in der Zentrale | [Nutzer]; im Code: welcher Eintrag in `tanks` die Zentrale ist [UNGEKLÄRT] |
| Luken zwischen Abteilungen | `UBOAT.Game.Scene.Items.Hatch`: `LeftCompartment`, `RightCompartment`, `Locked` (schreibbar), `Openess`, `CanBeOpened`, `IsExteriorHatch`, Ereignis `LockStateChange` | erreichbare Abteilungen für `!mannen` | [geprüft] |
| Abteilung räumen | `Compartment.Evacuation`, `HatchesToCloseDuringEvacuation`, `NeighbouringCompartments` | versiegelte Abteilungen erkennen | [geprüft]; „versiegelt“ = kein Weg über unverriegelte Luken [Nutzer] |
| Leck an Geräten | `LeakableEquipment`: `IsLeaking`, `LeakIntensity` (Parameter), `StartLeak()`/`StopLeak()`, `Compartment` | Einbruch erkennen | [geprüft] |
| Leck-Meldung des Spiels | `UI.Notifications.LeakNotification` reagiert auf den Status `Leaking` eines Geräts | gleiche Erkennung wie das Spiel | [geprüft] |
| Leistungswerte | `Parameter` mit benannten Modifikatoren (`AddScaleModifier`/`RemoveScaleModifiers(name)`) | Werte zeitweise ändern | [geprüft]; ob Modifikatoren mitgespeichert werden: [UNGEKLÄRT] |
| Müdigkeit | `PlayableCharacter.energy` (Feld), Fähigkeit `Characters.Skills.Fatigue` | Kaffee | [geprüft] laut Koop-Mod `MpFatigue.cs` |
| Kaffee | `Coffee` in `Entities.xlsx` und `Crew.xlsx` | Wirkung für `!pervitin` | Eintrag [geprüft]; genaue Wirkung [UNGEKLÄRT] |
| Ersatzteile | Ingenieur stellt in der Werkstatt (Hecktorpedoraum) aus Altmetall Ersatzteile her, 2:1 | Chat hilft bei der Arbeit | [geprüft] laut `Locales.xlsx`; Code-Einstieg [UNGEKLÄRT] |
| Meldungen im Spiel | eigene Benachrichtigungen über das System des Spiels (`UI.Notifications`) | Ergebnis anzeigen | [geprüft] bei Mod 3729673507 (`TrimNotification.cs`) |
| Speichern und Laden | `SavesManager.SavingStarted/Saved/Loaded` über `InjectionFramework` | Zustand vor dem Speichern bereinigen | [geprüft] bei Mod 3768412570 |

## 4. Aufbau

```
Twitch-Chat ──EventSub──> JS-Server ──/api/chat/stream (SSE)──> UBOAT-Mod (C#, im Spiel)
                         ^                                          │
                         └──── /api/chat/send (Bot derBdu) <────────┘
```

- **Eigene Mod** im Repository `TwitchCompanion_UBOAT`, `client` = `uboat`.
- **Rechte im Manifest:** `["Reflection", "IO", "Net"]`.
  - `Net` für die Verbindung zum Server
  - `IO` für die Müdigkeitsliste
  - `Reflection` für Harmony und private Felder
- **Verbindung:** wie bei der RimWorld-Mod.
  - Ein Hintergrund-Thread liest den SSE-Strom, ein zweiter sendet.
  - Befehle wandern über eine Warteschlange in den Haupt-Thread des Spiels.
  - Spielobjekte werden nur im Haupt-Thread angefasst, z. B. per Harmony-Postfix auf
    `PlayableSubmarine.FixedUpdate` wie bei Mod 3768412570.
- **Server nicht erreichbar:** Die Mod läuft weiter, versucht es alle paar Sekunden erneut und meldet das
  einmal im Spiel-Log.
- **Koop-Mod 3815285055 aktiv:** Nur der Host bzw. das Einzelspiel greift ein. Die Koop-Mod gleicht
  Wasserstände vom Host auf die Mitspieler ab [Vermutung].

### Nötig am Server

Am Server wird von hier aus **nichts geändert**. Jeder Punkt wird dort ein Issue nach der Vorlage
„Serveranforderung“ (Nutzer, 14.12.2026; Regel aus `docs/VERBRAUCHER.md` des Servers). Umgesetzt wird er im
Server-Repository.

1. **Senden (erste Fassung, vom Nutzer gebilligt, 14.12.2026):**
   - Der Server chattet schon. Eine fremde Mod darf aber nur mit einer `feature` aus seiner festen Liste über
     ihn schreiben. Die Liste legt Absender und Log-Präfix fest.
   - Nötig ist ein Eintrag `uboat` in `CHAT_BRIDGE_FEATURES` (`modules/chat-bridge/index.js`) mit Absender Bot,
     eine Zeile wie bei `rimworld`.
   - Für das **Empfangen** braucht der Server nichts Neues: Die Mod meldet sich mit
     `commands=!lenzen,!mannen` am Strom an.
2. **Später:** Einlösungen von Kanalpunkte-Belohnungen an Verbraucher weiterreichen, als Server-Funktion
   [Nutzer].
   - EventSub `channel.channel_points_custom_reward_redemption.add`, Scope `channel:read:redemptions`.
   - Zum Erstatten zusätzlich `channel:manage:redemptions`; nur für Belohnungen, die dieselbe App angelegt hat.
3. **Später:** Zuordnung Zuschauer → Matrose für die Mod lesbar machen, z. B. als Feld im Einlöse-Ereignis.
4. **Später:** Lagebild für die Stream-Kartei, siehe Abschnitt 9.

## 5. Lenzen im Detail

### Ablauf
1. **Wassereinbruch erkennen**, jede Sekunde:
   - ein Gerät hat neu `IsLeaking`, oder
   - ein Raum mit `Holes` bekommt mehr `Water`.

   Höchstens eine Chat-Meldung je Vorfall, dann 5 min Ruhe (Wert zum Abstimmen).
2. **Gruppen bilden:**
   - Das erste `!lenzen` eines nicht müden Zuschauers öffnet ein Fenster von 5 Sekunden.
   - Jedes weitere `!lenzen` im Fenster zählt zur selben Gruppe.
   - Nach dem Fenster wird die Gruppe angewendet. Das nächste `!lenzen` öffnet ein neues Fenster.
3. **Müde:** Jeder gezählte Zuschauer ist sofort 60 Minuten müde, auch wenn nichts zu lenzen war.
4. **Anwenden:** siehe Rechnung.
5. **Melden** je Gruppe:
   - im Spiel als Benachrichtigung
   - im Chat über den Bot, z. B. „10 Matrosen lenzen gemeinsam: 10 × 15 s + 50 % Koordination = 225 s
     Pumpleistung, 2,3 m³ aus der Zentrale.“
   - Ohne Wasser z. B.: „3 Matrosen pumpen ins Leere. Die Bilge ist trocken; die drei sind jetzt müde.“

### Rechnung
- `n` = Zuschauer in der Gruppe (nur nicht müde, jeder einmal)
- Bonus `B` = 0 bei n < 3, sonst min(50 %, n × 5 %)
- `Q` = aktuelle Förderleistung der Pumpe (`litresPerSecond`, mit Tiefenabzug) in m³/s
- Volumen `V` = n × 15 s × Q × (1 + B)
- Entfernt wird min(`V`, Wasser in der Zentrale), über einige Sekunden verteilt, damit es sichtbar ist.
- Den Wert von `litresPerSecond` schreibt die Mod beim ersten Start ins Log. Er ist noch nicht ausgelesen.

### Warum Wasser direkt und nicht die Pumpe beschleunigen
- Direkt abpumpen ändert nur `Water`, einen normalen Spielwert. Es bleibt kein Zustand der Mod im Spielstand.
- Ein Modifikator auf der Pumpe wirkt nur, solange sie läuft. Außerdem müsste er vor jedem Speichern entfernt
  werden, falls `Parameter` Modifikatoren mitspeichert [UNGEKLÄRT].

### Müdigkeit und Antworten
- Die Müdigkeit liegt in einer eigenen Datei der Mod (`Application.persistentDataPath`), nicht im Spielstand.
  Gespeichert wird je `userId` die Ablaufzeit. Ein Neustart des Spiels hilft also nicht.
- Müde Zuschauer werden nicht einzeln beantwortet, sonst flutet der Bot den Chat. Höchstens ein Sammelsatz in
  der Gruppenmeldung, z. B. „2 weitere sind noch zu müde“.
- Zuschauer mit `!privat` nehmen nicht teil, und ihre Namen erscheinen nirgends im Spiel. Das ist dieselbe
  Regel wie in der RimWorld-Mod (dort `AGENTS.md`, Abschnitt Lizenz). Ein früherer Entwurf ließ sie mitlenzen
  und nur zählen; das war ein Versehen von Claude.

### Einstellbar (Datei der Mod)
| Wert | Vorgabe |
|---|---|
| Sekunden je `!lenzen` | 15 |
| Müdigkeit in Minuten | 60 |
| Fenster in Sekunden | 5 |
| Bonus je Person | 5 % |
| Bonus ab Person | 3 |
| Bonus höchstens | 50 % |
| Ruhe zwischen Einbruchsmeldungen | 5 min |

### Offene Fragen zum Lenzen
- **Andere Abteilungen:** geklärt. `!lenzen` wirkt nur in der Zentrale; Wasser aus anderen Abteilungen bringt
  `!mannen` dorthin (Abschnitt 6).
- **Pumpe ausgefallen:** Wirkt das Lenzen auch ohne Strom oder bei kaputter Pumpe („Handlenzpumpe“)?
  Vorschlag: ja, mit der Grundleistung der Pumpe.
- **Zeitraffer:** Wird `!lenzen` dabei angenommen? Vorschlag: ja, das Volumen bleibt gleich.

## 6. Mannen: Wasser in die Zentrale tragen (Entwurf)

### Festgelegt [Nutzer, 14.12.2026]
- `!mannen` bringt Wasser aus anderen Abteilungen in die Zentrale.
- Es dauert eine Weile und verbraucht Kraft.
- Aus versiegelten Abteilungen wird nichts entnommen.
- **Versiegelt** heißt: Von der Zentrale aus führt kein Weg über unverriegelte Luken dorthin. So behandelt es
  auch das Spiel.
- **Gemeinsame Kraft:** `!lenzen` und `!mannen` verbrauchen dieselbe Kraft. Jeder Zuschauer hat eine Aktion pro
  Stunde, egal welche.

### Vorschlag (von Claude, noch nicht gebilligt)
**Ablauf und Bonus:** wie beim Lenzen. Jederzeit möglich, 5-Sekunden-Fenster, Koordinationsbonus 5 % je
Person ab 3, höchstens 50 %.

**Menge je Gruppe:** `V` = n × 15 s × `Q` × (1 + B). `Q` ist die Förderleistung der Pumpe, wie beim Lenzen.
- Zwei Zuschauer, die mannen und lenzen, bekommen damit dieselbe Menge Wasser aus dem Boot.
- Eigener Wert „Sekunden je `!mannen`“ zum Abstimmen.

**Dauer:**
- Das Wasser wandert nicht sofort, sondern über eine Tragezeit, z. B. 30 Sekunden je Gruppe (einstellbar).
- In dieser Zeit sinkt der Stand in der Herkunftsabteilung, und der in der Zentrale steigt.

**Woher, in dieser Reihenfolge:**
1. Nur Abteilungen, die von der Zentrale aus erreichbar sind.
2. Die Abteilung mit dem meisten Wasser zuerst.
3. Nie unter 0.

**Erreichbar:**
- Es gibt einen Weg von der Zentrale aus über Luken (`Hatch`), die nicht verriegelt sind (`Locked` = false).
- Die Luken auf dem Weg sind keine Außenluken.
- Die Abteilung wird nicht geräumt (`Evacuation` = false).
- Diese Regel deckt sich mit dem Spiel [Nutzer, 14.12.2026].
- Ob eine geräumte Abteilung (`Evacuation`) immer auch verriegelte Luken hat: im Code zu prüfen. Bis dahin gilt
  sie zusätzlich als gesperrt.

**Zentrale:** Sie füllt sich nicht über einen Grenzwert, z. B. 50 % ihrer `Capacity` (einstellbar). Was nicht
mehr hineinpasst, bleibt in der Herkunftsabteilung.

**Kraft:** Wer gemannt hat, ist 60 Minuten müde und kann weder mannen noch lenzen (entschieden, siehe oben).

**Melden** je Gruppe, im Spiel und im Chat, z. B.: „6 Matrosen mannen 1,4 m³ aus dem Bugtorpedoraum in die
Zentrale. Jetzt lenzen!“

**Aus einer versiegelten Abteilung:** Nichts passiert, und die Gruppe ist trotzdem müde. Wie beim Lenzen ohne
Wasser verschwendet sie ihre Kraft. In der Chat-Meldung steht der Grund.

**Offen:**
- Wie lang ist die Tragezeit?
- Darf das Mannen die Zentrale über den Grenzwert füllen?

## 7. Ersatzteile herstellen (Entwurf)

- **Im Spiel:** Ein Ingenieur stellt in der Werkstatt aus Altmetall Ersatzteile her, 2 Altmetall → 1 Teil
  [geprüft, Text im Spiel].
- **Vorschlag:**
  - Der Chat liefert Arbeit, kein Material.
  - Befehl z. B. `!werkstatt`, Ablauf wie beim Lenzen: jederzeit, Fenster, Bonus, eigene Müdigkeit.
  - Jeder Beitrag zählt wie X Sekunden Arbeit in der Werkstatt.
  - Ohne Altmetall entsteht nichts.
- **[UNGEKLÄRT]:**
  - Klasse und Feld der Werkstatt im Spielcode. Nächster Schritt: `Entities.xlsx`, Eintrag `Workshop`, und die
    Spiel-DLL ansehen.
  - Ob sich der Fortschritt einer laufenden Herstellung erhöhen lässt.
  - Sonst direkt im Lager: Altmetall −2, Ersatzteile +1.

## 8. `!pervitin` = Kaffee für den eigenen Matrosen (Entwurf, später)

- **Auslöser:** später eine Kanalpunkte-Belohnung über den Server (Abschnitt 4, Punkte 2 und 3).
- **Ziel:** der verknüpfte Matrose aus `uboat_crew_map.json`.
  - Ohne Verknüpfung, tot oder nicht an Bord: Kanalpunkte zurück und Hinweis im Chat.
- **Wirkung:** wie Kaffee im Spiel für genau diesen Matrosen. Welche Wirkung Kaffee hat, ist [UNGEKLÄRT];
  vermutlich weniger Müdigkeit (`energy`).
- **[UNGEKLÄRT]:**
  - Wird dafür Kaffee aus dem Vorrat der Kombüse verbraucht?
  - Wie oft je Matrose? Vorschlag: höchstens einmal pro Spieltag.
- **Meldung:** im Spiel und im Chat, z. B. „Matrose X bekommt von Y eine Tasse Kaffee.“

## 9. Lagebild in der Stream-Kartei (Idee des Nutzers, später)

- **Inhalt:** Tiefe, Wasser je Abteilung, Lecks und Kartenposition des Boots.
- **Weg:** Die Mod liefert die Daten an den Server, wie die RimWorld-Mod über `POST /api/kartei/rimworld`;
  der Server veröffentlicht sie in der Kartei.
- **Dafür nötig:**
  - ein eigener Endpunkt und eine Erweiterung des Datenvertrags in `docs/specs/stream-kartei.md`
  - eine Erweiterung der Website `StreamKartei`
- **Zu beachten:** Die Kartei ist öffentlich und wird höchstens alle 10 Minuten veröffentlicht
  (RimWorld-Regel). Sie zeigt also eine Lage mit Verzögerung, kein Live-Bild. Für ein Live-Bild im Stream
  bräuchte es ein OBS-Widget.

## 10. Kombüsenwunsch (Idee des Nutzers, gehört zu Smutje Phase 2)

- Der Chat stimmt über das nächste Gericht ab.
- Die Gerichte haben eigene Wirkungen und lassen sich nur aus Zutaten kochen, die in der Kombüse vorrätig sind.
- Dafür braucht es eine längere Liste mit Gerichten, Zutaten und Wirkungen. Stand und offene Fragen stehen im
  Repository `Uboat-Smutje`, `docs/PHASE2.md`.
- Ob die Gerichte in der Smutje-Mod oder hier entstehen, ist offen. Die Abstimmung im Chat gehört hierher.

## 11. Weitere Ideen (noch nicht bewertet)

| Idee | Eingriff | Was dazu nötig ist |
|---|---|---|
| **Feldpost:** `!feldpost <Text>` (Kanalpunkte) erscheint im Spiel als Brief an den eigenen Matrosen | keiner oder sehr klein (Stimmung) | Meldung im Spiel; Moderation über AutoMod/Kanalpunkte |
| **Ausguck:** Bei einer Sichtung nennt der Bot einen zufälligen anwesenden Zuschauer als Ausguck („Ausguck X meldet Rauchfahne!“) | keiner | Erkennung im Spiel über die Benachrichtigungen des Spiels zu Kontakten |
| **Lied an Bord:** Singen 5 Zuschauer kurz nacheinander `!lied`, steigt die Stimmung leicht, einmal pro Stunde | klein | Wert für Stimmung im Spielcode [UNGEKLÄRT] |

## 12. Spielstände

**Ist die Mod mit Spielständen verträglich?** Nach dem Aufbau ja.
- Die Mod legt keine eigenen Objekte im Spielstand an. Mod-Klassen tragen `[NonSerializedInGameState]` wie bei
  den anderen Code-Mods [geprüft].
- Sie ändert nur normale Spielwerte (`Water`, später `energy`).
- Ihre eigenen Daten (Müdigkeit) liegen in einer eigenen Datei.

**Vorhandener Spielstand mit der Mod:** Er sollte ohne Umwandeln laden; Konvertieren ist nicht nötig
[Vermutung, zu testen].

**Mit der Mod gespeichert, ohne sie laden:** Das sollte gehen [Vermutung].
- Das Spiel schreibt die aktiven Mods in den Kopf des Spielstands (`ModIds`, `ModNames`) [geprüft, Parser des
  Servers].
- Ob es beim Laden ohne die Mod warnt oder ablehnt: [UNGEKLÄRT].

**Test vor dem ersten Stream** (mit einer Kopie des Spielstands):
1. Mit Mod laden.
2. Lenzen auslösen.
3. Speichern.
4. Mod im Launcher abschalten.
5. Erneut laden.

## 13. Lizenz und Verbindungsschicht

**Entschieden (Nutzer, 14.12.2026):**
- `TwitchCompanion_UBOAT` steht unter MIT, der Standardlizenz des Nutzers.
- Die Verbindungsdateien der RimWorld-Mod werden übernommen, ohne dass deren AGPL mitkommt. Grundlage ist die
  Einschätzung unten.


**Verbindungsschicht:** Die Dateien aus der RimWorld-Mod (`ServerLink`, `SseParser`, `Json`, `ServerEvents`)
nutzen nur `System.*` und enthalten nichts aus RICS [geprüft]. Laut `docs/LIZENZ.md` dort sind sie im Auftrag
des Nutzers geschrieben. Als Rechteinhaber darf der Nutzer sie im neuen Repository auch unter einer anderen
Lizenz verwenden. Das ist eine Einschätzung, keine Rechtsberatung.

## 14. Reihenfolge

1. **Prototyp ohne Twitch:**
   - Die Mod lädt, liest die Pumpe aus und schreibt `litresPerSecond` und ihre `tanks` ins Log.
   - Eine Taste löst eine Gruppe mit festem `n` aus; das Ergebnis erscheint im Spiel.
   - Spielstand-Test (Abschnitt 12).
2. **Issue am Server** für den Eintrag `uboat` in `CHAT_BRIDGE_FEATURES`. Nach der Umsetzung dort hängt sich die
   Mod an die Chat-Brücke, und `!lenzen` läuft live mit Bot-Meldungen.
3. **Ausbau:** Einbruchsmeldung über den Bot, Müdigkeit mit Datei, Einstellungen.
4. **`!mannen`** mit Prüfung der Luken.
5. **Ersatzteile**, nach Klärung der Werkstatt im Code.
6. **Später:** Kanalpunkte und `!pervitin`, Lagebild in der Kartei; jeweils mit Issue am Server.

## Quellen

- **Spiel** (nur gelesen):
  - `C:\SteamLibrary\steamapps\common\UBOAT\UBOAT_Data\Managed\com.uboat.game.dll` (Typen und Felder per
    Reflexion)
  - `UBOAT_Data\Data Sheets\*.xlsx`
- **Workshop-Mods** (nur gelesen, kein Code übernommen; Lizenz in den Quelldateien):
  - 3768412570 „Type IX Flooding Fix“, CC BY-NC 4.0
  - 3815285055 „Uboats: Coop Multiplayer“, CC BY-NC-SA 4.0
  - 3729673507, 3363327068
- **Server `Twitch-Companion-JS-server`:**
  - `docs/specs/chat-bruecke.md`, `docs/specs/stream-kartei.md`
  - `docs/adr/0025-chat-bruecke-fuer-lokale-verbraucher.md`, `docs/VERBRAUCHER.md`
  - `modules/chat-bridge/index.js`, `modules/uboat/AGENTS.md`, `lib/uboat-save.js`
- **RimWorld-Mod `TwitchCompanion_RimWorld`:** `Source/TwitchCompanion/Core/`, `docs/LIZENZ.md`
