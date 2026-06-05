# Märchen-Narben — MVP Design

> Arbeitstitel. 3D High-Fantasy Rogue-*lite* für PC (Steam), Solo-Entwicklung in Godot.
> Stand: 2026-06-05

## 1. Vision & Pfeiler

Ein märchenhaft-verspieltes 3D-Rogue-*lite* (Stimmung: Hollow Knight / Ori — nicht düster).

**Ein** tragender Hook: **Gescheiterte Runs werden zu spielbaren Märchen-Narben.**
Die Welt ist halb-persistent und wiedererkennbar. Tod ist keine Belohnung, sondern eine
offene Wette, die nur durch Rückkehr und Überleben eingelöst wird.

Bewusste Abgrenzung (Anti-Vorlagen): nicht story-linear wie Hades, kein klassisches
Action-Rogue-Like wie Dead Cells, kein Kartensystem wie Slay the Spire, kein
Shooter-Feeling wie Risk of Rain 2.

## 2. Core Loop

1. Run starten am **Startschrein** der Anker-Welt.
2. Erkunden / kämpfen — dabei **Essenz** (Run-Belohnung) sammeln.
3. **Heimkehr-Verb (Sicherung):** Lebend zum Startschrein zurückkehren und die gesammelte
   Essenz **sichern**. Nur gesicherte Essenz zählt als Fortschritt — Tod unterwegs = Essenz verloren.
4. Bei Tod: Death-Tag × Ort → eine **Narbe** entsteht am Anker-Ort. Kein Fortschritt.
5. Nächster Run: Narbe ist sichtbar und verändert den Ort mechanisch. Optional: sie *lösen*
   (Quelle reinigen / bergen / bezwingen).
6. Lösen = Belohnung + Narbe verschwindet. Scheitern/Ignorieren = Narbe bleibt, **Unruhe** steigt.
7. **Heimkehr + Essenz sichern** und **Narben lösen** = einzige sichere Progression.
   Sterben allein gibt nie Fortschritt.

## 3. Das Narben-System (Herz)

Death-Ursache × Ort = Narben-Typ. Das ist gleichzeitig der Hook und die "kleine, fokussierte
Kombinatorik" — ein System, das zwei Konzeptpfeiler bedient.

- **Death-Tags (MVP):** Glut, Flut, Fall, Fluch, Bestie.
- **Anker-Orte (MVP):** 5–6 benannte Orte (z. B. Steg, Lichtung, Turm, Hain, Brücke).
- **Tabelle Tag × Ort = Narbe.** Nicht alle Kombinationen müssen existieren — MVP zielt auf
  ~8–10 handsignierte, lesbare Narben (nicht alle 30).
- Jede Narbe trägt **eine Bedrohung + eine Belohnung** beim Lösen.
  Beispiel — *Aschelichtung* (Glut × Lichtung): Boden entzündet sich → geborgene Glut = seltene Ressource.
- **"Narbe lösen"** = zum Anker-Ort zurückkehren und dort eine konkrete Quelle **reinigen,
  bergen oder bezwingen**. Erfolg: Belohnung + Narbe weg. Scheitern: Narbe bleibt/verstärkt sich.
- **Lebensdauer:** Normale Narben heilen nach N Runs von selbst. Besondere Tode
  (Boss / markante Orte) heilen *nicht* — nur aktiv lösbar.

### 3.1 MVP-Narben-Matrix (erste konkrete Tabelle)

Tags: Glut, Flut, Fall, Fluch, Bestie · Orte: Steg, Lichtung, Turm, Hain, Brücke.
10 handsignierte Narben für den ersten Prototyp — jede mit eigenem kleinen Spielproblem,
nicht nur einem Modifier.

| Tag × Ort | Name | Bedrohung | Lösungsziel | Belohnung |
|---|---|---|---|---|
| Glut × Lichtung | Aschelichtung | Boden entzündet sich periodisch in Wellen | Brennenden Wurzelstock löschen | Seltene **Glut**-Ressource |
| Flut × Steg | Flutgang | Steg überflutet, neue Wassergegner | Schleusenstein bergen, Wasser ablassen | Neue Abkürzung freigeschaltet |
| Fall × Turm | Bruchturm | Plattformen bröckeln, Absturzgefahr | Zerborstene Glocke oben bergen | Höhen-Loot / Aussichts-Segen |
| Fluch × Hain | Flüsterhain | Verdorbener Hain-Hüter greift an | Hüter bezwingen / reinigen | Ein-Run-Segen des Hüters |
| Bestie × Brücke | Bestienbrücke | Revier-Bestie blockiert den Übergang | Bestie bezwingen | Dauerhafter Durchgang + Trophäe |
| Glut × Turm | Schwelturm | Rauch verschleiert Sicht, Feuerfallen | Feuerherd löschen | Glut + klare Sicht |
| Flut × Hain | Sumpfhain | Boden wird Morast, giftige Sporen | Verstopften Brunnen reinigen | Heilkraut-Ressource |
| Fall × Brücke | Sturzbrücke | Brücke teils eingestürzt, Lücken | Seilwinde bergen, Brücke richten | Sichere Abkürzung |
| Fluch × Steg | Bann-Steg | Irrlichter locken in die Tiefe | Bannlaterne bergen | Fluch-Schutz-Charm |
| Bestie × Lichtung | Nestlichtung | Bestien-Nest spawnt nachrückende Brut | Nest zerstören | Brut-Material |

### 3.2 Death-Tag-Priorität (deterministisch)

Wenn mehrere Schadensquellen am Tod beteiligt sind, gilt eine feste, dem Spieler erklärbare Regel:

1. **Finale direkte Todesquelle gewinnt.** Was den letzten, tödlichen Treffer setzt, bestimmt den Tag.
2. **Umwelt-Tod überschreibt Statusschaden.** Beispiel: Stößt ein Feuergegner mich in den Abgrund,
   ist der Tag **Fall**, nicht Glut — der Sturz hat getötet, nicht das Feuer.
3. Statuseffekte (z. B. Brand-Tick) zählen nur, wenn sie *selbst* den letzten Schaden verursachen.

Wichtig ist nicht die "richtige" Wahl, sondern dass die Regel **deterministisch und nachvollziehbar**
ist. Der Death-Screen kommuniziert sie offen (siehe Risiko-Register).

## 4. Welt-Architektur

- Handgebaute Topologie aus festen **Anker-Orten**, verbunden durch Pfade.
- **Prozedural nur die Füllung:** Gegner-Platzierung, kleine Layout-Varianten, Loot.
  Die *Orte selbst* sind stabil und wiedererkennbar.
- Bewusste Genre-Verschiebung: Rogue-*lite* mit Metroidvania-artiger fester Welt,
  nicht voll-prozedural. Begründung: Narben funktionieren emotional nur, wenn der Ort
  Bedeutung hat und wiedererkennbar ist.

## 5. Kampf (minimal, MVP)

- Simpel: Nahkampf + Ausweichen. **Bewusst kein USP** — der USP ist die Narbe, nicht der Kampf.
- **Harte Anforderung:** Jeder Schaden trägt einen Death-Tag, damit das Narben-System gespeist wird.
  Ein generisches "0 HP = Tod" ohne Ursache ist ausgeschlossen.
- Bosse / markante Gefahren erzeugen die "besonderen" (nicht-selbstheilenden) Narben.

## 6. Unruhe (Welt-Druck)

- Sichtbarer Zähler **mit Cap**. Jede offene Narbe = +1 Stufe.
- **Keine billigen globalen Stat-Multiplikatoren** (kein pauschales "+20 % Gegner-HP / -Damage").
  Unruhe verändert die **Anker-Orte sichtbar und diegetisch**:
  - mehr **verdorbene** Gegner-Varianten an den Ankern,
  - **blockierte Nebenwege** / verriegelte Abkürzungen,
  - **gefährlichere Events** (Hinterhalte, Verfolger),
  - **Narben-Symptome** breiten sich über den Ursprungsort hinaus aus.
- Cap verhindert eine unfaire Todesspirale. 2–3 offene Narben = unangenehm, aber überlebbar.
- **Funktion:** schließt das Suizid-Farm-Loch, ohne das Kernverb (Sterben) zu bestrafen.

## 7. Echo — Stretch, **nicht im MVP**

- Der vorige Tote erscheint als Märchengestalt. Reduziert: nutzt nur 2–3 alte Items,
  **kein** Build-Replay.
- Bewusst nach hinten geschoben, bis der Kern sich beweist.

## 8. MVP-Schnittliste (nicht im ersten Prototyp)

- ❌ Echo-System
- ❌ Volle Märchen-Gezeiten (nur simple Narben-Lebensdauer ist drin)
- ❌ Tiefe Magie-Kombinatorik
- ❌ Komplexer Kampf
- ❌ Story / Dialog-Bäume
- ❌ Meta-Währung jeglicher Art

**MVP beweist genau einen Satz:**
*Death-Tag × Ort erzeugt eine spürbare, lesbare Narbe mit Risiko und Belohnung,
und Unruhe hält Suizid-Farmen unattraktiv.*

### 8.1 Vertical-Slice-Ziel (testbares Mini-Ziel)

Kein finales Spielende — ein konkretes, abschließbares Ziel für den ersten spielbaren Slice:

> **Löse 3 Narben, um den Waldschrein zu reinigen.**

Der kleinste vollständige Beweis-Pfad darunter:
*Erzeuge eine Narbe → kehre zurück → löse sie → sichere die Belohnung am Startschrein.*
Drei solcher Schleifen (an verschiedenen Ankern) reinigen den Waldschrein und schließen den Slice ab.

## 9. Solo-Risiko-Register

| Risiko | Schwere | Gegenmaßnahme |
|---|---|---|
| 3D-Content-Produktion (Modelle / Animationen) als Solo | hoch | Stilisiert / low-poly, wenige Anker-Orte, Asset-Wiederverwendung |
| Narben-Zustandsbuchhaltung wird Bug-Sumpf | mittel | Wenige Narben, klare Lebensdauer-Regeln, früh testen |
| Unruhe-Balance kippt (Spirale / wirkungslos) | mittel | Cap + Tuning-Werte, früh spielbar machen |
| Scope-Creep zurück zu Echo / Gezeiten / Magie | hoch | Schnittliste ist verbindlich, bis der MVP sich beweist |
| Spieler versteht nicht, warum welche Narbe entstand | hoch | **Death-Screen** zeigt Death-Tag, Ort und entstehende Narbe explizit an |
| Narben technisch korrekt, aber spielerisch langweilig | hoch | Jede Narbe braucht ein **eigenes kleines Spielproblem**, nicht nur einen Modifier (siehe Matrix 3.1) |

## 10. Bewusst noch offen (Post-MVP)

- **Spielziel auf Spiel-Ebene:** Was ist das *Ende*? Warum spielt man weiter, sobald der Loop
  sitzt? Bewusst erst nach MVP-Beweis zu entscheiden — vorher Spekulation.
- Charakterentwicklung / Loot-Tiefe jenseits Narben-Belohnungen.
