# Slotmachine (Build-Artefakte)

Dieses Repository enthält eine gebaute (bundled) Version einer kleinen Slot-Machine-Web-App.

## Projektaufbau

- `dist/index.html`: Einstiegspunkt mit dem DOM-Grundgerüst (Slot-Container, 5 Reels, Spin-Button, Autoplay-Checkbox).
- `dist/main.*.css`: Layout, responsiver Hintergrund, Reel-Darstellung, Steuerleiste und optionaler „inverted“-Modus.
- `dist/bundle.*.js`: komplette Logik (Symbolverwaltung, Reel-Animationen, Spielsteuerung inklusive Autoplay).
- `dist/*.svg`, `dist/*.jpg`: Bild-Assets für Symbole und Hintergründe.

Wichtig: Quellcode in ursprünglicher Struktur (`src/` etc.) ist hier nicht enthalten; es liegt nur das gebaute Ergebnis vor.

## Technische Kernideen

1. **DOM-Struktur + Initialisierung**
   - Die App mountet auf `#slot`.
   - Es gibt 5 Spalten (`.reel`), jeweils mit einem inneren Container für Symbolbilder.

2. **Symbole (Assets) und Caching**
   - Symbolnamen sind fest definiert (z. B. `at_at`, `death_star`, `yoda`).
   - Bilder werden per dynamischem Asset-Mapping geladen.
   - Bereits geladene Bilder werden als geklonte Nodes wiederverwendet.

3. **Animation pro Reel**
   - Pro Reel wird eine `Element.animate(...)`-Animation erzeugt.
   - Die Dauer hängt vom Reel-Index ab (`factor`), sodass rechte Reels länger laufen.
   - Während/ nach dem Spin werden alte Symbol-Nodes bereinigt.

4. **Spielorchestrierung**
   - Eine übergeordnete Klasse erstellt alle Reels und verwaltet `currentSymbols`/`nextSymbols`.
   - `spin()` erzeugt neue Zufallssymbole, startet alle Reel-Animationen parallel und feuert Start/Ende-Hooks.
   - Ist Autoplay aktiv, wird nach kurzer Verzögerung automatisch neu gespinned.

## Was Anfänger:innen lernen sollten

1. **DOM-Basics und Event Handling**
   - Zugriff per `getElementById`, Events mit `addEventListener`.
2. **Asynchrone Abläufe**
   - `Promise.all`, `Promise.race`, Timing mit `setTimeout`.
3. **Animation im Browser**
   - Web Animations API (`Element.animate`) verstehen.
4. **State-Management im Kleinen**
   - Trennung von aktuellem und nächstem Zustand (`currentSymbols` vs. `nextSymbols`).
5. **Build-Artefakte lesen**
   - Minifizierten/gebündelten Code grob interpretieren, auch ohne Original-`src`.

## Praktische nächste Schritte

- Optional ursprünglichen Quellcode ergänzen (z. B. `src/`) und den Build reproduzierbar machen.
- Gewinnlogik / Paylines ergänzen.
- Tests hinzufügen (z. B. Zufallslogik und Autoplay-Verhalten).
