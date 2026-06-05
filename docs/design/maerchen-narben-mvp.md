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
- **Tabelle Tag × Ort = Narbe.** Nicht alle Kombinationen müssen existieren — der MVP-Slice baut
  **genau 5 Narben**: eine pro Death-Tag, eine pro Lösungs-Verb, eine pro Ort (siehe §3.1).
- Jede Narbe trägt **eine Bedrohung + eine dauerhafte Welt-Belohnung** beim Lösen.
- **Drei verbindliche Design-Regeln pro Narbe:**
  1. **Eigener Lösungs-Verb-Kern** — die Narbe spielt sich anders als die anderen, nicht nur
     „geh zu Objekt X und halte Interaktion" mit anderem Theme.
  2. **Todes-Spiegelung** — das Lösen zwingt den Spieler, *genau die Gefahr zu beherrschen*, an
     der er gestorben ist (Glut-Tod → Glut-Zonen lesen/nutzen, nicht nur „sieht feurig aus").
  3. **Vereinheitlichte Belohnung = dauerhafte Welt-Änderung** (Abkürzung, gereinigter Pfad,
     neuer Rastpunkt, neuer Zugang, NPC-Hilfe, entschärfte Gefahr). Ressourcen / Ein-Run-Boons
     sind bewusst **aus dem MVP geschnitten** — sie verwässern die Aussage des Slice.
- **Lebensdauer:** Normale Narben heilen nach N Runs von selbst. Besondere Tode
  (Boss / markante Orte) heilen *nicht* — nur aktiv lösbar.

### 3.1 MVP-Narben-Matrix (5 Narben, je ein Verb)

Tags: Glut, Flut, Fall, Fluch, Bestie · Verben: Bezwingen, Bergen, Reinigen, Führen, Durchqueren ·
Orte: Brücke, Turm, Hain, Steg, Lichtung. Jede Narbe ist einzigartig in Tag, Verb und Ort
(lateinisches Quadrat) — maximale Spiel-Vielfalt bei minimalem Content.

Felder pro Narbe: **Death-Tag · Ort · Name · Lösungs-Verb · konkrete Spielsituation ·
Todes-Spiegelung · dauerhafte Welt-Belohnung · Unruhe-Effekt (solange ungelöst).**

---

**N1 — Bestienbrücke** · Tag: **Bestie** · Ort: **Brücke** · Verb: **Bezwingen**
- *Spielsituation:* Die Revier-Bestie, die dich riss, hat die Brücke besetzt und blockiert den
  Übergang. Sie kämpft mit demselben Angriffsmuster wie beim Todesstoß.
- *Todes-Spiegelung:* Du starbst an ihrem Muster — jetzt musst du genau dieses Muster lesen und
  kontern, statt es erneut zu fressen.
- *Welt-Belohnung:* Brücke dauerhaft frei → neuer Zugang zur nächsten Region.
- *Unruhe ungelöst:* Bestie streift von der Brücke ab und jagt dich als **Verfolger** an Nachbar-Ankern.

**N2 — Bruchturm** · Tag: **Fall** · Ort: **Turm** · Verb: **Bergen**
- *Spielsituation:* Hoch im Turm, von dem du stürztest, hängt eine zerborstene Glocke. Plattformen
  bröckeln nach kurzem Stand — du musst hoch, sie bergen und lebend zurück.
- *Todes-Spiegelung:* Du fielst, weil du brüchige Tritte falsch last — jetzt entscheidet Lesen
  sicherer Tritte + Timing über Erfolg.
- *Welt-Belohnung:* Glocke installiert → neuer **sicherer Rastpunkt** am Turm.
- *Unruhe ungelöst:* Herabfallendes Geröll macht die Pfade um den Turm zur Sturzgefahr (**blockierte Nebenwege**).

**N3 — Flüsterhain** · Tag: **Fluch** · Ort: **Hain** · Verb: **Reinigen**
- *Spielsituation:* Der Hain ist verflucht; ein Fluch-Druck baut sich auf und tickt. Du musst eine
  Bann-Stelle **kurze Zeit halten/überleben**, während der Fluch abklingt — und dabei Fluch-freie
  Zonen nutzen, um nicht überzukochen.
- *Todes-Spiegelung:* Der Fluch tötete dich über Zeit, weil du ihn ignoriertest — jetzt musst du
  Fluch-Aufbau aktiv managen, statt ihn zu erleiden.
- *Welt-Belohnung:* Hain dauerhaft gereinigt → befreiter Hain-NPC **hilft** künftig.
- *Unruhe ungelöst:* Fluch-Nebel **breitet sich** über den Hain hinaus auf angrenzende Anker aus.

**N4 — Flutgeist-Steg** · Tag: **Flut** · Ort: **Steg** · Verb: **Führen**
- *Spielsituation:* Ein fragiler Flutgeist (Lichtkugel) muss vom überfluteten Steg zu einem Ablauf
  geführt werden. Steigende Flut und Strömung reißen ihn weg, wenn du den Rhythmus falsch timst.
- *Todes-Spiegelung:* Du ertrankst, weil dich die Strömung zog — jetzt musst du Strömung/Flutrhythmus
  lesen und *nutzen*, um den Geist sicher zu führen.
- *Welt-Belohnung:* Flut dauerhaft abgelassen → Steg + tieferer Pfad dauerhaft begehbar (**neuer Zugang**).
- *Unruhe ungelöst:* Flut steigt weiter und überschwemmt angrenzende Tieflagen (**blockierte Nebenwege**).

**N5 — Aschelichtung** · Tag: **Glut** · Ort: **Lichtung** · Verb: **Durchqueren**
- *Spielsituation:* Die Lichtung ist ein Wellen-Muster aufflammender Glut-Felder. Du musst sie
  durchqueren und das Ziel erreichen, indem du die sicheren Takte zwischen den Flammen liest — **kein Kampf**.
- *Todes-Spiegelung:* Die Glut tötete dich, weil du die Zonen nicht last — jetzt ist Lesen der
  Glut-Wellen die einzige Lösung.
- *Welt-Belohnung:* Durchquert → Glut erlischt dauerhaft, Lichtung wird **gereinigter Pfad** zu
  einem zuvor versperrten Bereich.
- *Unruhe ungelöst:* Glut greift auf trockenes Unterholz über → **Feuer-Hinterhalte** an Nachbar-Ankern.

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

> **Löse 3 der 5 Narben, um den Waldschrein zu reinigen.**

Der kleinste vollständige Beweis-Pfad darunter:
*Erzeuge eine Narbe → kehre zurück → löse sie → sichere die Belohnung am Startschrein.*
Drei solcher Schleifen (an verschiedenen Ankern, verschiedene Verben) reinigen den Waldschrein und
schließen den Slice ab. Dass der Spieler *welche* 3 selbst wählt, liefert nebenbei erste Run-Varianz.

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
