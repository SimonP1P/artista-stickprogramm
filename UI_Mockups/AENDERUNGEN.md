# Änderungen für die Oberfläche

**Für den UI-Entwickler und den Designer:** Was sich im Kern geändert hat, das die Oberfläche betrifft – neueste
zuerst. Jeder Eintrag nennt, was neu ist, wo es steht und was in der Oberfläche zu tun ist. Die vollständigen Felder
und Befehle stehen immer aktuell in `SCHNITTSTELLE.md` (erzeugt), die Bedeutung für den Anwender in
`UI_Mockups/FUNKTIONEN.md`.

**Abgleich:** Die Oberfläche trägt unten unter „Abgeglichen bis“ den Commit ein, bis zu dem sie alles umgesetzt hat.
Neu ist alles darüber. Technisch prüfen:
`git log --oneline <commit>..HEAD -- kern/schnittstelle SCHNITTSTELLE.md UI_Mockups/FUNKTIONEN.md UI_Mockups/AENDERUNGEN.md`
und `git diff <commit>..HEAD -- kern/schnittstelle/kern.ts` (TypeScript-Typen).

Pflege: Claude Code trägt hier bei jeder Kern-Änderung, die die Oberfläche betrifft, einen Eintrag ein
(`CLAUDE.md` §4 Regel 7).

---

## 29.11.2026 – Nach dem Probestick: kürzere Fäden, Unterlage auf Strick, Umrandung, Eingabefelder, Commit 333cdc1
- **`kuerzeste_verbindung` Standard jetzt `true`** (Feld fehlt = an). Die Oberfläche zeigt den Haken an, solange das
  Feld nicht `false` ist (Inspektor Design angepasst).
- Neues Design-Feld **`unterlage_strick`** (Standard `true`): bei Strick-Stoffen bekommen Flächen (`tatami`, `muster`)
  ohne eigene `unterlage` eine Unterlage. Einfacher Modus: Häkchen mit Erklärung unter der Stoffwahl (Schritt 1),
  Experte: Inspektor Design.
- **`umrandung.einzug` ohne Angabe** jetzt je Art und Stoff: Lauf/Dreifach 0,3 mm, Satinkante 0,6 mm, auf Strick
  1,0 mm; Satinkante mit Edge-Walk-Unterlage. Im Schema ist `einzug` jetzt optional (kein fester Standard mehr).
- Kern ohne neue Felder: Flächen-Unterlage (Step) ohne Sprung zwischen Randlauf, Reihen und Füllung (vorher bis 28 mm).
- Neues Beispiel `stickprogramm/beispiele/nachtest_strick.json` (Nachtest auf Strick), Kalibrierblatt mit Verlauf.
- Oberfläche: Eingabefelder im hellen Modus weiß mit klarem Rand, gesperrte Felder grau mit blasser Schrift;
  `autocomplete="off"` für alle Felder (leerer weißer Vorschlagskasten unter WebView2).

## 25.11.2026 – Hinweis „zu breit für Satin“, Auswahl beim Abspielen umrandet (Rückmeldung Nutzer), Commit b842a78
- Neue Hinweisart **`spruenge_im_objekt`** in `design_berechnen.hinweise`: ein Objekt (nicht Schrift, nicht fremde
  Stichdaten) hat viele Stiche über 12,7 mm, die als Sprünge übersprungen werden (Auto Jump) – typisch eine zu breite
  Satinfläche. Die Statusleiste zeigt ihn schon; empfohlen: Stichart Step.
- Oberfläche: gewähltes Objekt auch in der Ansicht „Abspielen“ mit Rahmen markiert (ohne Griffe).
- Weitere Oberflächen-Änderungen 24.11.: Linie/Freie Form schließen per Klick auf den ersten Punkt, Doppelklick
  beendet; Esc wählt in einem Schritt ab (und verlässt am Mac nicht das Vollbild); gestrichelter Umriss bei
  Motivfüllung, Stippling, Kreuzstich; Knopfloch-Vorlagen werden in der App geladen (Fix in `stick-api`).

## 23.11.2026 – Einzelwerte: Zahl statt „je Stoff“ (Rückmeldung Nutzer), Commit f57b9bb
- Neuer Befehl **`einstellungen_wirksam`** (`DesignEingabe` → `Einstellungen`): Werte des Stoffs, überschrieben von
  `einstellungen`; liest nur `version`, `stoff`, `einstellungen`.
- Reiter „Einzelwerte“: leere Felder zeigen den geltenden Wert grau (statt „je Stoff“); Auswahlfelder „vom Stoff (an)“,
  „Standard (aus)“, „wie Design (…)“ statt „geerbt (…)“; Tooltip an Feld und Marke nennt den Stoff; Kopfzeile des
  Reiters erklärt es in einem Satz. Auf Objektebene zeigen leere Felder den Wert des Designs (Stoff + Design).
- Bildschirmfoto-Werkzeug rechnet `einstellungen_wirksam` vor.

## 22.11.2026 – Übertragen: Fenster mit Balken, dann „Start“ (Rückmeldung Nutzer), Commit 4e89485
- **Fenster in beiden Modi** (einfacher Modus wieder mit Fenster, nicht im Schritt): Klick → Fenster, Balken läuft sofort.
- Danach **„Übertragen.“ + Garnfolge + Knopf „Start“** (ohne weitere Bestätigung). Erst „Start“ schickt Befehl 0x08 –
  dann übernimmt die Maschine das Design und der Rahmen fährt. „Abbrechen“ beim Warten = nicht sticken.
- **Kern:** `SendeWahl.auf_start_warten` (neu, Standard false), Fortschritt `was` = „Bereit“ mit `hinweise` (z. B.
  eigener Rahmen → diesen Rahmen einspannen), neuer Befehl **`maschine_starten`**; ohne Start nach 15 min PC-Modus
  verlassen (eigene Festlegung). `Maschine::sticken` in `stick-maschine` herausgelöst. Test in der Simulation.
- Oberfläche: `maschine.bereit`, `maschine.starten()`, Kopfzeile „Wartet auf Start“; Bildschirmfoto `--maschine bereit`.
- **Am Gerät offen:** wie lange die Maschine im PC-Modus auf „Start“ wartet (`ROADMAP.md` „Vor Ort“).

## 22.11.2026 – Übertragen nachgeschärft (Rückmeldung Nutzer nach Test), Commit ae31a86
- Knopf **„Übertragen“ oben nur im Expertenmodus**; im einfachen Modus bleibt sein Platz frei (`visibility: hidden`),
  Einfach/Experte springen nicht. Der Maschinen-Knopf hat eine feste Breite (168 px) aus demselben Grund.
- Passt das Design nicht: Knopf ausgegraut mit **„Passt nicht“** bzw. „Zu groß“ (`maschine.sperrKurz`); in Schritt 4
  „Passt nicht in den Rahmen“.
- **Einfacher Modus ohne Fenster:** Balken, „Fertig“, Garnfolge und Fehler stehen in Schritt 4
  (`app/src/lib/Uebertragung.svelte`, auch im Fenster des Expertenmodus verwendet). `maschine.uebertraegt` = läuft.
- Weg: „Das Design bleibt bis zum Ausschalten in der Maschine“, „Ohne Garnfarben“ (Bild und Farben immer),
  Firmware in Ergebnis, Menü und Tooltip (Firmware nur noch im Tooltip von „Die Maschine antwortet“).
- Kern unverändert.

## 22.11.2026 – Sprache (UX-Analyse C4), Commit fea865a
- **Anzeigenamen** (`app/src/lib/listen.svelte.ts`): `rahmenName` („artista 130 × 100 quer“, Freiarm, oval, Mega),
  `stoffName` (Gewebe/Strick/Frottee, leicht/mittel/schwer), `garnkarteName` („Standard (19 Grundfarben)“,
  „… (nach Nummer)“/„(nach Farbton)“), `garnName`/`markeName` (20 Grundfarben der Standard-Karte auf Deutsch; Garne der
  Hersteller behalten ihre Namen). Im Design und im Kern bleiben die Originalnamen; der englische Name steht im Tooltip.
- **Erklärungen aus dem Schema** laufen durch `anwenderText` (`app/src/lib/text.ts`): ohne Fundstellen, Hexwerte,
  JSON-Schreibweise und „wie das Original“; Bereich und Standard in Klammern bleiben, „Original 5,0“ wird
  „Standard 5,0“. Gilt für Feld-Tooltips, Auswahltexte und die Einzelwerte (dort ohne „Quelle“).
- **Parameterkatalog:** deutsche Namen statt Auto Spacing, Auto Jump, Edge Walk, Trim, Double Run, Closest Join
  (englisch in der Wirkung); Gruppe „Lange Stiche und Maschine“. `PARAMETER.md`/`parameter.json` neu erzeugt.
- **Texte:** „wie das Original“ aus Dialogen und Meldungen des Kerns (Kaleidoskop, Maschine) entfernt; Titel „Kranz“
  und „Spiegeln und kopieren“ ohne Englisch; Anordnen → „Linien in einem Zug verbinden“, „Teil-Abdeckung
  (Applikationen)“ mit Tooltip; Verbinder „Sprung“. Weg: „Mitschnitt wird trotzdem gespeichert“ im Simulationsband,
  „keine Maschinen-Simulation“ beim Abspielen. „Objekt(e)“ → richtige Einzahl/Mehrzahl.
- **Bleibt (Nutzer):** Farbcodes wie „nächstes Garn zu #004780“, Reiter JSON.

## 22.11.2026 – Einfügen und Zeichnen (UX-Analyse C3: K1–K4, U1, U2), Commit 036e4bd
- **Kern:** `stichart_aendern` kennt **`applikation`** als Füllung (Umriss und Löcher bleiben, auch zurück zu
  Tatami usw.). Doku in `SCHNITTSTELLE.md`/`kern.ts` neu erzeugt.
- **Applikation (K1):** Einfügen → „Applikation zeichnen“ (Stichart der Fläche wird Applikation, dann die freie Form
  zeichnen); im Fläche-Menü und im Inspektor ist „Applikation“ eine Stichart. Der Knopf in der Leiste, der einen
  festen Kreis setzte, ist weg.
- **Craft Stitches (K2):** der Block im Einfügen-Menü ist weg. Blackwork-/Candlewicking-Rand stehen im Menü
  **Umriss**, Blackwork-/Candlewicking-Füllung und Lacework im Menü **Fläche** unter „Handstich-Vorlagen“
  (`craft_vorlagen`). Wahl = Vorwahl für neue Formen und Wechsel der gewählten Objekte; die Felder der Vorlage kommen
  nach dem Stichart-Wechsel aufs Objekt. Blackwork Run bleibt unter Anordnen.
- **Knopfloch (K3):** Werkzeug wie „Add Buttonhole“: klicken, wo es hin soll (mehrmals), Esc beendet; Umriss am Zeiger.
- **Text (K4):** ein Eintrag „Text“; danach öffnet sich „Schrift wählen“ (Stick-Alphabet oder Computer-Schrift).
- **Kreis/Rechteck ziehen (U2):** drücken, ziehen, loslassen; Kreis = Oval im Rechteck, Umschalt = Kreis/Quadrat.
  Klicken wie bisher geht weiter.
- **Vorwahl klarer (U1):** die Knöpfe „Fläche“/„Umriss“ zeigen darunter die Stichart (z. B. „Step“, „Lauf“) und
  öffnen nur das Menü – erst die Wahl einer Stichart legt fest, was neue Formen werden. Beim Zeichnen steht im
  Hinweis, was entsteht („wird Fläche: Step (Tatami)“). `arbeit.vorwahl` hat zusätzlich `vorlage`.
- **Bildschirmfoto-Werkzeug:** der erste Schritt von `--klicks` wartet, bis die App geladen hat (`html[data-bereit]`).

## 22.11.2026 – Oberfläche aufgeräumt (UX-Analyse C2; nur Oberfläche, Kern unverändert)
- **Erklärungen** stehen nicht mehr als „?“, „X“ oder graue Zeile unter dem Feld. Sie erscheinen beim
  **Darüberfahren über den Feldnamen**, der gepunktet unterstrichen ist (`.fl[title]`, `app.css`). Das Kennzeichen „X“
  für Experte entfällt überall.
- **Weg:**
  - Einfügen → „Kommt noch“;
  - ✦ in der Werkzeugleiste;
  - „Motiv aus Sammlung (kommt noch)“ im einfachen Modus;
  - Kasten „Leeres Design“ bzw. „Noch nichts im Rahmen“;
  - Rechenzeit „↻ ms“;
  - „E5“ und „im Reiter JSON“-Hinweise im Inspektor.
- **Menüs:**
  - Einfügen hat nur noch **einen** Eintrag „Bild umwandeln …“; Zauberstab, PhotoSnap und Kreuzstich wählt man im Dialog.
  - Datei enthält keine Bild- und SVG-Einträge mehr (Einfügen bzw. Schritt „Gestalten“) und kein „Designs aus der
    Maschine“ (Menü „Maschine“).
- **Inspektor:**
  - „Ausrichtung“ ist eine Auswahl. Das Schema mischt `const` und `enum` in `oneOf`, `schema.svelte.ts` liest jetzt
    beides.
  - Bogen-Grundlinie mit **Radius**.
  - „Auto Jump“ heißt „Lange Stiche teilen“, „Double Run“ heißt „doppelt sticken“.
- **Statuszeile:** „Stickzeit ≈ … min“ und „Speicher … %“ statt „11 / 142 KB“ und „* Schätzung“.

## 22.11.2026 – Übertragen mit einem Klick (UX-Analyse S1–S8; Commit ab25566)
- `maschine_senden` meldet den Fortschritt als **einen** Balken: `was` = „Übertragung“, `erledigt`/`gesamt` über
  Schreiben und Zurücklesen aller Teile.
- **Neu im Ergebnis** `SendeInfo.hinweise`: Hinweise für die Person an der Maschine, z. B. eigener Rahmen → welchen
  Rahmen der 185 einspannen, oder Garnfarbtabelle nicht geschrieben.
- **Oberfläche (umgesetzt):**
  - Knopf „Übertragen“ statt „Senden …“, kein Plan, keine Häkchen, kein Gefahrendialog (`StickenDialog` entfernt).
  - Die Oberfläche sendet immer `wahl: {icon: true, farben: true, sticken: true}`.
  - Der Anschluss wird automatisch gesucht.
  - Der einfache Modus heißt in Schritt 4 „Übertragen“.

## 22.11.2026 – Applikation: Herausfahren jetzt Standard an (Commit f2ed457)
- `herausfahren` an `applikation` hat jetzt den Standard **`true`**, wie im Original (Entscheidung des Nutzers).
- Fehlt das Feld, fährt der Rahmen vor jedem Halt heraus. Das gilt auch für ältere Designs mit Applikation. Mit
  `false` hält der Rahmen am Ende der Lage.
- **Oberfläche:** nichts zu tun. Der Haken im Inspektor (X) zeigt den Standard aus dem Schema.

## 22.11.2026 – Applikation: Herausfahren / Frame Out (N14, 4b.10; Commit c130f5f)
- **Neues Feld** `herausfahren` (bool, Standard `false`) an `applikation`. Ist es an, fährt der Rahmen vor jedem Halt
  der Applikation ohne Einstich 12 mm über die Mitte der Oberkante. Das gilt nach der Platzierung, bei „zuschneiden“
  nach der Schnittlinie und nach dem Heften. Dort hält er an und springt dann zurück.
- Der Punkt bleibt im Stickfeld (eigene Festlegung).
- Quelle ist `Applique::GetJumpoutPoint` des Originals; dort ist es immer an (Bericht 12 §9).
- In der Stichfolge kommen nur ein `sprung` vor dem `farbwechsel` und einer danach hinzu.
- Parameterkatalog: `objekt.appl.herausfahren`, Modus experte.
- **Oberfläche (umgesetzt):** Beschriftung „Herausfahren (Frame Out)“ in `Feldzeile.svelte`. Das Feld erscheint im
  Inspektor unter X (Experte), weil es nicht in `E_FELDER` steht.

## 22.11.2026 – Stippling wie das Original (N13, 4b.9; Commit 3ed8f21)
- Objektart `stippling` rechnet jetzt nach dem Verfahren des Originals (`StippleFillInterface` in MOD1):
  - Wabengitter im Schlaufenabstand;
  - zufälliger Spannbaum;
  - Linie im Uhrzeigersinn um den Baum, Bézier-geglättet;
  - nahe Schleifen werden verbunden.
  Das Aussehen ändert sich: runde, wurmartige Schlaufen statt des bisherigen Quadratrasters. Gleich bei jeder Berechnung.
- **Felder unverändert** (`laenge` 2,0 mm, `abstand` 3,0 mm). Die Doku-Texte sagen jetzt „Schlaufenabstand =
  Kantenlänge des Wabengitters“. Herkunft in `objekt_werte`: `vorlage` statt `handbuch`.
- Parameterkatalog: Name „Schlaufenabstand“, Quellen aus dem Original (PARAMETER.md).
- **Oberfläche:** nichts zu tun. Die Beschriftung kommt aus dem Parameterkatalog.

## 22.11.2026 – ART-Designs des Originals mit Objekten öffnen (Nachtauftrag N11, 4b.13c; Commit 71cd891)
- `stickdatei_lesen` liest jetzt auch **`.art`** (Original-Designs der artista V4, z. B. die 287 Musterdesigns der CD).
  - Ergebnis: je Objekt des Originals ein Objekt `stiche` mit seinen echten Stichen.
  - Name „Objektart · Marke Nummer Garnname“, Farbe aus der Garnbibliothek des Designs.
  - Auto-Digitalisier-Designs ohne lesbare Objekte: ein Objekt mit Hinweis.
- `stickdatei_endungen` liefert zusätzlich `art`.
- **Neues Feld im Ergebnis:** `objekte` = Zahl der Objekte. Bei Stickdateien ist das je Farbe eins, bei ART die Objekte
  des Originals. `farben` zählt jetzt Farbwechsel + 1; bei den bisherigen Formaten ändert sich dadurch nichts.
- **Oberfläche (umgesetzt):**
  - `dateien.svelte.ts`: Endung `art` in der Liste;
  - eigener Filter „Original-Design artista V4 (ART)“ im Öffnen-Dialog;
  - die Meldung nennt „…, N Objekte“, wenn es mehr Objekte als Farben sind.
- Keine neuen Design-Felder; Objektart `stiche` wie bisher.

## 22.11.2026 – Verbinder als Laufstich (Nachtauftrag N10, Bericht 22 #3; Commit 0a3e48a)
- **Neue Einstellungen** unter `einstellungen.verbinder` (Design und je Objekt):
  - `art` – Verbinder zum nächsten Objekt;
  - `innen_art` – Verbinder zwischen Teilen eines Objekts, z. B. Buchstaben;
  - Werte jeweils `sprung` (Standard, wie das Original), `lauf` (Run), `verdeckt` (Lauf nur unter später gestickten
    Flächen);
  - `lauf_laenge` (12,7 mm) und `innen_lauf_laenge` (1,8 mm).
- Lauf-Verbinder sind normale Stiche in `design_berechnen`. `statistik.spruenge` sinkt entsprechend. Vor einem Lauf wird
  nicht vernäht.
- **Oberfläche (umgesetzt):**
  - Schritt 3 „Prüfen & Garn“: Auswahl „Verbindungsfäden“ mit der Zahl der Sprünge;
  - Inspektor Reiter Design: Zeile „Verbinder“;
  - Helfer `arbeit.verbinderArt` und `arbeit.verbinderSetzen` setzen `art` und `innen_art` gemeinsam;
  - verschiedene Werte zeigen „eigene Werte“;
  - Einzelwerte zeigen alle vier Felder.
- Parameterkatalog: 256 Parameter.

## 22.11.2026 – Kreuzstich (Nachtauftrag N9, 4b.15; Commit c47aa42)
- **Neue Objektart `kreuzstich`:** `umriss`/`loecher` (wahlweise), `zellen` ([[Spalte, Reihe]], zusätzlich),
  `kreuz` (`voll` … `knoten`, 10 Arten), `ecke` (`unten_links` … `oben_rechts`), `richtung` (`steigend`/`fallend`),
  `faeden` (2/4/6), `groesse` (mm, Standard 2,54), `kontur` (`keine`/`linie`/`kreuz`), `fuellen` (an). Zelle [i, j] =
  x von i·groesse bis (i+1)·groesse. Formen (`design_formen`): Umriss und Löcher; ohne Fläche der Rand der Zellen.
- **`stichart_aendern`** kennt `kreuzstich` als Füllung (Löcher gehen mit).
- **Neue Befehle:** `kreuzstich_vorschau` (Eingabe `{pfad, breite, groesse, farben, weglassen, garnkarte, garnfarben}`,
  Ausgabe wie `bild_vorschau`) und `kreuzstich_bild` (dazu `kreuz`, `faeden`, `rahmen` → `{design, spalten, reihen,
  kreuze, farben, breite, hoehe}`).
- `objekt_werte` liefert für `kreuzstich` `groesse` (2,54) und `faeden` (2), Herkunft `handbuch`.
- **Oberfläche (umgesetzt):** „Kreuzstich“ in der Liste Füllung (`FUELLUNG`, `WECHSELBAR`, `MIT_FLAECHE`, Symbol
  `ART.kreuzstich`); Inspektor oben Kreuz, Ecke/Hälfte (nur Teilkreuze), Richtung (nur Halbkreuz), Fäden,
  Kreuzgröße, Kontur; `zellen` nicht im Inspektor. Dialog „Bild umwandeln“ mit viertem Weg **Kreuzstich**
  (`arbeit.dialog = {art: "bild", modus: "kreuz"}`, Menü Datei und Einfügen „Kreuzstich aus Bild …“). Offen:
  Zellen mit der Maus malen.

## 22.11.2026 – Vorlagen (Nachtauftrag N8, 4b.14; Commit 7a996a8)
- **Neues Design-Feld `vorlage`** (Text, nur Anzeige/Vorschlag): Vorlage, aus der das Design entstand.
- **Neue Befehle:** `vorlagen_liste` → `[{name, standard, werk, rahmen, stoff, garnkarte, objekte, werte}]` (Normal
  immer vorn; `werk` = keine Datei), `vorlage_neu` `{name}` → Design (Kopie, Name „Design“), `vorlage_speichern`
  `{design, name, umfang: "ganz"|"werte", objekte}` → Liste, `vorlage_loeschen` `{name}` → Liste (Normal löschen =
  Werkseinstellung).
- **Oberfläche (umgesetzt):** Datei → „Neu“ nimmt die Vorlage Normal (Rahmen/Stoff bleiben), neu „Neu aus Vorlage …“
  und „Als Vorlage speichern …“ (`VorlagenDialog`, `arbeit.dialog = {art: "vorlagen", modus}`); Reiter Einzelwerte:
  „Als Werte des Designs übernehmen“, „Designwerte auf Auswahl anwenden“, „In Vorlage speichern …“. Tauri: Ablage
  `<Datenordner>/vorlagen`. `neu()` in `dateien.svelte.ts` ist jetzt `async`.

## 22.11.2026 – Eigene Rahmen (Nachtauftrag N7b, 4b.13; Commit 3722874)
- **Neues Design-Feld `eigener_rahmen`** `{name, form: "rechteck"|"oval", breite, hoehe, gerade}` (mm; Oval: `hoehe` =
  Gesamthöhe, `gerade` = gerader Mittelteil, 0 = Ellipse). Ist es gesetzt, gilt es statt `rahmen`; `rahmen` trägt dann
  denselben Namen. **Schema:** `rahmen` ist jetzt ein freier Text (Rahmen der 185 als `examples`, nicht mehr `enum`).
- **Neue Befehle:** `rahmen_speichern` `{rahmen}` und `rahmen_loeschen` `{name}` → neue Rahmenliste. `rahmen_liste`
  liefert die eigenen Rahmen hinter denen der 185, mit dem neuen Feld `eigen` (Angabe für `eigener_rahmen`; bei
  Rahmen der 185 fehlt es).
- `DesignEingabe.rahmen` mit dem Namen eines eigenen Rahmens setzt `eigener_rahmen` aus der Ablage.
- **Senden:** bei eigenem Rahmen steht im Plan (`hinweise`) der Rahmen der 185, in den die Stiche passen; passt keiner
  → Fehler mit Code `ausserhalb`.
- **Oberfläche (umgesetzt):** Dialog „Eigene Rahmen“ (`arbeit.dialog = {art: "eigene_rahmen"}`), `arbeit.rahmenWaehlen(name)`
  setzt bzw. entfernt `eigener_rahmen`, `arbeit.rahmen` = Rahmen des Designs (auch ein eigener). Assistent: eigene
  Rahmen in der Liste (Marke „eigener Rahmen“), Knopf „Eigener Rahmen …“, „quer einspannen“ bei eigenen gesperrt.
  Inspektor: Auswahl mit Gruppen, Knopf „Eigene …“. Neu/Bild/SVG übernehmen den eigenen Rahmen. Tauri: Ablage
  `<Datenordner>/rahmen.json`.

## 22.11.2026 – Fremde Stickdateien öffnen (Nachtauftrag N7a, 4b.13; Commit 2b1599a)
- **Neue Objektart `stiche`** (Stichdaten, wie „Grade D“ im Original): Felder `stiche` (Base64 – vom Kern erzeugt,
  nicht von Hand bearbeiten) und `quelle` (Anzeige, z. B. „rose.pes (PES)“), dazu alle gemeinsamen Felder (`farbe`,
  `garn`, `name`, `transform`, `gruppe` …). Feste Einstiche: nicht neu berechnet, nicht zusätzlich vernäht.
- **Neue Befehle:** `stickdatei_lesen` `{pfad, rahmen?}` → `{design, format, stiche, farben, breite, hoehe, hinweise}`
  (ein Objekt je Farbe, kleinster passender Rahmen) und `stickdatei_endungen` (Liste für den Dateidialog).
- **Neuer Hinweis** in `design_berechnen`: `art: "stichdaten_skaliert"`, wenn Stichdaten um mehr als ±5 % in der Größe
  geändert sind.
- **Oberfläche (umgesetzt):** Datei → „Öffnen …“ nimmt auch DST/PES/PEC/JEF/VP3/EXP (neues, ungespeichertes Design;
  Meldung mit Format, Stichen, Farben, Größe). Einfügen → „Design oder Stickdatei einfügen …“ (als ein Element; auch im
  Assistenten). Objektliste mit Symbol „Stichdaten (Stickdatei)“. Inspektor: Garn, Herkunft mit Zahl der Einstiche,
  Hinweis zur Größe; der Hilfetext bei „Größe“ sagt für Stichdaten, dass sich die Dichte ändert.
- Korrektur in `FUNKTIONEN.md`: Ausrichten, Mirror-Merge, Kranz sind Modus **X** (nur Experte), nicht E.

## 22.11.2026 – Anordnen: Ausrichten, Mirror-Merge, Kranz/Kaleidoskop (Nachtauftrag N6, 4b.12; Commit 76ec4f1)
- **Neue Befehle** (keine neuen Design-Felder):
  - `ausrichten` `{design, objekte, art}` → `{design}`: Kanten/Mitten an das **zuletzt** gewählte Objekt (Reihenfolge in
    `objekte` = Klickfolge). Gruppen zählen als Ganzes und werden über `gruppen[k].transform.verschieben` bewegt.
  - `spiegeln_kopieren` `{design, objekte, art: links_rechts|oben_unten|beide, achse: [x, y], zusammenfuehren}` und
    `kranz` `{design, objekte, punkte (6), kaleidoskop, mitte: [x, y], zusammenfuehren}` →
    `{design, neu, ueberlappt, zusammengefuehrt}`.
  - Die Kopien stehen direkt hinter der Auswahl und tragen die zusammengesetzte `transform` (Stiche werden neu
    berechnet). Gruppen werden als neue Gruppe kopiert.
  - `ueberlappt` = eine Fläche überlappt ihre Kopie. Dann fragt die Oberfläche „zusammenführen?“ und ruft mit
    `zusammenfuehren: true` erneut.
  - Koordinaten von Achse/Mitte wie in `design_formen` (Anzeige).
- **Oberfläche (umgesetzt):**
  - Menü Anordnen: Abschnitt „Ausrichten – am zuletzt gewählten“ mit 7 Knöpfen (ab zwei Einheiten) und Abschnitt
    „Kopieren“ mit „Spiegeln und kopieren (Mirror-Merge) …“ und „Kranz / Kaleidoskop …“.
  - Dialog `KopierenDialog.svelte` mit Vorschau: Original kräftig, Kopien hell. Ein Klick setzt Achse bzw. Mitte, die
    Zahlenfelder gehen auch; dazu „Vorschlag wiederherstellen“ und die Rückfrage zum Zusammenführen. Nach Übernehmen
    sind Original + Kopien gewählt.
  - „Vor/Nach Objekt Nr. …“ öffnet `NummerDialog.svelte` statt der Browser-Abfrage.
  - `app/src/lib/formpfade.ts` (Pfade aus `ObjektForm.linien`) wird von Umrissbild und Kopieren-Dialog geteilt.

## 22.11.2026 – Zauberstab, PhotoSnap, kürzeste Wege (Nachtauftrag N5, 4b.11; Commit 71d232d)
- **Neue Objektart `photosnap`** (Handbuch S. 119–120): Foto als Reihen von Zickzackstichen. Felder `raster` (vom Befehl
  `photosnap` erzeugt: `breite`, `hoehe`, `mm`, `lagen[{farbe, werte (Base64, Deckung 0–255)}]` – nicht von Hand
  bearbeiten), `aufloesung` grob/mittel/fein, `hintergrund` hell/dunkel, `winkel`, `lagen` gekreuzt/versetzt,
  `abstand_min`/`abstand_max`. Jede Farblage wird ein Farbblock. Größe über `transform`.
- **Neue Befehle:** `zauberstab` (Klicks im Vorschaubild → Design mit einem Objekt je Fläche/Umriss) und `photosnap`
  (Bild → Design mit einem `photosnap`-Objekt).
- **Neues Feld an jedem Objekt:** `kuerzeste` (bool) = Closest Join nur für dieses Objekt. `design_einfuegen` setzt es auf
  die eingefügten Objekte, wenn das eingefügte Design `kuerzeste_verbindung` hat und das Ziel nicht.
- `bild_umwandeln`: Flächen einer Farbe in kürzerer Reihenfolge (2-opt), `kuerzeste_verbindung` an.
- `objekt_werte` liefert für Auswahlfelder von PhotoSnap und Applikation den wirksamen Wert (z. B. `aufloesung` „mittel“).
- **Oberfläche (umgesetzt):** Dialog „Bild umwandeln“ mit drei Wegen oben (Alles umwandeln / Zauberstab / PhotoSnap);
  Zauberstab: Stichart wählen, ins Bild klicken (schraffiert markiert), Liste der Klicks mit Stichart und Entfernen;
  PhotoSnap: einfarbig/4 Farblagen, Stoff, Auflösung, Winkel, Garnfarben. Menüs Datei und Einfügen: „Zauberstab …“,
  „PhotoSnap (Foto) …“. Inspektor PhotoSnap: Auflösung, Stoff, Winkel der Reihen, Farblagen (einfach), Abstände (X).
  Leere Auswahlfelder zeigen „Standard (wirksamer Wert)“.

## 22.11.2026 – Applikation: Vorgaben des Originals, Versatz, Teil-Abdeckung (Nachtauftrag N4, 4b.10; Commit 00823c2)
- **Neue Felder** an `applikation`: `versatz` (%, −100 außen … 0 mittig … 100 innen; gilt für Abdeck- und Heftstich,
  bei Blanket ohne Wirkung) und `teilabdeckung` (bool, Partial Appliqué: kein Abdeckstich, wo eine spätere Applikation
  den Rand überdeckt). Bereichsprüfung mit Objektnummer für alle Zahlenfelder der Applikation.
- **Geänderte Standards (Bedeutung):** Ohne Angabe gelten jetzt die Vorgaben von „Auto Appliqué“ im Original
  (`AutoAppliqueValues`): Abdeckung **5,0 mm** (vorher 2,5), Abstand Satin **0,5 mm** fest (vorher Stoff/Auto Spacing),
  Heftstich **4,0 / 5,0 mm** (vorher 3,0 / 2,0), Platzierung **1,5 mm** (vorher 2,0). Format-Version nicht erhöht –
  Werte ohne Angabe sind Vorgaben, keine geänderte Feldbedeutung; alte Dateien mit Angaben bleiben gleich.
- `objekt_werte` liefert für die Applikation zusätzlich `abstand` (Satin 0,5 / Blanket 2,0) und `versatz`.
- **Oberfläche (umgesetzt):** Inspektor oben Abdeckung, Stil, **Versatz (außen − / innen +)**, **Teil-Abdeckung**;
  Anordnen → „Teil-Abdeckung (Partial Appliqué)“ (ab zwei gewählten Applikationen).

## 22.11.2026 – Craft Stitches (Nachtauftrag N3, 4b.9; Commit d956fd2)
- **Neue Objektarten** (`format.rs`): `rueckstich` (`punkte`, `geschlossen`, `laenge`, `staerke`, `ueberlappung` in %,
  `striche` 3|5), `stielstich` (`punkte`, `geschlossen`, `breite`, `abstand`, `winkel`, `dreifach`, `staerke`),
  `stippling` (`umriss`, `loecher`, `laenge`, `abstand`), `blackwork` (`linien` = Liste von Formen, `stich`
  `lauf`/`dreifach`/`rueckstich`/`stielstich` und deren Werte). Ohne Angabe gelten die Werte des Originals
  (`objekt_werte` liefert sie). Werte außerhalb des Bereichs → Fehler mit Objektnummer.
- `stichart_aendern` kennt `rueckstich`, `stielstich` (Umriss) und `stippling` (Füllung).
- **Neue Befehle** `craft_vorlagen` (Liste der 8 Vorlagen der Craft-Stitch-Leiste: `id`, `name`, `original`, `form`
  „linie“/„flaeche“, `felder`, `beschreibung`) und `blackwork_lauf` (`{design, objekte}` → `{design, objekt,
  hinweise}`).
- **Geänderter Standard (Bedeutung):** `motivlinie` und `motivfuellung` ohne `satz`/`motiv` nehmen jetzt **NP004a /
  K0001a** wie das Original (vorher Children 901 bzw. Heirloom 705; Bericht 20 hatte die Stilteile vertauscht, Bericht
  24 §1). Format-Version nicht erhöht: Die Oberfläche schreibt `satz`/`motiv` bei neuen Objekten nicht mehr aus, ältere
  Dateien mit ausgeschriebenem Satz bleiben gleich; nur Dateien ohne Angabe sticken anders.
- **Oberfläche (umgesetzt):** Einfügen → „Craft Stitches“ (Vorlagen aus `craft_vorlagen`, Linie bzw. Kreis in der
  Rahmenmitte), Stichart-Menüs Umriss/Füllung mit Rückstich, Stielstich, Stippling, Inspektor-Felder (oben Länge/Breite/
  Abstand, Feinheiten unter X), Anordnen → „Blackwork Run“ (ab zwei geeigneten Linien), Knoten-Werkzeug je
  Blackwork-Linie, Icons; „Craft Stitches“ aus „Kommt noch“ entfernt.

## 22.11.2026 – Effekte und Farben mischen (Nachtauftrag N2, 4b.8; Commit 47fd38a)
- **Neues Feld `effekte`** an `tatami`, `muster`, `satin`, `satinlinie`, `satinflaeche` (`format.rs` `EffekteJson`,
  Kern `stick-kern::effekte`): `verlauf` {`profil` (8 Werte, Standard `linear`), `min` 0,4, `max` 2,0 mm} · `rand`
  {`seite` links/rechts/beide (Standard rechts), `spanne` 1,5 mm, `glaette` 0 … 1 (0,1)} · `welle` = Punktangabe
  der Leitlinie (nur `tatami`/`muster`). Leeres Objekt `{}` = Standardwerte. Fehler mit Objektnummer bei Werten außerhalb.
- `in_knoten_umwandeln` wandelt `effekte.welle` mit dem Objekt um (wird zu Bézierstücken).
- **Neue Befehle** `farben_mischen` (`{design, objekt, farbe, profil?, min?, max_unten?, max_oben?}` →
  `{design, objekte: [unten, oben], gruppe}`) und `welle_vorschlag` (`{design, objekt}` → Punktangabe für
  `effekte.welle`).
- **Oberfläche (umgesetzt):** Inspektor-Abschnitt „Effekte“ (Experte; Verlauf, Ausgefranster Rand, Welle, Knopf
  „Zweite Farbe dazu …“), Leitlinie im Knoten-Werkzeug, Dialog „Farben mischen“ (`FarbenMischenDialog`, Garn der
  oberen Lage, Profil mit Gegenstück, Abstände, Vorschau der Lagen); „Effekte“ aus „Kommt noch“ entfernt.

## 22.11.2026 – Motivfüllung und eigene Motive (Nachtauftrag N1, 4b.7; Commit ffb6249)
- **Neue Objektart `motivfuellung`** (`format.rs` `MotivfuellungJson`, Kern `motiv::motivfuellung_objekte`): Felder
  `umriss`, `loecher`, `satz` (Standard „Children“), `motiv` („901“), `groesse`, `spaltenabstand`, `reihenabstand`,
  `versatz`, `winkel`. Standardwerte aus dem Original-Stil, Abschneide-Regel aus dem Handbuch (Bericht 20 §4).
- `stichart_aendern` kennt `motivfuellung` als Füllung; `objekt_werte` liefert Größe, Spalten- und Reihenabstand.
- **Neue Befehle** `motiv_speichern` (`{design, objekte, satz, name, grundlinie?}` → `MotivsatzInfo`) und
  `motiv_loeschen` (`{satz, motiv}` → Liste der Sätze); `motive_liste` hat neu `eigen`. Ablage der eigenen Sätze:
  Datenordner `motive/` (App setzt `motive_ablage`).
- **Oberfläche (umgesetzt):** Füllung „Motive“ in der Stichart-Wahl, Inspektor (Motiv, Motivgröße, Spalten-/
  Reihenabstand, Reihenversatz, Drehung der Reihen), Anordnen → „Als Motiv speichern …“ (`MotivSpeichernDialog`),
  „Motiv wählen“ mit Gruppe „Eigene Motive“ und Löschen (×, Rückfrage im Dialog).

## 22.11.2026 – Formen mit der Maus zeichnen (Nachtauftrag N0; Commit dfc1bd4)
- **Neue Form `pfad`** (`format.rs` `Form::Pfad`, `PfadPunkt`): Referenzpunkte wie beim Digitalisieren im Original –
  `[x, y]` Eckpunkt, `{"kurve": [x, y]}` Kurvenpunkt, `geschlossen` (Ring). Ecke–Ecke = Gerade, sonst Bézier mit
  Catmull-Rom-Tangenten (eigene Festlegung). Überall erlaubt, wo eine Punktangabe steht (`punkte`, `umriss`,
  `seite_a`/`seite_b`, Löcher). `in_knoten_umwandeln` macht daraus Punktlisten und Bézierstücke (Kurvenpunkte bleiben
  glatte Knoten). Kein neuer Befehl.
- **Oberfläche (umgesetzt):** Form-Werkzeuge zeichnen statt Probeformen einzufügen (`src/lib/zeichnen.ts`, Vorschau
  Werkzeug `zeichnen`): Klick Ecke, Rechtsklick Kurve, ⌫ zurück, Enter/„Fertig“, Esc; Kreis/Oval, Rechteck (Strg =
  Quadrat), Säule paarweise. Knoten-Werkzeug: Rechtsklick auf einen Knoten = Ecke ↔ Kurve, Kurvenpunkte rund.

## 21.11.2026 – Wirksame Werte im Inspektor (Wunsch Nutzer; Commit 6f3b47f)
- **Neuer Befehl `objekt_werte`** (`{design, objekt}` → Liste `{feld, wert, text, herkunft}`, `stick_kern::werte`): für
  leere Felder der Wert, mit dem der Kern rechnet – Stoff → Design → Objekt-Einstellungen (Stichwinkel, Stichlänge,
  Faktor, Kurzstiche, Unterlage an/aus, Step-Muster; passt der Versatz zu keinem der 20 Muster, z. B. bei den Stoffen
  0,25/0,75: Text „Versatz …“), Alphabet (Buchstabenabstand = Anteil × Höhe), Füllmuster (Winkel aus dem Namen),
  Motivsatz (Größe, Abstand), Vorlagen (Blanket, Satinlinie, Applikation, Knopfloch, Wort-/Zeilenabstand). Auto
  Spacing als Spanne über die Breiten der Säule („auto 0,40–0,51“). Keine neuen Felder.
- **Oberfläche (umgesetzt):** Inspektor holt die Werte nach jeder Berechnung; leere Felder zeigen sie grau statt
  „Stil“ („–“, wenn ein Feld gerade nicht gilt), „wie Stil (an)“ bei Auswahl an/aus, Step-Muster „wie Stoff/Stil (Nr. 1)“.
  X-Marken entfernt, Erklärung als „?“ beim Darüberfahren (mit „Leer = … (Herkunft)“). Vorschau: Knoten lassen sich
  ziehen (Commit 28cd950), linke Taste verschiebt die Ansicht nicht mehr, Touchpad verschiebt, Mausrad/Pinch zoomt.

## 21.11.2026 – Monogramm-Rahmen aus dem Katalog (Wunsch Nutzer; Commit 57b5d39)
- **Neue Felder am `monogramm`:** `vorlage` (Name eines der 47 Rahmen; mit Vorlage gelten 1–3 Zeichen, Groß-/
  Kleinschreibung bleibt), `schrift` (Computer-Schrift/Google Font der Initialen; ohne Angabe der Vorschlag der
  Vorlage) bzw. `alphabet` (Stick-Alphabet), `rahmen_groesse` (längere Seite in mm, ohne Angabe wie gezeichnet,
  70–88 mm), `rahmen_farben` (Garn je Farbe der Vorlage, leer = Farben der Vorlage). Mit `vorlage` gelten `hoehe`,
  `rahmen`, `rahmen_farbe` und `umrandung` nicht. Ohne `vorlage` alles wie bisher (Diamond2/3).
- **Neuer Befehl `monogramm_rahmen`:** Kategorien und Rahmen (Name, Nr., Kategorie, Beschreibung, Schrift, Versalhöhen,
  Zahl der Initialen, Größe, Farben, SVG für die Kachel).
- **Stiche:** Initialen (Objekt-Buchstaben 1…n), danach die Rahmenteile (Buchstabe 0; Farbe der Initialen zuerst, je
  Farbe kürzester Weg). Fehlt die Schrift: Fehlermeldung wie bei `ttf`.
- **Kern, ohne neue Felder:** Variable Schriften werden in „Regular“ (wght 400) gelesen statt in der Standardlage der
  Datei (oft „Thin“); dazu Einträge „… Bold“ in `schriften_liste`. „stickbar ab“ ändert sich dadurch für viele Google
  Fonts (Montserrat 32 → 10 mm).
- **Oberfläche (umgesetzt):** Dialog „Rahmen wählen“ (`RahmenDialog.svelte`), einfacher Modus und Inspektor (Rahmen,
  Schrift mit „stickbar ab“ und Warnung, Größe, Garn je Rahmenfarbe), Dialog „Schrift wählen“ für die Initialen
  (`arbeit.monogrammSchrift`), Garn-Dialog mit `rahmen: k`.

## 21.11.2026 – Umrandung bei kleiner Schrift (Fehler gemeldet vom Nutzer; Commit 70b62e4)
- **Kern, keine neuen Felder:** Satinkante der Umrandung ist jetzt ein **Band**, das in Satinsäulen zerlegt wird
  (`saeulen::zerlegen` wie `satinflaeche`, Teilung am Knick 87°, Überlappung 0,3 mm) – keine Stichsterne mehr an engen
  Kurven und kleinen Innenräumen. Ergibt `breite_anteil` weniger als 1 mm (Schrift unter 17 mm bei 6 %), wird die
  Umrandung eine **kräftige Linie** (Dreifach, Stichlänge 12 % der Höhe, 1–2,5 mm) statt Satin; die frühere Untergrenze
  1 mm entfällt.
- **Oberfläche (umgesetzt):** Hinweis unter dem Häkchen „Umrandung“, wenn die Schrift dafür zu klein ist (Höhe ×
  Größe des Elements × Größe des Designs).

## 21.11.2026 – Dicke Umrandung im einfachen Modus (Wunsch Nutzer; Commit e714bad)
- **Neue Felder in `umrandung`:** `breite_anteil` (Breite der Satinkante in % der Buchstabenhöhe, 1–30, nur
  Text/Monogramm, gilt statt `breite`; Größe/Skalieren von Objekt, Gruppe und Design zählt mit; mindestens 1 mm) und
  `aussen` (Satinkante außen: Innenkante `einzug` mm in der Fläche, Kante wächst nach außen; ohne: Mitte der Kante
  `einzug` mm innen wie bisher). Bedeutung vorhandener Felder unverändert.
- **Kern:** Haarfugen zwischen Buchstabenteilen werden vor dem Versatz geschlossen (keine Stacheln mehr bei schmal
  gestellter Schrift); jeder Buchstabe/jede Fläche wird einzeln versetzt, außen mit runden Ecken.
- **Oberfläche (umgesetzt):** Häkchen „Umrandung“ steht bei Text und Monogramm **unter „Stabilisieren“** und setzt
  `{art: "satin", aussen: true, breite_anteil: 6}` (Flächen/Bilder: `breite: 2`). Inspektor: Umschalter „Lage“ (auf der
  Kante / außen) und bei Text Breite in „% der Höhe“ (leer = feste Breite in mm).

## 21.11.2026 – Umrandung um Flächen und Buchstaben (Wunsch Nutzer; Commit 793357f)
- **Neues Feld an jedem Objekt:** `umrandung` (`format::UmrandungJson`): `art` lauf | **dreifach** | satin, `farbe`
  (Standard schwarz), `einzug` (Standard 0,3 mm nach innen, eigene Festlegung), `breite` (Satinkante, Standard 2 mm),
  `laenge` (Lauf/Dreifach, ohne Angabe Stil). Feld vorhanden = an; `{}` = alle Standardwerte. Der Kern hängt hinter
  dem Objekt je Ring der vereinigten, nach innen versetzten Fläche eine Linie an (Text: jeder Buchstabe mit Innenräumen;
  Objektnummer je Stich = das Objekt; `buchstabe` = 0). Wirkt nur bei Objekten mit Fläche.
- **Garn von Hand** (`garn`) gilt nur noch für Farbblöcke in der Farbe des Objekts – Umrandung, einzeln gefärbte
  Buchstaben und Applikationslagen bekommen das nächste Garn der Karte (`design_berechnen`, Senden).
- **Oberfläche (umgesetzt):** einfacher Modus Häkchen „Umrandung“ + Garn-Knopf (Text, Monogramm, Element/Gruppe),
  Experte Abschnitt „Umrandung“ im Inspektor; Garn-Dialog mit `umrandung: true` setzt `umrandung.farbe`; Schritt 3
  „Garn ändern“ beim Block der Umrandung ändert die Umrandung. „Umrandung dazu“ (eigene Linie) heißt jetzt „Umrandung
  als eigene Linie“.

## 21.11.2026 – Satin-Fächer an Innenspitzen gleichmäßig (Fehler gemeldet vom Nutzer; Commit 954e683)
- **Nur Kern, keine Feldänderung:** Computer-Schrift in Satin/auto und `satinflaeche`: Fächer an der Innenseite von
  Spitzen und Kehren bleiben Fächer (keine einseitigen „Finger“ mehr innen am „A“, „V“, „W“). Original-Alphabete
  unverändert.
- **Oberfläche:** nichts zu tun.

## 21.11.2026 – Satinsäulen überlappen an Schnitten (Fehler gemeldet vom Nutzer; Commit e332611)
- **Nur Kern, keine Feldänderung:** Computer-Schrift in Satin/auto und `satinflaeche` mit `knickwinkel` > 0: Säulen
  überlappen an Teilungen und Abzweigungen 0,3 mm (Original „Create Overlaps“) – kein Spalt mehr an Spitzen.
- **Oberfläche:** nichts zu tun.

## 21.11.2026 – Computer-Schrift: überlappende Konturen, Step bei „auto“ (Fehler gemeldet vom Nutzer; Commit 59afa4f)
- **Nur Kern, keine Feldänderung:** Ringe einer Computer-Schrift werden nach der Nicht-Null-Regel vereinigt (variable
  Schriften wie Google Sans: das „A“ war bei 25 mm zerrissen, Querbalken fehlte). Schaltet `stichart: "auto"` eine
  Computer-Schrift auf Step, wird jeder Buchstabe eine Tatami-Fläche statt Step je Säulenstück.
- **Oberfläche:** nichts zu tun.

## 21.11.2026 – Unterlage für jede Schrift, Vorwahl Mittellauf + Zickzack (Wunsch Nutzer; Commit b88e5ff)
- **Geändert (Feld):** `ttf.unterlage` nimmt jetzt dieselben Werte wie `text.unterlage` (`"auto"` Standard, `"keine"`,
  Arten-Liste); `true`/`false` aus alten Dateien gelten weiter (auto/keine). Typ `UnterlageJson` hat dafür die Variante
  `boolean`. Computer-Schriften in Satin bekommen jetzt die Auto-Unterlage des Stils „Schrift“ (vorher keine).
- **Neu (Auswahlwert):** `ttf.stichart: "auto"` wie bei Texten (Satin, ab 8 mm Satinstich Step; Hinweise
  `schrift_step`/`lange_satinstiche` jetzt auch für Computer-Schriften).
- **Geändert (Befehl):** `schrift_wechseln` behält `unterlage` und `winkel` und übersetzt die Stichart (auto/Satin/Muster
  bleiben, Step ↔ Tatami, sonst auto).
- **Oberfläche:** umgesetzt – neue Texte, Computer-Schriften und Monogramme mit `unterlage: ["mittellauf", "zickzack"]`
  (neue Computer-Schriften auch `stichart: "auto"`); einfacher Modus Häkchen „Stabilisieren“ unter der Höhe; Experte zwei
  Häkchen „Mittellauf“/„Zickzack“ oben im Inspektor (Text, Computer-Schrift, Monogramm); `arbeit.schriftWechseln` setzt
  die Stichart nicht mehr selbst.

## 21.11.2026 – Stile für alle Schriften, eigene Stile (Wunsch Nutzer, Punkt 4; Commit 3bde3f4)
- **Neu:** Befehl `schrift_stile` → `{quelle, stile: [{name, beschreibung}]}` (23 Stile in Anzeigereihenfolge).
- **Neue Felder:** `alphabete_liste[].stile`, `schriften_liste[].stile` (eigene Einordnung von 50 Alphabeten und 173
  Standardschriften, sonst Google). Google-Katalog: mehr Schriften mit Stil (75 statt 650 ohne).
- **Oberfläche:** umgesetzt – Stil-Filter in allen Reitern mit Anzahl (leere ausgeblendet); Etikett an jeder Kachel
  öffnet die Leiste „Stile für …“ (setzen/entfernen, neuer Stil, eigene löschen, „Vorgabe“); Suche findet auch Stile.

## 21.11.2026 – Schrift wählen: Computer-Schriften, Google Fonts, Favoriten, „stickbar ab“ (Wunsch Nutzer; Commit ab8505d)
- **Neue Befehle:** `google_schriften_liste` (Katalog 1 833 Familien + Stil-Filter), `google_schrift_laden {familie}`
  (Internet; Datei in den Datenordner, danach offline), `schrift_vorschau {schrift, text?, hoehe?}` (Umrisse,
  fehlende Zeichen, `stickbarkeit {stickbar_ab, duenn, dick}`), `schrift_wechseln {design, objekt, alphabet|schrift}`
  (Text ↔ Computer-Schrift, gemeinsame Felder bleiben).
- **Geändert:** `schriften_liste {neu_einlesen?}` liefert jetzt auch heruntergeladene Google Fonts (`heruntergeladen`)
  und nur Schriften mit lateinischen Buchstaben; Namen älterer Apple-Schriften (MacRoman) werden gelesen; interne
  macOS-Schriften („.…“) fehlen. Das Verzeichnis wird zwischengespeichert. Die App setzt die Ablage
  (`Kontext::schriften_ablage`, Datenordner `…/schriften`).
- **Oberfläche:** umgesetzt – Dialog „Schrift wählen“ (`SchriftDialog.svelte`, ersetzt den Alphabet-Dialog) mit Reitern
  Stick-Alphabete · Auf dem Computer · Google Fonts · ★ Favoriten, Suche, Stil-Filtern, Vorschautext, gefüllten
  Buchstaben, Stern (`localStorage` „schrift_favoriten“), „stickbar ab … mm“ (orange, wenn die Höhe kleiner ist).
  Einfacher Modus: Knopf „Schrift“ auch für Computer-Schriften, Warnung unter der Höhe; Inspektor: Knopf statt
  Auswahlliste. Google-Vorschau vor dem Laden nur mit dem festen Wort „Stickerei“ (Datenschutz).

## 21.11.2026 – Schrift: Stichart „automatisch“ (Wunsch Nutzer: große Schrift nicht als lockerer Satin; Commit db84764)
- **Neu:** `stichart: "auto"` an `text` und `monogramm`: Satin, solange kein Satinstich (nach Höhe, Transformation,
  Verzerrung) länger als **8 mm** wird, sonst der ganze Text **Step** (eigene Erweiterung; Grenze wie EasyStitch,
  Handbuch S. 118). Ohne Angabe bleibt Satin wie im Original.
- **Neue Hinweisarten** in `design_berechnen.hinweise`: `schrift_step` (Info: „auto“ hat Step gewählt) und
  `lange_satinstiche` (Warnung: Satin mit Stichen über 8 mm).
- **Oberfläche:** umgesetzt – neue Texte/Monogramme mit `stichart: "auto"`; einfacher Modus unter der Höhe Info bzw.
  Warnung und Schalter „Trotzdem Satin“; Statusleiste zeigt `schrift_step` als Info (grün). Expertenmodus: Auswahl
  „auto“ im Inspektor (aus dem Schema).

## 21.11.2026 – Bild umwandeln verbessert (Wunsch Nutzer: Foto „noch nicht brauchbar“, leere Stellen; Commit 19c8b6e)
- **Neu:** Befehl `bild_vorschau` (gleiche Eingabe wie `bild_umwandeln`) → vereinfachtes Bild als PNG-data-URL und
  Farbliste `{farbe, anteil, weglassen, garn}`.
- **`bild_umwandeln` neu/geändert:** `vereinfachen` 0–5 (Standard 2), `weglassen` („#rrggbb“-Liste, ohne Angabe
  Vorschlag weißer Hintergrund, `[]` = alles sticken), `garnkarte` + `garnfarben`, `fuellung` „step“ (Standard) /
  „auto“; `farben` zählt jetzt **alle** Farben (Standard 8); kleine Flächen gehen in der Nachbarfarbe auf; Ergebnis
  hat `klassen`. Objekte: Zugausgleich 0,40 mm, Unterlage an (Handbuch S. 116). `mit_hintergrund` veraltet.
- **Oberfläche:** umgesetzt – Dialog „Bild umwandeln“ zweispaltig: links das vereinfachte Bild (weggelassene Farben
  kariert), rechts Breite, Farben, Vereinfachen, Garnfarben, Farbliste mit Haken; Experte: Stichart, kleinste Fläche,
  Glättung. Programm-Bau: Rechenkern auch im Debug-Bau optimiert (`app/src-tauri/Cargo.toml`).

## 21.11.2026 – Stichart wechseln, Werkzeugleiste nach Formen (Wunsch Nutzer, Commit 49eb027)
- **Neu:** Befehl `stichart_aendern {design, objekt, art}` → `{objekt, hinweise}`: Umriss `lauf`, `dreifach`,
  `satinlinie`, `blanket`, `motivlinie` ↔ Füllung `tatami`, `satinflaeche`, `muster`; Form und gemeinsame Felder bleiben
  (Handbuch S. 63/64 „You can change it at any stage“). Offene Linie → Füllung: Fehler.
- **Oberfläche:** umgesetzt – Werkzeugleiste mit **Formen** (Linie, Kreis/Oval, Rechteck, freie Form, Säule – wie die
  Design-Leiste des Originals, S. 58), Text/Monogramm, Applikation/Knopfloch; darüber **Füllung/Umriss** mit
  Stichart-Menü (Vorwahl für neue Formen, gilt auch für die Auswahl); Inspektor oben „Stichart“ und „Umrandung dazu“
  (eigene Erweiterung: Linie gleicher Form, gruppiert); Menü Einfügen nach Formen/Schrift/Besondere; schnelle Tooltips
  (`Tooltip.svelte`, 0,18 s); neue Symbole (Formen, Sticharten, E/A).

## 21.11.2026 – Gruppen und „Design einfügen“ (Test des Nutzers, Commit 08b469a)
- **Neu:** Feld `gruppe` an jedem Objekt (Schlüssel) und `gruppen` am Design `{name, herkunft: gruppiert|bild|svg,
  transform}` – „Group“ des Originals (Handbuch S. 134, ART `EmbroideryGroup`). Transformationen: je Objekt → je Gruppe
  (um die Mitte ihrer Objekte) → ganzes Design. Befehl `design_einfuegen {design, einfuegen, gruppe?}` wie „Insert
  Design“: hängt Objekte an, auf Wunsch als eine Gruppe; doppelte Namen → „Name (2)“, `aussparen` zieht mit.
- **Oberfläche:** umgesetzt – Klick wählt die ganze Gruppe (Objektliste: einzeln), ein Rahmen mit Griffen wirkt auf
  `gruppen[k].transform`, Pfeiltasten ebenso; Anordnen → Gruppieren/Gruppe auflösen (Strg+G / Strg+Umschalt+G);
  Bild/SVG-Dialog und „Design einfügen“ fügen als Gruppe ein (Häkchen „Design ersetzen“ für das alte Verhalten);
  einfacher Modus Schritt 2 mit **Elementen** (Liste, Hinzufügen, Bearbeiten: Name, Größe, Drehen, Mittig, Garn je
  Farbe, Löschen).

## 21.11.2026 – Motivlinie (4b.7, Commit 205e6be)
- **Neu:** Objektart `motivlinie` (`punkte`, `geschlossen`, `satz`, `motiv`, `groesse`, `abstand`, `spiegeln`) –
  Motiv aus einem Motivsatz entlang einer Linie, Anzahl/Verteilung wie das Original. Befehle `motive_liste` (14 Sätze)
  und `motivsatz_motive {satz}` (je Motiv Name, Länge, Höhe, Linien in mm für Vorschaubilder).
- **Programm:** Ressource `app/src-tauri/motive/` (14 ESB), in `tauri.conf.json` gebündelt; `STICK_MOTIVE` überschreibt.
- **Oberfläche:** umgesetzt – Einfügen → Motivlinie, Inspektor-Zeile „Motiv“ öffnet `MotivDialog` (Satz wählen,
  Kacheln), Felder Motivgröße/Spiegeln/Geschlossen oben, Abstand bei den Feinheiten. Knoten-Werkzeug wie beim Lauf.

## 21.11.2026 – Buchstabe je Stich (W9, Commit a393218)
- **Neu:** `design_berechnen` liefert `buchstabe` – je Stich die Nummer des Buchstabens bei Text/Computer-Schrift/
  Monogramm (1 = erster ohne Leerraum und `^`, wie `buchstaben[].nr`), 0 = kein Buchstabe.
- **Oberfläche:** umgesetzt – gewählten Text in der Vorschau noch einmal auf einen Buchstaben klicken → Buchstabe
  hervorgehoben, Inspektor-Abschnitt „Einzelne Buchstaben“ (Farbe, Größe, Drehen, Verschieben, Zurücksetzen; Liste
  der geänderten). Garn eines Objekts = Farbblock mit der Objektfarbe (`arbeit.garnVon`).

## 21.11.2026 – In Knoten umwandeln (W5-Rest, Commit 6d1c625)
- **Neu:** Befehl `in_knoten_umwandeln {design, objekt}` → neues Objekt-JSON: Kreis/Oval/Bogen werden
  `{"verbinden": [{"bezier": [p0, p1, p2, p3]}, …]}` (Knoten mit Anfassern wie im Original), Rechteck wird Eckpunkte,
  `transform` wird auf die Knoten angewandt und entfällt (Stichwinkel `winkel`, Satin-/Blanket-/Applikationsbreiten
  werden mitgeführt). Text, Monogramm, Knopfloch: Fehler mit `objekt`.
- **Kern:** Zwei Bézierstücke, die ohne Knick ineinander übergehen, bilden beim Lauf einen Kurvenknoten (keine Ecke) –
  umgewandelte Kreise sticken wie vorher.
- **Oberfläche:** umgesetzt – Knoten-Werkzeug zeigt Bézier-Knoten (□) und Anfasser (○), Knopf „In Knoten umwandeln“
  (`src/lib/knoten.ts`, `arbeit.inKnoten`).

## 21.11.2026 – Maschine in `stick-api` (Etappe E3, W10, Commit 3a464f6)
- **Neu:** Befehle `maschine_ports`, `maschine_pruefen`, `maschine_planen`, `maschine_senden`, `maschine_abbrechen`,
  `maschine_liste`, `maschine_lesen`, `gelesen_exp_speichern` über `kern(…)` (vorher eigene Tauri-Befehle der App).
- **Fehler** haben bei der Maschine `code` (`keine_verbindung`, `stickmodul`, `antwortet_nicht`,
  `zurueckgelesen_weicht_ab`, `farbtabelle`, `zu_gross`, `ausserhalb`, `abgebrochen`, `belegt`).
- **Ereignis** `maschine_fortschritt` jetzt mit `wiederholungen` (Typ `Fortschritt` in `kern.ts`).
- `maschine_planen` liefert Größen der Teile (`bytes_daten`, `bytes_icon`, `bytes_farben`) und die Garne an der Maschine
  (Garn von Hand berücksichtigt).
- **Oberfläche:** umgesetzt in E3 (Senden in Stufen, Abbrechen, Fehlerzustände, Gefahrendialog).

## 21.11.2026 – Wünsche der Oberfläche v3 (UEBERGABE §4, Etappe E0, Commit 0d56a68)
- **Geändert:** `hinweise` in `design_berechnen` und `design_pruefen` sind jetzt Objekte `{meldung, objekt, art}`
  (`art`: `feld` | `fehlende_zeichen` | `ausserhalb`) statt Text – Hinweis am Objekt markieren.
- **Neu im Ergebnis:** `begrenzung` [x0, y0, x1, y1] (Einpassen, Mittig), `ausserhalb_stiche` (Stichnummern zum
  Markieren), `daten_bytes` / `daten_grenze` (Datengröße gegen 145 426 Byte), `bloecke` je Farbblock (`objekt`,
  `objekte`, `von_hand`, `applikation` = Lagen `platzierung`/`schnittlinie`/`heften`/`abdecken` für die Anleitung
  „Stoff auflegen“, „zuschneiden“).
- **Neues Feld** `garn` an jedem Objekt: Garn von Hand (Nummer der Garnkarte); Oberfläche setzt dazu `farbe`.
- **Neue Befehle:** `alphabet_vorschau` (Umrisse eines Probetexts, Zeichenvorrat), `step_muster_liste` (Kacheln der
  Step-Muster 1–20). `alphabete_liste` liefert `min_hoehe`/`max_hoehe` (Handbuch; Zurich ohne Angabe).
- Wunsch 4 (Marke der Isacord-Karten) war schon erfüllt: `marke` = Marke der ersten Zeile („Isacord 40“).

## 21.11.2026 – Knopflöcher (ROADMAP 4b.6, Commit 7de0a07)
- **Neu:** Objektart `knopfloch` mit `typ` (9 Werte: `standard`, `standard_schmal`, `rund`, `dehnbar`, `heirloom`,
  `rundes_ende`, `auge_eckig`, `auge_rund`, `auge_spitz`), `position` (Mitte des Schlitzes), `laenge` (20 mm, 3–60),
  `winkel` (90° = senkrecht), `abstand` (Raupenabstand, ohne Angabe wie die Vorlage) – Felder in `SCHNITTSTELLE.md`.
- **Einarbeiten** („Merge Buttonhole“): Name des Knopflochs in `aussparen` einer Tatami-/Musterfläche.
- Braucht den Alphabet-Ordner (lädt `ButtonHoles.ESB` wie die Alphabete) – keine neuen Befehle.
- `design_formen`: Knopfloch liefert die Formen seiner Teile und den Mittelumriss als `loch`.
- **Oberfläche:** Werkzeug „Knopfloch einfügen“ (Klick = Schlitzmitte), Eigenschaften Typ (mit Vorschaubildern),
  Länge, Winkel (Griffe zum Drehen/Strecken), Raupenabstand im Expertenmodus; „In Fläche einarbeiten“ setzt
  `aussparen` an der Fläche darunter. Beschreibung: `FUNKTIONEN.md` §3.

## 21.11.2026 – Satin sticht „gerade quer + schräg vor“ (Messung, Commit ccd9c68)
- **Geändert:** nur die berechneten Stiche jeder Satinsäule (A und B einer Stelle auf derselben Stichlinie, wie im
  Original gemessen, `Analyse_Teil3/04` §5). Keine neuen Felder oder Befehle.
- **Oberfläche:** nichts zu tun; Stichvorschau und Stichzahl ändern sich minimal.

## 21.11.2026 – SVG einlesen (ROADMAP 4b.17, Commit a4ec447)
- **Neu:** Befehl `svg_lesen` – SVG-Datei (z. B. aus Inkscape) → neues Design. Eingabe: `pfad`, optional `breite`
  (mm), `rahmen`, `aussparen` (Standard an), `kuerzeste_verbindung` (Standard an). Ausgabe: `design`, `breite`,
  `hoehe`, `klassen` (Zahl der Objekte je Stichart), `hinweise`.
- **Oberfläche:** Menüpunkt „SVG öffnen/importieren“ (Dateiauswahl, Breite, Rahmen; Optionen im Expertenmodus),
  danach Hinweise anzeigen (Text nicht in Pfade umgewandelt, Verläufe, zu groß für den Rahmen) und das Design wie
  jedes andere bearbeiten. Beschreibung: `FUNKTIONEN.md` §2 „SVG einlesen“.
- Erzeugte Objekte nutzen `einstellungen` am Objekt (Werte der EasyStitch-Stile) – im Eigenschaften-Fenster als
  „geändert gegenüber Design“ sichtbar.

## 21.11.2026 – Werte je Objekt (ROADMAP 4b.16, Commit 61b37bf)
- **Neu:** Feld `einstellungen` an **jedem Objekt** (Aufbau wie `einstellungen` des Designs, ohne `stoff`).
  Reihenfolge: Stoff → Design → Objekt → Felder direkt am Objekt.
- **Oberfläche:** Eigenschaften-Fenster des Objekts (Expertenmodus): Werte aus dem Parameterkatalog mit Ebene
  „beide“ (`parameter_katalog`, Feld `json_objekt` = `einstellungen.…`); Standard = Wert des Designs/Stoffs, geänderte
  Werte markieren und einzeln zurücksetzen. Typ `EinstellungenJson` in `kern.ts`.

## 20.11.2026 – Schnittstelle für die Oberfläche (ROADMAP 4b.0, Commits 829a28d … 22f207c)
- **Grundlage:** alle Befehle über **einen** Tauri-Befehl `kern` (`kern/stick-api`, Einbindung im Kopf von
  `kern/stick-api/src/lib.rs`), Aufruf `kern("name", eingabe)` aus `kern/schnittstelle/kern.ts`.
- Ergebnis von `design_berechnen`: `objekt` je Stich (Auswahl/Hervorheben), `hinweise`; `design_formen`: Umrisse,
  Linien, Satinseiten, Ein-/Ausstich je Objekt zum Bearbeiten mit der Maus; Fehler als `{meldung, objekt}`.
- Neue Befehle: `garnkarte_garne`, `fuellmuster_liste`, `schriften_liste`, `parameter_katalog`, `design_schema`,
  `design_pruefen`, `design_formen`, `reihenfolge_aendern`, `ueberdeckungen`, `saeulen_vorschau`, `bild_umwandeln`.
- Design-JSON hat `version`; Auswahlwerte stehen im Schema (Listen für Auswahlfelder).

---

**Abgeglichen bis:** `e332611` (21.11.2026) – die Oberfläche v3 (`app/`, Etappen E0–E6) setzt alle Einträge bis hier um.
Offen geblieben: W9 „Buchstabe je Stich“ (Kern) und das Umwandeln „Form/Transformation → Punkte“ für das Knoten-Werkzeug (W5, Kern); siehe `ROADMAP.md` Phase 5.
