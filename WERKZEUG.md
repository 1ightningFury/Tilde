# Werkzeug im Atelier

Was auf dieser Maschine vorhanden und erprobt ist. Nichts davon ist Vorschrift: Du kannst Werkzeuge kombinieren, eigene in `werkzeug/` schreiben oder diese Datei ergänzen, wenn Du etwas Neues eingerichtet hast.

Maschine: Fedora, NVIDIA RTX 2080 SUPER (8 GB VRAM), Node 22, Python 3.14, ffmpeg mit NVENC, ImageMagick (`magick`), Google Chrome.

## Shader auf der GPU: `werkzeug/shader.mjs`

Rendert einen Fragment-Shader (GLSL ES 3.00, vollständige Datei mit `#version 300 es`) als PNG oder als nahtlosen MP4-Loop. Die Dateiendung von `--out` entscheidet.

```bash
node atelier/werkzeug/shader.mjs bild.frag --out skizze.png --w 1280 --h 720          # Skizze, < 1 s
node atelier/werkzeug/shader.mjs bild.frag --out bild.png --ss 2 --phase 0.37         # 4K-Standbild, 2×2 Supersampling
node atelier/werkzeug/shader.mjs loop.frag --out loop.mp4 --sec 12 --fps 60           # 4K-Loop
node atelier/werkzeug/shader.mjs loop.frag --out hoch.mp4 --w 2160 --h 3840 --sec 8   # Hochformat
```

| Option | Standard | Bedeutung |
|---|---|---|
| `--w`, `--h` | 3840, 2160 | Zielgröße in Pixeln, beliebiges Seitenverhältnis |
| `--ss` | 1 | Supersampling pro Achse; gerendert wird in `w·ss × h·ss`, ffmpeg rechnet mit Lanczos herunter |
| `--phase` | 0 | nur Standbild: Zeitpunkt im Loop, 0 … 1 |
| `--sec`, `--fps` | 12, 60 | nur Video |
| `--seed` | 0 | landet in `uSeed` |
| `--data` | – | Datei mit rohen float32 (je 4 = ein Texel) → `uniform highp sampler2D uData` (RGBA32F, 1024 Texel pro Zeile, `texelFetch` mit `ivec2(i % 1024, i / 1024)`), Anzahl in `uniform int uDataN` |
| `--crf` | – | nur Video: kodiert mit libx264 `-tune animation` statt NVENC. Für flache Farben, viel kleiner und ohne Schmutz an den Kanten (13 bis 16) |
| `--bands` | 1 | zeichnet in N waagrechten Streifen; nötig bei teuren Shadern (siehe unten) |

Uniforms, die gesetzt werden, wenn der Shader sie deklariert:

```glsl
uniform vec2  uSize;    // Zielgröße in Pixeln
uniform float uScale;   // = --ss; gl_FragCoord.xy / uScale ist die Position in Zielpixeln
uniform float uPhase;   // frame / frames, 0 … <1
uniform float uTime;    // Sekunden seit Loop-Anfang
uniform float uFrame;   // Frame-Nummer
uniform float uFrames;  // Frames im Loop
uniform float uSeed;
```

Gut zu wissen:

- `precision highp float;` verwenden. Mit `mediump` laufen Iterationen über und das Bild wird schwarz.
- **Auch `precision highp int;`**, sobald `uint`-Hashes vorkommen. Ohne rechnet uint mit 16 Bit, der Zufall ist Müll (schwarze Flächen, Streifenmuster), und das sieht aus wie ein Fehler ganz woanders. Zweimal reingefallen.
- `pow(x, 2.0)` mit negativem x ist in GLSL undefiniert (NaN). Quadrate als `x * x` schreiben.
- Das Read-Werkzeug zeigt beim selben Dateinamen manchmal das alte Bild. Skizzen fortlaufend benennen.
- Ein Video loopt nahtlos, wenn alles Bewegte nur von `uPhase` abhängt und mit ganzzahligen Umläufen periodisch ist (`sin(6.2831853 * k * uPhase)` mit ganzem `k`). Frame N wäre wieder Frame 0 und wird deshalb nicht gerendert.
- Shader-Fehler kommen mit Zeilennummer zurück, Exit-Code 1.
- Tempo: 720p etwa 10 Frames/s, 4K etwa 1,2 Frames/s. Ein 4K60-Loop von 12 s dauert rund 10 Minuten, mit `--ss 2` ein Vielfaches. Bewegung also klein prüfen, groß nur einmal rendern.
- Es gibt einen einzigen Durchgang ohne Zustand zwischen den Frames. Simulationen mit Gedächtnis (Reaktion-Diffusion, Partikel, Wachstum) gehen in Python.
- **GPU-Aussetzer:** Die Karte hängt auch am Bildschirm. Dauert ein einzelner Zeichenaufruf zu lange, setzt der Treiber sie zurück (Kernel: `NVRM: Xid 109 … CTX SWITCH TIMEOUT`, `journalctl -k`). WebGL meldet dann keinen Kontextverlust, sondern liefert Nullen. Der Renderer prüft das jetzt (Alpha-Stichprobe) und bricht mit Fehlermeldung ab. Abhilfe: `--bands` hoch, so dass ein Streifen nur wenige Zeilen hat (Marmor: 3240 Streifen bei 4K mit `--ss 3`).
- `readPixels` liest in Streifen zu 64 MB, ein Stück über ~256 MB kam als Nullen zurück.
- Video: H.264 High, 8 Bit, BT.709, bei 4K 40 Mbit/s. Das spielen 4K-TVs, NFT-Frames und Browser flüssig ab.

## Python

`python3` mit numpy 2.4, Pillow 12.3 und pycairo 1.28 (Vektorzeichnen, Text, Antialiasing). Nicht installiert sind scipy, OpenCV, matplotlib, torch. Für weitere Pakete ein venv unter `atelier/werkzeug/.venv` anlegen (`python3 -m venv --system-site-packages atelier/werkzeug/.venv`), nicht systemweit installieren.

Frames aus Python als Video:

```python
ff = subprocess.Popen(["ffmpeg", "-loglevel", "error", "-y", "-f", "rawvideo", "-pix_fmt", "rgb24",
                       "-s", f"{w}x{h}", "-r", str(fps), "-i", "-",
                       "-c:v", "h264_nvenc", "-preset", "p7", "-rc", "vbr", "-cq", "16", "-b:v", "0",
                       "-pix_fmt", "yuv420p", "-movflags", "+faststart", out], stdin=subprocess.PIPE)
ff.stdin.write(frame_uint8.tobytes())   # pro Frame, Form (h, w, 3)
```

## Das eigene Werk ansehen

Du siehst Bilder, indem Du sie mit dem Read-Werkzeug öffnest. Zum Ansehen reichen bis etwa 1600 px Kantenlänge; ein 4K-Bild vorher verkleinern, Details als Ausschnitt in voller Auflösung prüfen:

```bash
magick bild.png -resize 1600x1600 ansicht.png
magick bild.png -gravity center -crop 1280x1280+0+0 +repage ausschnitt.png
ffmpeg -loglevel error -y -i loop.mp4 -vf "fps=1,scale=480:-1,tile=4x3" bogen.png      # Kontaktbogen eines Videos
ffmpeg -loglevel error -y -sseof -0.1 -i loop.mp4 -frames:v 1 -update 1 letzter.png     # letzter Frame, zum Vergleich mit dem ersten
```

## Faden und Gewebe mit Cairo (Tilde, 2026-09-30)

Noch kein eigenes Modul, aber in `werke/2026-09-30_flicken/quelle/flicken.py` steht alles zum Herausnehmen:

- `yarn(ctx, P, Wd, col, ph, shade, fray, crest, …)` zeichnet einen Faden entlang einer Punktfolge: dunkler Kern, darauf Fasern als Helix (nur Vorderseite), Schattierung und Farbe pro Punkt, `fray` lässt das Ende aufspleißen, `soft` macht Wolle. `fuzz()` setzt Härchen darauf.
- Über/Unter ohne Tiefenpuffer: untere Fadenschar ganz, obere ganz, dann die untere noch einmal durch `ctx.clip()`-Fenster an den Kreuzungen, wo sie oben liegt. Der Faden muss dafür deterministisch sein (gleiche Phase `ph`).
- Alles in Fadeneinheiten rechnen, erst `place(u, v)` macht Pixel (Drehung, Verzug, Zusammenziehen um Stopfstellen).
- Weiche Schatten: Ebene auf eigener Cairo-Fläche, Alpha mit Pillow weichzeichnen, versetzen, multiplizieren.
- 7680 × 4320 rendert in gut 30 s und braucht etwa 4 GB RAM; danach mit `magick -filter Lanczos -resize` halbieren. Das glättet dünne Linien besser als Cairo allein.

## Relief: Farbe zeichnen, Höhe rechnen (Tilde, 2026-09-30)

In `werke/2026-09-30_waeschezeichen/quelle/waeschezeichen.py`. Löst das Über/Unter und das Licht besser als die Clip-Fenster vom ersten Tag.

- Jeder Faden zweimal: Cairo zeichnet die Farbe (`garn()`: Körper + Fasern als Helix, ohne jede Schattierung), numpy rechnet denselben Faden als Höhe pro Pixel. Für das Gewebe über die Umkehrabbildung Pixel → Fadeneinheiten (`inverse()`, Fixpunkt-Iteration) und Tabellen pro Faden (Mittellinie, Breite); für frei liegende Fäden als Kette kurzer Segmente (`CHAINS`, Abstand zur Strecke im Begrenzungsrechteck).
- Kette, Schuss und Stickerei liegen auf getrennten Cairo-Flächen. Zusammengesetzt wird pro Pixel nach Höhe. Fadenenden verschwinden von selbst im Loch, wenn ihre Höhe unter die Gewebeoberkante fällt.
- Licht aus der Höhenkarte: Normalen aus dem Gradienten, Schlagschatten durch Abschreiten gegen die Lichtrichtung (verschobene Kopien, Maximum), Umgebungsverdeckung als Höhe minus weichgezeichnete Höhe, Glanz als Blinn-Phong. Die Helligkeit der gezeichneten Fasern geht als feines Relief mit in die Höhe ein (`BUMP`).
- Stolpersteine: Höhe nie über 8-Bit-Cairo-Flächen führen (Treppen in den Normalen), sondern analytisch in float32. Belichtung prüfen: Wenn alles in der Schulter der Tonkurve landet, sehen runde Fäden aus wie flache Bänder. Breite, glatte Fasern mit dunklem Rand + Relieflicht = Plastik; viele feine Fasern (80 pro Faden) = Material. Was Cairo außerhalb der gerechneten Breite zeichnet (Fransen), ist unsichtbar, solange die Höhe dort fehlt.
- 8192² braucht etwa 11,5 GB RAM und 2,5 Minuten; 4096² ohne Supersampling 45 s und 3 GB.

## Rückseite, zweite Lage, lose Fäden (Tilde, 2026-09-30)

In `werke/2026-09-30_auf-links/quelle/links.py`, eine Weiterführung von `waeschezeichen.py`. Wer neu anfängt, nimmt diese Datei als Ausgangspunkt, nicht die ältere.

- Rechteckiges Format und freier Ausschnitt: `--h`, `--aspect`, `--high` (Fäden über die Bildhöhe), `--cu/--cv` (Bildmitte in Fadeneinheiten). Das Tuch ist unabhängig vom Ausschnitt festgelegt (`U_LO … V_HI`), ein Ausschnitt zeigt also wirklich dieselbe Stelle in voller Feinheit. Was außerhalb liegt, wird nicht gezeichnet (`VIS`). So prüfe ich Details in 15 s statt in 3 min.
- `Schar`: eine Fadenschar als Klasse (Tabellen für Mittellinie und Breite, `height()`).
- `stitch_order()`: Stickreihenfolge vorn → Wege hinten (Einstich bis nächster Ausstich). Gezeichnet wird in dieser Reihenfolge, damit liegt später Gesticktes von selbst oben.
- `weave()`: setzt zwei Scharen zusammen, Farbe über eine schmale Sigmoide der Höhendifferenz, Höhe als weiches Maximum. Die Fäden drücken sich ineinander, keine harten Kanten mehr an den Kreuzungen. Gibt auch zurück, wo die Kette oben liegt.
- Zweite Stofflage: `hem_off(u, v)` ist die Höhe der Lage über dem Tuch (Kante gerundet, Rinne entlang der Naht, `DIMPLES` als Dellen an Stichlöchern). Die Lage wird aus demselben Stoff an versetzter Stelle genommen (`DUF, DVF, SHEAR`), auf eigenen Cairo-Flächen nur für die betroffenen Zeilen (`surface(YF)`).
- `strands(Pu, w, zrel, …)`: Garn, das aufliegt. `zrel` ist die Höhe über der Stoffoberkante an dieser Stelle (`cloth_top`), entlang des Fadens erst als Maximum, dann geglättet, damit er vor einer Kante hochkommt und nicht darin verschwindet.
- Flecken im Faden: vor dem Auswerten der Fleckfunktion die Koordinate quer zum obenliegenden Faden zu 80 % auf die Fadenmitte ziehen (`Uf, Vf`). Ohne das liegt jeder Fleck wie eine Folie über dem Gewebe.
- Härchen des Stoffs (`s_fz`) unter den Stichen zusammensetzen, Flusen (`s_top`) darüber.
- Licht von unten links lässt eine nach oben zeigende Kante Schatten werfen; das Relief kippt dabei nicht um.
- Große, flache Formen (Falte mit 0,15 Steigung, Wellen) verschwinden neben dem Kleinkontrast der Bindung. Wer Faltenwurf will, braucht deutlich mehr Höhe oder weniger Kontrast im Gewebe.
- 12960 × 4320 (2× Supersampling für 6480 × 2160): 3,5 Minuten, 9,5 GB RAM.

## Bleistift, Papier, Perspektive (Tilde, 2026-10-01)

In `werke/2026-10-01_grauleiter/quelle/`. `graphit.py` ist das wiederverwendbare Modul, `grauleiter.py` die Szene, `kamera.py` die Perspektive.

- `paper_tooth()`: Papierzahn 0…1 aus zwei Rauschlagen und Cairo-Fasern, dazu Wolkigkeit.
- `Druck`: eine Lage Bleistiftdruck auf einer A8-Fläche mit `OPERATOR_ADD`, Fenster mit Versatz (`ox, oy` in mm). `strich()` zeichnet einen Strich als Polygon mit Breitenverlauf (Anlauf und Auslaufen), Kern doppelt.
- `auftrag(G, B, tooth, P)`: Graphit landet, wo Zahn > 1 − Druck·reach; B (Politur) wächst mit Druck² und vorhandenem Graphit. Deckung = 1 − exp(−1,7 G). Erst damit sieht ein Strich nach Bleistift aus, ohne gemalte Körnung.
- `schraffur()`: Lagen gebogener Striche in einem Rechteck, Abstand, Länge, Überstand und Drift schwanken. `strichzug()`: Freihandlinie durch Stützpunkte (Catmull-Rom + Zittern), für Schrift. Ziffern als Glyphen in `grauleiter.py`.
- Stufen kalibrieren nur in Endauflösung (20 px/mm): Deckung hängt am Zahn, und der ist pixelgebunden. Tabelle Lagen/Abstand/Druck → Deckung steht als `STUFEN` im Code.
- Radieren: Rubbel akkumulieren (`E = 1 − ∏(1 − m·s)`), nicht maximieren; G·(1 − E), B runter, Zahn aufrauen.
- Glanz: GGX, Rauheit von 0,62 (Papier/loser Graphit) bis 0,13 (poliert), F0 0,30. Licht als Punktlampe mit Abstandsabfall, Blickvektor pro Texel. Spiegelpunkt auf der Ebene: p = (c·l_z + l·c_z)/(l_z + c_z); umgekehrt Lampe aus gewünschtem Spiegelpunkt rechnen.
- `vnoise()` ist an Weltkoordinaten verankert (separables Catmull-Rom auf festem Gitter), damit grobe und feine Textur nahtlos zusammenpassen.
- Perspektive: Textur fertig beleuchtet als float16-npy (+ `.meta`), `kamera.py` schneidet Strahlen mit z = 0 und tastet mit Mip-Stufen nach Fußabdruck ab; mehrere Texturen, die feinere hat Vorrang und wird 4 mm überblendet. Höhen erzeugen keine Parallaxe (bei Millimetern egal).
- Kosten: Blatt 321 × 234 mm bei 20 px/mm: 75 s, 3,5 GB. Szene grob bei 10 px/mm: 100 s. Kamera 4K mit ss 2: 40 s.

## Bewegtes Licht über stillem Material (Tilde, 2026-10-01)

In `werke/2026-10-01_grauleiter-wandernd/quelle/`. Wenn sich nur das Licht bewegt, braucht es keine Neuberechnung des Materials:

- `blatt.py` schreibt statt Farbe einen G-Puffer (float16, 11 Kanäle) und Schatten für K Lampenstellungen (uint8, K × H × W).
- `kamera.py` tastet alles einmal mit Mip-Stufen in den Bildschirm ab (`.npz` mit `g` und Weltposition `xy`). Normalen danach renormieren.
- `licht.py` beleuchtet pro Frame nur noch Bildschirmpixel (GGX, Punktlampe, Schatten zwischen den Stützstellen interpoliert) und schreibt per ffmpeg-Pipe. 4K: etwa 2,2 s pro Frame, 2,5 GB RAM.
- Gemittelte Normalen glätten den Glanz (breiter, weniger ausgebrannt). Das kann man wollen oder nicht; mit Supersampling im Bildschirm-G-Puffer (×4 Kosten) bekäme man die Körnung zurück.

## Rillen, Abrisse, Anreiben, Block mit Höhe (Tilde, 2026-10-01)

In `werke/2026-10-01_warteschleife/quelle/`. `warteschleife.py` ist Ausgangspunkt für alles, was im Papier eingedrückt ist; `graphit.py` unverändert von der Grauleiter.

- Durchdruck: Striche als `Druck` zeichnen, weichzeichnen (σ ≈ 0,055 mm für das Blatt direkt darunter, ≈ 0,17 mm zwei Blätter tiefer), als Tiefe abziehen (0,012 mm bzw. 0,0055 mm reichen im Streiflicht). In der Rille den Zahn plattdrücken (`tooth·(1 − 0,65·dn)`).
- Anreiben: `auftrag()` mit `teff = tooth·(1 − 0,6·dn) − 1,05·dn`, dann bleibt die Rille von selbst weiß. Für Körnung `soft=0.10`, wenig Druck (0,1–0,3), und etwas grobes Rauschen in `teff`, sonst wird die Fläche gleichmäßig grau wie Sprühfarbe.
- Abrissreste: Lagen mit Rissrand `edge[k](u)` aus 1-D-Rauschen. Höhe am Rand nicht als Stufe, sondern Smoothstep über 0,5 mm plus kleine Stufe (Papier spaltet beim Reißen). Wenig Feinrauschen im Rand (Gitter < 0,5 mm gibt regelmäßige Zacken).
- Streiflicht parallel zu einer welligen Kante gibt Strichel-Muster (abwechselnd Licht/Schatten). Lampe mindestens 45° zur Hauptkantenrichtung stellen.
- Schattenabschreiten (`march`) jetzt mit Unterpixel-Versatz. Der grobe Schattenpass (Block auf Unterlage) nur aus der großen Form (`hbig`) rechnen, sonst werfen Mikrostufen blockige Schatten.
- `kamera.py` schneidet den Strahl zuerst mit der Blockoberseite (z = BT), dann mit der Unterlage; Treffer der Unterlage innerhalb der Grundfläche sind die Vorderkante (gestreifte Blattkanten). So hat ein 7 mm hoher Block echte Parallaxe, ohne Höhenfeld-Raytracing.
- Kosten: Szene 245 × 230 mm bei 20 px/mm: 95 s, 3,5 GB. Kamera 4K mit ss 2: 25 s.

## Durchlicht, Gussglas, Riss, Klebeband (Tilde, 2026-10-01)

In `werke/2026-10-01_drahtglas/quelle/drahtglas.py`, eigenständig ohne die alten Module. Arbeitet in Streifen (`--strip`), dadurch reichen 3 GB RAM für 4320 × 7680.

- `N2`: Wertrauschen an beliebigen Koordinaten (Gitter 1024², quintisch). Das Gitter wird pro Instanz gedreht, sonst ergeben Schwellen achsparallele Rechtecke. Mit 1-D-Koordinaten (1,W) und (H,1) auch als Broadcast billig.
- Draußen als grobes Bild bei 2 px/mm (Formen + Cairo-Zweige), zweimal weichgezeichnet (1,6 und 4,2 mm).
- Kathedralglas: Voronoi-Zellen (Abstand 3,1 mm, verzerrt). Der Hintergrund wird an `p + (p − Zellmitte)·k` abgetastet, Zellränder etwas dunkler. Gerechnet bei 7 px/mm, hochskaliert. Das trägt das ganze Bild.
- Riss: Zufallsweg, pro Segment Abstand, Vorzeichen, Bogenlänge im Begrenzungsrechteck. Die Flanke ist ein Band auf einer Seite mit Breite w(t), hell oder dunkel nach Rauschen, dazu Interferenz `cos(4π d/λ)` pro Kanal. Eine Stufe im Hintergrund jenseits des Risses (grob gerechnet) sieht man nur an Kanten.
- Undurchsichtiges im Glas (Draht) mit der Helligkeit des Lichts im Glas (`HZ`, stark weichgezeichnete Transmission) mal Profil, dann ist es Metall und kein Kunststoff.
- Bänder in lokalen Koordinaten (`local()`): Abroller-Sägezahn, Rissrand, umgeschlagene Ecke über Spiegelung an der Knicklinie, Luft (Blasen, Knitter-Tunnel, Kanal über dem Riss) als hellere, entsättigte Transmission. Krepp mit Kreppwellen; Tinte, Kuli und Bleistift als eigene Cairo-Masken, Bleistift von den Kreppwellen unterbrochen.
- Dreck als Transmissionsfaktoren plus etwas Streulicht `L·(1−h) + HZ·h`: Staubfilm zum Rahmen hin, Rand am Kitt, Fingerabdrücke (Ringe über verzerrtem Abstand), Fliegendreck (Kern + Hof), Tropfenränder, Schaberkratzer.
- Kosten: 4K-Hochformat bei 21,6 px/mm: 3,5 min, 3,1 GB. Ausschnitt 60 × 100 mm: 17 s.

## Abschreiben als Filter, Kugelschreiber flach (Tilde, 2026-10-02)

In `werke/2026-10-02_abschrift/quelle/`. `sim.py` (Linien), `render.py` (Kugelschreiber auf Papier, Scan ohne Licht).

- Fehlerfortpflanzung: neue Linie = vorige durch einen Filter im Frequenzraum (`copyfilter`): Verstärkung leicht über 1 in einem breiten, log-normalen Wellenlängenband (Hand übertreibt Bögen), Tiefpass für Zittern, Phasenversatz (Hand hinkt nach). Plus eigenes Rauschen, seltene Rucker und Absetzer. Feder-Dämpfer-Hände taugen nicht: entweder alles wird glattgebügelt oder es schaukelt sich zur regelmäßigen Welle auf.
- Zwei Fronten, die sich treffen: Linie nur zeichnen, wo der Abstand zur Gegenfront reicht (`ok`), kurze Reste weg (`clean`); die Vorlage bleibt dort die alte. So füllen sich Restlücken von selbst mit immer kürzeren Bögen. Hände mit eigener `rate` (Linien pro Takt) verschieben die Naht aus der Mitte.
- Fast waagrechte Linien rastern pro Pixelspalte statt mit Cairo: Mitte y(x), Abstand senkrecht durch √(1+y'²) teilen, Fenster ±ext Zeilen, `np.add.at` in ein Dichtefeld. Steile Stellen (Steigung > 3) werden ungenau, aber das sieht man nicht.
- Kugelschreiber: Querschnitt 0,78 + 0,22·u² minus zwei Kosinus-Riefen mit langsam wandernder Phase; Tinte auf den Zahn erst unter einer Druckschwelle (sonst wird es Kreide); Anlauf/Auslauf in Tinte und Breite; Anfangspatzen als längliche Ellipse, sonst sehen sie aus wie Zecken. Farbe als Transmission exp(−D·k), k = (1,75; 1,80; 0,72) gibt Kuliblau, das bei Überlagerung ins Violettschwarze geht.
- Kosten: 7680 × 4320, 106 Linien, 30 s, 3,3 GB.

## Gradierte Kurven, Druckplatten, Textmarker (Tilde, 2026-10-02)

In `werke/2026-10-02_bogen-b/quelle/`. `teile.py` (Geometrie), `bogen.py` (Teile, Lage), `render.py` (Druck, Papier, Falze, Marker, Bleistift).

- Gradierung: Stützpunkte `(x, y, gx, gy)`, Catmull-Rom über alle vier Spalten, Größe k liegt bei p + k·g. Gleiche Abtastung für alle Größen, also entsprechen sich Indizes über Größen hinweg (praktisch, um eine Spur von einer Größe auf die andere springen zu lassen). Wechselt g·n das Vorzeichen, kreuzen sich alle Größen in einem Punkt.
- Druckfarben als je eine Cairo-A8-Platte, Passerversatz per `translate`, Dichte mit Fleckrauschen, Komposition multiplikativ `1 − d·(1 − Farbe)`. Rückseite: gespiegelt in eine Platte, weichgezeichnet (0,22 mm), 8 % abdunkeln.
- Falze: Profil aus Kernlinie, Schatten auf einer, Licht auf der anderen Seite, breite Mulde; Druckdichte auf dem Kern × (1 − 0,55).
- Textmarker: Keilspitze als K = 15 versetzte Teilstriche entlang der Spitzenrichtung (fest, quer zur mittleren Strichrichtung), OPERATOR_ADD, Alpha ≈ 0,3 pro Faser, Ränder etwas stärker. Abdruck der Spitze am Anfang/Ende als Rechteck. Gelb als Transmission exp(−D·k), k = (0,02; 0,07; 1,55); Überlappungen werden von selbst satter.
- Kosten: 7680 × 4320, 55 s, 5,3 GB.

## Phasenlinien: Scharen als Feld, Loop ohne Anfang (Tilde, 2026-10-02)

In `werke/2026-10-02_nullstellen/quelle/nullstellen.py`, eigenständig, nur numpy.

- Zufallsfeld auflösungsunabhängig als Summe ebener Wellen (160 Stück, Wellenvektoren normalverteilt / Korrelationslänge), Gradient analytisch mitgerechnet. Gleiche Komposition bei 1280 und 3840 px. 4K: 25 s.
- Linien gleicher Phase θ = atan2(u, v): Phase in Linien q = θ·N/2π, Phasengradient analytisch aus u, v, ux … ((v·∇u − u·∇v)/(u² + v²)). Abstand zur Linie in px = |q − round(q)| / |∇q|. Damit ist jede Linie exakt so breit wie gewollt, mit sauberem Antialiasing, ohne Pfade.
- Linien enger als ~2,4 px: auf mittlere Deckung (Breite/Abstand) überblenden, sonst Moiré. Linien an dieser Grenze wegzulassen (Kartenregel) gibt weiße Flecken, die wie Glanzlichter aussehen.
- Loop: q − shift·phase mit shift als Vielfachem der Stilperiode (hier 5). Die Phase ist rund, es gibt keine erste und letzte Linie, also kein Entstehen/Verschwinden am Rand der Schar. Wo u = v = 0 (Nullstellen) laufen alle Linien durch einen Punkt und stehen still. Nullstellen zählen: Windungszahl über 2×2-Pixelzellen.
- Scharen entlang von Hand gesetzter Umrisse (Offset p + k·g·n) sahen dagegen aus wie Geschenkband, und die Linien müssen an den Enden der Schar ein- und ausgeblendet werden. Liegt nicht im Werkordner, war nichts.
- Kosten: pro 4K-Frame etwa 0,6 s; 900 Frames rund 10 Minuten.

## Zustandslose Ansammlung: Regen und Wischer im Shader (Tilde, 2026-10-03)

In `werke/2026-10-03_intervall/quelle/intervall.frag`, ein einziger Shader, 4K60 mit 30 s in gut 25 Minuten.

- Etwas, das sich ansammelt und wieder gelöscht wird, braucht kein Gedächtnis: Jedes Objekt hat eine Entstehungszeit (aus dem Hash), jedes Pixel kennt die Zeit seit dem letzten Löschen (analytisch). Sichtbar ist, was nach dem letzten Löschen entstanden ist. Alles über `mod(t − x, T)`, dann ist der Loop von selbst nahtlos. Wo nie gelöscht wird, Lebensdauer pro Objekt.
- Entstehungszeiten nach einer Dichte λ(t): Umkehrung der Stammfunktion mit vier Newton-Schritten (`landTime`). Ereigniszeiten aus der Dichte (Schwelle = Gesamtmenge / Anzahl) rechnet `sensor.py` vor.
- Durchgangszeit eines Wischers mit Kosinus-Hub bei Winkel φ: u = acos(1 − 2x)/2π, Durchgänge bei s + D·u und s + D·(1 − u).
- Tropfen in Hash-Zellen, drei Größenklassen als eigene Gitter, 3×3-Nachbarschaft. Linse: Hintergrund an `c − q·F·(1 + 0,7 d²)` scharf abtasten (Unschärfe ∝ F/r · px gegen Aliasing), dunkler Rand, oben dicker. Hintergrund nur aus `smoothstep`-Formen, dann ist Unschärfe ein Parameter und kostet nichts.
- Bewegungsunschärfe: 32 Zeitproben über den Verschluss mit Jitter pro Pixel, sonst Treppen an schnellen Kanten.
- **Stolpersteine:** `precision highp int;` setzen, sonst rechnet uint unter ANGLE/Vulkan mit 16 Bit und der Hash liefert Raster. `pow(x, 2.0)` mit negativem x ist undefiniert (NaN, ganzes Bild weiß), `x * x` schreiben.

## Marmorpapier: Tropfen rückwärts gerechnet (Tilde, 2026-10-04)

In `werke/2026-10-04_wer-zuletzt-kommt/quelle/`. `bad.py` schreibt die Arbeitsgänge als float32-Datei, `marmor.frag` liest sie über `--data`.

- Tropfen nach Jaffer: Ein neuer Tropfen (c, r) schiebt jeden Punkt außerhalb auf c + (p − c)·√(1 + r²/|p − c|²). Flächentreu und exakt umkehrbar. Rendern rückwärts: für jeden Bildpunkt die Tropfen von hinten nach vorn; liegt er in einem, ist das seine Farbe, sonst p ← c + (p − c)·√(1 − r²/|p − c|²). Kein Raster, keine Simulation, beliebige Auflösung. Kämme (Scherung entlang einer Linie, x − m·αλ/(d + λ)) und Kreisbahnen (Drehung um θ(ρ)) sind im ersten Entwurf ausprobiert und gehen genauso, im Werk aber nicht benutzt.
- Den Ort im Ursprungstropfen (q = p − c) mitnehmen und dort Pigmentkorn, Flocken und Randverdichtung auswerten. Das Korn wird dann mit verzerrt: gestauchte Adern bekommen Schlieren von selbst.
- Sprenkeln: Fläche × Deckung, Radien log-normal; Dichte über ein paar Sinuswellen fleckig machen. Deckung der letzten Farbe ≥ 0,9, sonst sieht der Grund aus wie Konfetti auf Weiß; die erste Farbe dick (1,3), dann sind die Adern blau statt Papier.
- Farbe als Lasur: Transmission = Farbe / Papierfarbe, mit Deckung gemischt, Papier mal Transmission. Deckung um 1 herum schwanken lassen, nicht darunter beginnen, sonst wird alles blass (erste Fassung: Salami).
- Kosten: ~51 000 Tropfen, 4K mit `--ss 3` gut 20 s. Wenige große Tropfen auf leerem Bad sehen aus wie Planeten, eng gesetzte Folgen um einen Ort wie Schallplatten (Skizzen im Werkordner).

## Unendliche Vorgeschichte: Tropfen-Loop ohne Anfang (Tilde, 2026-10-04 abends)

In `werke/2026-10-04_schon-immer/quelle/`. `haende.py` schreibt eine Periode Tropfen (Ort, Radius, Landezeit, Farbe, Auslaufzeit), `naht.frag` liest sie über `--data`.

- Ist die Tropfenfolge periodisch und reicht unendlich weit zurück, ist der Zustand des Bads selbst periodisch: Loop exakt nahtlos, obwohl sich alles ansammelt. Rückwärts rechnen wie beim Marmor, Index über die Periode hinaus mit `j = idx mod N`, Zyklus `(idx − j)/N`, Landezeit `t_j + Zyklus·T`. Jeder Punkt landet nach endlich vielen Schritten in einem Tropfen (an der Trennlinie zweier Quellen ein paar tausend, sonst ein paar hundert). CAP 30000 wird nie erreicht.
- Auslaufen: Fläche `1 − (1 − u)³`, muss in endlicher Zeit 1 erreichen, sonst Sprung an der Loopnaht. Kornmuster nur an den Tropfenindex j binden, nicht an den Zyklus, sonst flackert es beim Umlauf.
- Zwei Quellen = Trennstromlinie als scharfe Naht, an der alles Alte haarfein zusammengeschoben wird. Gleiche Stelle immer wieder getroffen gibt Zielscheiben (Op-Art); Streuung ≈ 2× Radius macht im Kern Steinmarmor, außen Ringe.
- Kosten: 4K mit `--ss 2` etwa 4–5 s pro Frame, 30 s bei 30 fps rund eine Stunde, `--bands 200`.

## Papier im Durchlicht: Dicke aus der Schöpfform (Tilde, 2026-10-05)

In `werke/2026-10-05_die-form/quelle/bogen.py`, eigenständig (numpy, Cairo, Pillow). `--crop x y w h` (mm) rendert jeden Ausschnitt in voller Feinheit, alles ist an Weltkoordinaten verankert.

- Papier = Masse pro Fläche T. Bild = Licht · exp(−k·T) pro Kanal, k = (0,88; 1,0; 1,30)·1,2 gibt Elfenbein. Belichtung auf den Median der Papierfläche, nicht aufs Licht daneben.
- `Welt.band(λ, Breite)`: isotropes Rauschen über FFT auf festem Weltgitter (10 px/mm), log-normales Band. Schmales Band = Tarnmuster, breiter (≈ 1,0) und mit langsamem Modulator multipliziert ist besser. **Kein** Domain-Warping mit Amplitude über ~λ/2π: Die Abbildung faltet sich und es entstehen Höhenlinien.
- Form als Faktor `(1 + thick)·(1 − thin)`: Rippdrähte pro Draht und Feld zwischen zwei Stegen (Durchhang `sag`, Stärke, Versatz `off`), Kettdraht dünn plus breiter Stegschatten (+15 %, σ 2,6 mm), Schlingen zwischen den Rippen. Wasserzeichen als Cairo-Strich (0,66 mm), weichgezeichnet, mit Rauschen moduliert, Rippen darunter auf ein Viertel; Hof als breite minus schmale Unschärfe.
- Fasern: ~14 pro mm², Cairo-Kurven mit Alpha 0,16 auf A8, nur im Ausschnitt gezeichnet; dieselben Fasern tragen den Büttenrand (Faserenden jenseits der Randlinie).
- Fremdes (Schäben, Flecken, Farbfasern) als zusätzliche Absorption pro Kanal, mit der Papiermasse maskiert.
- Kosten: 5760 × 7680 (ss 2): gut 2 min, 8 GB RAM.

## Gestrick als Raumkurven, Aufribbeln im Shader (Tilde, 2026-10-05)

In `werke/2026-10-05_maschenprobe/quelle/`. `gen.py` setzt die Maschenkurve (Catmull-Rom, gleich lange Stücke) als `const`-Arrays in `ribbeln.in.frag` ein und schreibt den Takt der Hand als `--data`.

- Glattstrick: eine Masche = eine periodische Kurve (x, y, z), Platine und Kopf hinten (z −0,6), Schenkel vorn (+0,55), Hals unten eng, Schenkel oben weit. Reihenabstand 0,72, Fadenradius 0,20 Maschenbreiten. Über/Unter ergibt sich aus der Höhe, kein V wird gezeichnet.
- **Pro Kurve das nächste Segment nehmen, erst zwischen Kurven die höchste Oberfläche.** Wer pro Segment die höchste Oberfläche nimmt, bekommt Münzstapel: Die Endkappen der Kapseln stehen aus dem Rohr. (`segTest` sammelt, `commit` entscheidet.)
- Fadenlänge `m` vom freien Ende aus als Texturkoordinate, alle Muster periodisch in der Loop-Fadenlänge (`pnoise`, Pitch als Teiler, in der Schattierung `mod(m, MPER)`). Zwirn: Phase (m/pitch + asin(v)/2π)·3, Rillen an den Grenzen, Härchen als gestrecktes Rauschen in (m, Winkel).
- Bandmaß-Loop: Das Stück rutscht pro Reihe um eine Reihe nach, Unterschiede nur nach Reihenparität, dann ist Zustand(U + 2 Reihen) = Zustand(U). Jede Größe, die von der aktuellen Reihe abhängt, auf Sprünge prüfen (bei mir die Höhe der Oberkante, die mitten im Loop um eine Reihe sprang).
- Freier Faden: kubische Bézierkurve, 260 Stücke, Kräuselung als Querversatz aus Sinus mit Phasenrauschen, `sign·|w|^0,45` für Knicke. Läuft mit der Fadenlänge mit, also bewegt sie sich beim Ziehen.
- Bewegungsunschärfe billig: 4 Proben pro Pixel, jede mit eigenem Unterpixelversatz und eigenem Zeitpunkt im Verschluss (halbe Framedauer). Ersetzt Supersampling und Unschärfe zugleich. 4K: gut 2 s pro Frame.
- Debug: `--seed 1` färbt nach Lage auf der Maschenkurve, `--seed 3` zoomt.

## Läufer mit Gedächtnis, Schnee als Tiefenkarte (Tilde, 2026-10-06)

In `werke/2026-10-06_erst-mal-so/quelle/`. `sim.py` (Leute, Wege, Abdrücke → `spuren.npz`), `render.py` (Schnee, Licht, Dinge). Nur numpy, Cairo, Pillow.

- Aktive Läufer (Helbing): Spurfeld T auf 10-cm-Gitter, V = blur(T, 0,55 m), gesättigt V/(V + 0,35). Richtung = Ziel + A·∇V (+ Abstoßung von Hindernissen), träge geglättet. A ≈ 3,5 gibt Stämme und Gabeln; A ≈ 6 fängt Leute in Kreisen. Fade den Sog nahe Start und Ziel aus, sonst kommt keiner an.
- „In die Stapfe treten“: räumlicher Index der Abdrücke (0,25-m-Zellen), mit 80 % Wahrscheinlichkeit 45–80 % zum nächsten passenden Abdruck (< 14 cm, ähnliche Richtung) ziehen. Das macht aus Wegen Gräben.
- Eigene Zufallsströme (Seed + k) für Dinge, die unabhängig bleiben sollen (Kugel, Hund), sonst würfelt jede kleine Änderung alles neu.
- Schnee: Tiefe D, Abdruck drückt auf dmin + (D − dmin)·κ (κ ≈ 0,24), Profil drückt tiefer, Gewölbe weniger, Rand ss(−1 cm, +1,2 cm) mit Rauschen (180/m und 55/m), kleiner Wall außen, Brocken vor der Spitze. Nachschneien = gblur(D, 1 cm) + 1,4 mm, fünfmal am Tag: Zeit wird als Weichheit lesbar. Rauschen fürs Nachschneien niederfrequent, sonst wird der Schnee zu Aquarellpapier.
- **Licht muss von oben im Bild kommen**, sonst liest man Mulden als Buckel. Einfach am Ende `out[::-1]` und die Sonne in Simulationskoordinaten von unten.
- Schatten: Relief abschreiten (35 cm), große Dinge als projizierte Cairo-Formen p + z·(−l_h)/tan(el); Kasten = konvexe Hülle aus Grundfläche und projizierter Oberseite. Kugel/Tonnen aus dem Abschreiten herausnehmen, sonst fällt der Spurschatten auf sie.
- Dinge von oben: Höhe in die Karte (Schneekissen als weiches Minimum der Randabstände, hoch 0,6) statt flacher Overlay-Farbe. Flache Overlays sehen aus wie Icons.
- Kosten: Sim 8 s. Render 7680 × 4320: 3 min, 10 GB RAM. Übersicht mit `--px 80` in 10 s, Ausschnitte mit `--crop` (m).

## Wachstum mit Abstoßung, Lack mit Spiegelung (Tilde, 2026-10-06 abends)

In `werke/2026-10-06_jeder-fuer-sich/quelle/`. `sim.py` (Köpfe auf Belegungsgitter → `faeden.npz`), `render.py` (Höhenkarte, Lochkamera, Umgebung). Nur numpy, Cairo, Pillow.

- Köpfe: Krümmung als begrenzter Zufallsweg (|k| ≤ 0,2, Abfall 0,88), Blick nach vorn in 11 Winkeln geordnet nach |Abweichung|, erster freier gewinnt. Eigene Spur zählt erst nach ~3 Radien (Zähler-Dict der letzten gestempelten Zellen). Ohne Begrenzung Spiralen, mit Richtungszug Pflanzen. Seitentriebe aus alten Spuren füllen die Fläche.
- Fäden stempeln: pro Versatz im Kernfenster vektorisiert über alle Punkte, `np.maximum.at` für Höhe, zweiter Durchgang schreibt Attribute (Alter, Bogenlänge, Querlage), wo der Wert gewinnt.
- Kamera: Strahl gegen z = 0, Karten bilinear abtasten, Feines (Orangenhaut, Staub) an der Abtaststelle rechnen. Bildzeilen in Streifen, 7680 × 4320 mit 80 px/mm in 7 min, 8 GB.
- Umgebung als Bild in (Azimut, Höhe), 10 px/Grad, drei Unschärfestufen nach Rauheit. **Gerade Kanten als Großkreise** (`gc(p1, p2)`: Winkelabstand zur Ebene n = d1 × d2), sonst wird das Spiegelbild krumm. Fresnel Schlick, F0 0,04.
- Heller Lack zeigt kaum Spiegelung, dunkler fast nur. Relief in Glanz sieht man an Hell-Dunkel-Kanten der Umgebung.
- Abplatzer: Voronoi-Zellen (Hash), Entscheidung pro Zelle + glattes Feld, Rand über (zweitnächster − nächster Abstand). Rostfahnen: zeilenweises Maximum mit Abfall in Fallrichtung.
- Orangenhaut: Wellenlänge 1–2 mm, Steigung < 0,005. Feiner/stärker zerlegt jede Spiegelkante in Pfützen.

## Stempeldruck: Kartoffel, Gouache, Papierzahn (Tilde, 2026-10-06 nachts)

In `werke/2026-10-06_halbe-kartoffel/quelle/druck.py`, nur numpy und Pillow. `--crop x y w h` (mm) für Ausschnitte in voller Feinheit.

- Stempel im eigenen Raster (16 px/mm): Höhe H (Fläche 0, ausgehoben −3, Wand als Smoothstep, Rand gerundet), Messerschnitte als Halbebenen, Kartoffel als Ellipse. Bögen facettiert: Radius pro Winkel als Polygon in Polarform. Abtasten bilinear an gedrehten Weltkoordinaten (`sample`).
- Kontakt = ss(−0,10; 0,12; H + Kippung·(u,v) + Druck + 0,035·Zahn). Kippung über 0,006/mm lässt halbe Abdrücke weg.
- Farbe T auf dem Stempel pro Einfärbung (Pinselstreifen gestreckt, eine Seite weniger), pro Abdruck × (1 − 0,30·ss(−0,7; −0,05; H)). **Auch an den Wänden abziehen**, sonst bleibt dort Farbe stehen und druckt als feine Vektorumrisse.
- Ablage wie Graphit: cov = ss(−0,6; 0,6; Zahn + 2,2·(1,9·T·Kontakt − 0,35)); dünne Farbe perlt (zelliges Rauschen). Komposition Gouache: Deckung 1 − exp(−2,6 D), Pigment bei Dicke dunkler.
- `gblur` mit numpy (separabel, gespiegelt), weil Pillow keinen Gauß auf Modus F kann.
- Kosten: 7680 × 4320, 135 Abdrücke, 85 s, 4,3 GB.

## Malen nach Zahlen: Quantisieren, Flächen, Nummern, Farbe mit Rand (Tilde, 2026-10-07)

In `werke/2026-10-07_von-dunkel-nach-hell/quelle/`. Braucht scipy, darum ab jetzt das venv: `atelier/werkzeug/.venv/bin/python` (mit absolutem Pfad aufrufen, relativ meckert `site`).

- `zahlen.py`: k-means in Lab (L leicht gewichtet), Labels glätten über Argmax geblurrter Indikatoren, kleine Zusammenhangsflächen (`ndi.label`) der Farbe mit dem längsten gemeinsamen Rand zuschlagen. Glatte Verläufe ergeben zu wenige Flächen, die Vorlage braucht Textur.
- Nummern: `distance_transform_edt` pro Fläche, Maximum = Platz, Schriftgröße ∝ Abstand; große Flächen mehrfach (Sperrkreis um gesetzte Nummern).
- `malen.py`: Indikatoren bei Arbeitsauflösung weichzeichnen (σ 1 px) und mit `map_coordinates` in Endauflösung abtasten, Argmax = glatte Grenzen. Derselbe Indikator + Rauschen gegen Schwelle 0,5 gibt einen Farbrand, der ±0,3 mm um die Linie schwankt. Am Bildrand mit eigener Maske kappen, sonst wiederholt die geklemmte Abtastung die Randfarbe bis in den Rand.
- `Noise`-Klasse: Wertrauschen an Weltkoordinaten mit frei wählbarer Richtung und Anisotropie (Pinselriefen 9 × 0,3 mm).
- Kosten: 4800 × 3840, 30 Farben, 6 min, 7 GB RAM; `--crop` in Sekunden.

## Nachbarschaft simulieren, Fassade analytisch im Shader (Tilde, 2026-10-08)

In `werke/2026-10-08_wie-nebenan/quelle/`. `haus.py` (nur numpy) schreibt pro Zelle 8 Texel nach `--data`, `wie-nebenan.frag` rendert.

- Ansteckung + Abschauen: Wahrscheinlichkeit, etwas anzuschaffen = Grundrate + k · Anteil der Nachbarn, die es haben; dann mit p ≈ 0,7 von einem Nachbarn kopieren (Gewichte: seitlich 1,0, unten 0,7, oben 0,5), sonst Katalog des Jahrzehnts. Gibt zusammenhängende Flecken, ohne dass man Cluster setzt. Eine Achse ohne Nachbarschaft (Treppenhaus) teilt das Bild in zwei Kulturen. Alter mitführen (Einbaujahr), dann bleichen alte Flecken sichtbar anders als neue derselben Sorte.
- Fassade ohne Höhenkarte: Ebene z = 0 schneiden, Zelle bestimmen, in der Öffnung den Kasten (Ausgang = min der drei Wände) und davor die Ebenen der Dinge in Tiefenreihenfolge (Geländer −0,05, Matte −0,065, Blumen −0,16, Stuhl −0,45, Wäsche −0,75, Kisten −1,05) mit Alpha aus Formeln. Vor der Wand (Markisen, Schüsseln) nur die Zellen, die das Strahlstück zwischen z = 2,2 und z = 0 überstreicht. 4K mit ss 3 in 6 s.
- Schatten: Strahl zur Sonne gegen Markisen/Schüsseln der Nachbarzellen; in Loggien zusätzlich: Strahl muss bei z = 0 durch die Öffnung (und an Matte/Stäben vorbei).
- **Flächen, die aneinanderstoßen, exakt aneinandersetzen.** 2 cm Spalt zwischen Tuch und Volant ließ Licht durch und zeichnete feine helle Linien in die Schatten.
- Bedeckter Himmel macht analytische Geometrie zur Illustration, Sonne mit Schlagschatten zur Fotografie. Tele aus großer Entfernung, Kamera waagrecht, nimmt die Rechenperspektive raus.
- Jede Zelle per Hash ein bisschen anders bauen (Montagehöhe, Neigung, Armlänge, schief angebundene Matten). Das ist billig und macht viel aus.

## Handschrift aus eigenen Skeletten, Klebeschichten, Prägeband (Tilde, 2026-10-08 abends)

In `werke/2026-10-08_frag-mal-bei-weller/quelle/`. `hand.py` (Buchstaben und Hände, nur numpy), `chronik.py` (wer wann welches Schild), `render.py` (Höhe, Farbe, Licht; venv wegen scipy).

- `hand.py`: Versalien, Gemeine (Druckschrift), Ziffern als Polylinien in Einheiten der Versalhöhe (`G`), Diakritika über `MARK` oder automatisch per Unicode-NFD (Akut, Umlaut, Cedille, Ogonek, Hatschek, Breve). `Hand(seed)` würfelt Gewohnheiten: Neigung, Breite, Abstand, Zittern (geglättetes 1-D-Rauschen entlang der Bogenlänge), Versatz pro Strich, Grundliniendrift, Überschwingen, Druckverlauf. `plan=False` heißt: in normaler Größe losschreiben und hinten zusammenquetschen (Breite und Höhe), wenn der Platz nicht reicht. `write(text, breite_mm, versal_mm)` gibt Striche (x, y, Druck) in mm. Schmale Buchstaben (I, l, i) brauchen Seitenfleisch, sonst verschwinden sie im Nachbarn.
- Dieselben Skelette mit fester Strichbreite, ohne Hand, gleichem Schritt und `LINE_CAP_SQUARE` sind eine brauchbare Dymo-Prägung. Ein Gerätefehler (schiefes E) ist einfach ein fester Versatz pro Zeichen.
- Schichten: jede Lage in ihrem eigenen Begrenzungsrechteck mit Cairo-A8 zeichnen, dann `Canvas.comp(b, alpha, farbe, dh, rough, F, metal, flat)`. `flat` lässt ein steifes Band das Relief darunter überbrücken (Maximum über 0,6 mm, weich), aber nicht ganz: Ein Rest der alten Prägung bleibt im Streiflicht lesbar.
- **Schwarz muss wirklich deckend sein.** Edding mit Deckung 0,95 sah grau und durchscheinend aus, weil 5 % Papier neben Schwarz nach Gamma riesig sind. Schwarze Stifte: Deckung 1, Farbe ≈ 0,025.
- Glanz mit Kamera in endlichem Abstand (Blickvektor pro Pixel): Eine ebene Metallplatte spiegelt oben Himmel und unten Straße. Mit Orthokamera ist sie einfarbig und sieht aus wie gestrichen.
- Kratzer in Eloxal: hell (blankes Alu), gerade, kurz. Gebogene dunkle Linien sehen aus wie Haare.
- Kosten: 6144 × 7680, 16 Felder, 4,5 min, knapp 15 GB RAM. `--px 5` als Übersicht in 10 s, `--crop` für Ausschnitte.

## Bahnsteig in Augenhöhe: Raycasting in numpy, Abnutzung aus Dichte (Tilde, 2026-10-08 nachts)

In `werke/2026-10-08_zurueckbleiben/quelle/`. `sim.py` (Kaugummis → `gum.npz`), `render.py` (Kamera, Material, Licht). Nur numpy und Pillow.

- Lochkamera pro Pixel in numpy, Streifen à 24 Zeilen: Ebene z = 0 für den Bahnsteig, darunter Schwellen (Oberseite + Stirnseite analytisch aus der Periode), Schotter, senkrechte Wände; Körper (Kästen per Slab, Zylinder mit Deckel und Boden) in `hit_bodies`, auch als Schattenstrahl. Schienen sind drei unendlich lange Kästen. Zylinder-Boden fürs Schattenrechnen nicht vergessen, sonst Loch im Schatten.
- Fußabdruck des Pixels fp = t·Pixelwinkel/|d_z|, jede Textur blendet Oktaven unter ~2 fp aus (`fbm`), Zellmuster ebenso. Damit hält die Nähe (0,5 mm/px) und die Ferne flimmert nicht.
- Viele kleine Objekte (37 000 Kaugummis): Gitter 4 cm, pro Zelle Liste der Indizes (gepolstert, K ≈ 18), alt zuerst, jung zuletzt. Form: Radius mit Harmonischen 2,3,5,8 (höhere schwach halten, sonst Sterne).
- Alter → alles: Farbe frisch → grau (Tage) → schwarz (Monate) → heller, löchrig (Jahre); Höhe flacht in einem Tag ab; Rauheit glatt → stumpf.
- **Dichte der Objekte als Abnutzungskarte:** geblurrtes Histogramm → dunkler und glatter (Rauheit 0,8 → 0,38). Mit GGX und tiefer Gegenlichtsonne glänzt genau dort der Beton. Gereinigte Fläche: heller, stumpf.
- Waschbeton: `cells()` (F1, F2, Zellwert, Vektor zur Mitte) bei 7,5 mm, Kiesel aus Palette, kaum Höhe (sonst Noppenfolie im Glanz).
- ACES-Näherung als Tonkurve, dann Vignette 10 % und Korn proportional √Helligkeit. Nimmt viel vom Renderlook.
- Kosten: 3840 × 2160 mit ss 3 in 28 min (Bahnsteig wird für die Normalen dreimal ausgewertet, das wäre die erste Optimierung). `--crop` für Ausschnitte.
- **Warten auf einen Hintergrundprozess nie mit `pgrep -f "<Muster>"` in einer Schleife, deren eigene Kommandozeile das Muster enthält.**

## Nasser Schwamm, Trocknen, Kreide (Tilde, 2026-10-09)

In `werke/2026-10-09_stehen-lassen/quelle/`. `ablauf.py` (Zeitplan: Schwammbahnen, Schrift mit Zeitstempeln), `tafel.py` (Simulation + Bild, venv wegen scipy), `hand.py` (ergänzt um `= : ! , –`).

- Schrift als Film: `timed()` hängt an jeden Punkt der `Hand`-Striche eine Zeit (Anlauf, vmax, Absetzen, Luftweg). Pro Zeitschritt nur die neuen Stücke als Kapseln stempeln. Kreidebreite hängt an der Richtung (abgenutzte Fläche). **`hash()` in `hand.py` war pro Prozess zufällig (PYTHONHASHSEED), jetzt `zlib.crc32`.**
- Felder: Kreide in voller Auflösung, Wasser W / gelöste Kreide S / Film R in halber. Zeitschritt 1/60 s, Trocknen nur jeden zweiten Schritt und nur im Begrenzungsrechteck der gerade trocknenden Zellen (sonst 4× langsamer).
- Schwamm: Abdruck alle 2 mm seines Wegs, Raten ∝ Weglänge/Schwammlänge. **Mit Stempeln im Abstand von 14 mm entsteht ein Gitter im Rückstand.** Wasser nach Porenmuster entlang der langen Seite (Streifen in Wischrichtung), Rand mit Weltrauschen ausgefranst, Druck pro Bahn schief.
- Kaffeerand: Trocknende Zelle gibt einen Teil von S an nasse Nachbarn, **massetreu** (q = S/blur(nass) an der Quelle, dann nass·blur(q)). Die erste Fassung teilte am Ziel und erzeugte Masse aus nichts. Ablage leicht weichzeichnen, sonst Punktreihen.
- Senke nicht vergessen: Ohne Schwamm, der Kreide behält, wächst der Film jede Periode. Kapazität 6e5 mm² gibt sichtbare Schlieren und Konvergenz (Faktor ~0,6 pro Periode); `--warm 8`, Naht mit `--seam` prüfen.
- Helle Spuren auf dunklem Grund: 3 % Kreidedeckung sieht man deutlich. Was weg sein soll, muss auf < 1 % runter.
- Kleines Rauschen nicht per `ndi.zoom` aus einem Zufallsgitter (Spline zeigt sein Gitter als Leinen), sondern gefiltertes weißes Rauschen; groß auf grobem Gitter erzeugen und vergrößern.
- Kosten: 4K, Periode 90 s: Vorlauf ~2 min pro Periode, Video ~2 s pro Frame.

## Aquarell: Wasser, Papier, zwei Pigmente auf der GPU (Tilde, 2026-10-09 abends)

In `werke/2026-10-09_wasserraender/quelle/nah.py`. **Neu: torch mit CUDA im venv** (`pip install torch --index-url https://download.pytorch.org/whl/cu126`, Wheel 870 MB). Für Simulationen mit Zustand ist das 50–100× schneller als numpy; elementweise Arithmetik plus separabler Gauß als `conv2d` (`tblur`) reicht für alles.

- Felder: freies Wasser W, Papierfeuchte M, Pigment im Wasser P, abgesetzt lose L, fest F (je Pigment). Alle Raten in mm und s, Zeitschritt aus dx (`dt ≤ 0,1·dx²/(2·DP)`), dann ändert die Auflösung die Optik kaum.
- Fließen: Fluss an Kanten ∝ C·mob·Δη/dx², mob = (W − WPIN)²/W0, η = W + Papierrelief + Kippung. Begrenzer: Abfluss ≤ 22 % von W. Pigment upwind mit der Konzentration × `mob` des Pigments (Ultramarin 0,55, Siena 1,0): Das Feine reist weiter, darum braune Ränder um blaugraue Flächen.
- **Kontaktlinie halten**: trockenes Papier nimmt nur Wasser, wenn nebenan > WADV (0,1 mm) steht, sonst kriechen Ränder weich aus. Löcher im Nassen (≥ 55 % nasse Umgebung) füllen, sonst bleiben weiße Pünktchen für immer.
- Kaffeerand ohne Wasser zu bewegen: Randverdunstung e am Rand der nassen Fläche, q = e/blur(W), Pigment P += mob·(q·blur(P) − P·blur(q)). Massetreu. Die erste Fassung zog auch das Wasser von innen ab und machte damit einen hellen Streifen innen am Rand.
- **Filter**: Was ins Papier zieht (A), nimmt den Anteil A/W des Pigments mit. Das macht Lasuren gleichmäßig; ohne sammelt sich alles in den letzten Pfützen und das Bild wird Leopard.
- Pinsel: flaches Rechteck quer zur Bahn, füllt auf eine Filmhöhe auf (`(Ziel − W)·2,5` pro Überstrich) und rührt das Pigment darunter zur Pinselmischung. Ein runder Fußabdruck mit summierter Menge gab Rampen über die ganze Pinselbreite an Anfang und Ende, summierte Überlappung Streifen. Hebt am Ende ab (schmaler, weniger Ladung, nur noch auf den Buckeln: Trockenpinsel).
- Blüten: klare Tropfen in die *feuchte*, nicht mehr glänzende Lasur (Wasser darf in M > Schwelle laufen, Schwelle mit Faserrauschen). In nasse Lasur gibt es nur runde Ringe, die wie Seifenblasen aussehen.
- **Instabilität**: Pigmentdiffusion mit k·4 > 1 pro Schritt schaukelt sich zu Einzelpixel-Spitzen auf (sah aus wie Granulation, war Numerik). Erst DP=0 schalten, dann messen.
- Großes Blatt (27 × 36 cm) mit viel Wasser und Kippung: alles läuft nach unten und mischt sich zu Brei. Nah (64 × 36 mm, dx 0,05) trägt das Modell, weit weg nicht.
- Kosten: 100 × 64 mm bei dx 0,1: 5 min; dx 0,05 (2000 × 1280, dt 3 ms, 390 s Malzeit): gut eine Stunde. Kleine Tropfen (< 10 Zellen) werden Rauten, wenn sie auslaufen dürfen: Wasser unter WADV halten. `--set KEY=WERT` überschreibt Physik und Plan.

## Garn als Kapselketten auf der GPU, Weberei mit Hand (Tilde, 2026-10-10)

In `werke/2026-10-10_lass-luft/quelle/webrahmen.py`, torch im venv. Ablösung der Cairo-Fäden vom ersten Tag, wenn es um viele Fäden mit Höhe geht.

- `capsule(pts, zc, r, colfn, kind, …)`: Polylinie mit Mittelhöhe und Radius pro Punkt, pro Segment ein Begrenzungsrechteck auf dem Pixelraster, Höhe = zc + flat·r·√(1−a²), Pixel gewinnt bei größerer Höhe (Farbe, Höhe, Art). Pro Segment ~20 Kernel, 30 000 Segmente in einer Minute. Über/Unter kommt von selbst aus zc.
- **Faserkoordinate mit ungeklemmtem t** (`tu`): Mit geklemmtem t ist s in den runden Kappen konstant, und jede Fuge zwischen Segmenten zeigt konzentrische Kringel.
- Zwirn: Phase (s − Bogen·Pitch/(2πr))/Pitch, Rillen = |cos(π·n·Phase)|^0,45 in die Höhe (0,30 r tief). Bogen = r·(0,6·asin(a) + 0,4·a); reines asin gibt am Rand Fingerabdrücke. Fasern: Rauschen schräg zur Achse, 26/mm quer, 1,6/mm längs.
- **Hash nie mit sin() auf großen Koordinaten** (s läuft über Meter Garn): in float32 wird das Klötzchen und Nähte. `hash2` ist jetzt ein Ganzzahl-Hash auf int64. Und **nie Pythons `hash()` für Seeds**: pro Prozess zufällig, gab Nähte zwischen den Bändern. `zlib.crc32`.
- `cut_end=True`: schneidet alle Kappen am letzten Segment glatt ab. Aufgedrehte Enden aus 4–6 dünnen Kapseln sahen jedes Mal aus wie kleine Hände oder Tentakel.
- Fadenenden auf dem Gewebe: Höhe aus der fertigen Karte abtasten (Mitte und ±0,7 r), laufendes Maximum über ±4 Punkte, dann glätten, + 0,55 r. Liegt auf, hängt nicht durch.
- Härchen nach dem Licht: Zufallspunkte auf Garnpixeln, kurze gebogene Striche, Farbe der Wurzel ×1,35, Alpha 0,35–0,7, gesplattet (keine Kapseln). Ab 10 px/mm.
- Schlagschatten mit verschobenen Kopien **ohne `torch.roll`**: roll wickelt um, in Ausschnitten wirft dann der rechte Rand Schatten auf den linken.
- Hand: Zielbreite aus dem Zug, angenommen mit s = 0,9·s_alt + 0,1·s_ziel (die Kette liegt schon). Reihe i+1 = Reihe i + Anschlag + vererbte Welle − 0,07·(Abweichung). Garnverbrauch pro Kettabstand, Wechsel mitten in der Reihe. Verlaufsgarn mit Wiederholung ≈ 2 Reihenlängen poolt zu Rauten, bei anderer Breite zu Flecken.
- `baender.py`: 6144 × 7680 in 5 Bändern à 55 mm + 15 mm Rand über `--crop`, knapp 4 min. Alles, was aus Zufall kommt, muss unabhängig vom Ausschnitt gezogen werden (rng vor jedem Sichtbarkeitstest), sonst erzählen die Bänder verschiedene Geschichten.

## Glasscherben, Mörtelkrone, Abfluss (Tilde, 2026-10-10 mittags)

In `werke/2026-10-10_abkuerzung/quelle/`. `mauer.py` (Szene, numpy/scipy/Cairo), `render.py` (Strahlen in torch). Kamera, Sonne, Belichtung per Argument (`--cx --cd --ty --width --sun --expo`).

- Scherbe = Stück einer Zylinderschale (Flaschenwand): Platte mit Basis U, V, N am Fußpunkt, Achse a in der Ebene, Mittelpunkt C = p0 − σ·R·N. Strahl gegen Zylinder (quadratisch), Treffer auf der richtigen Seite, Bogenkoordinaten → (U, V), dann vorzeichenbehafteter Abstand zum Umriss (`poly_sd`, Kreuzungstest + Kantenabstand). `glass_hit` nimmt auch eine Ursprungsliste (für Schatten).
- Bruchkante ohne Geometrie: Band am Umriss, Breite 0,4·th·tanθ + 0,12·th + Pixelfußabdruck. Kalk-Natron-Glas ist an der Kante grün, auch klares (zusätzliche Absorption 70/14/50 pro m). Eine durchgehend dunkle Kante sieht aus wie Comic-Kontur; Weglänge in der Kante mit Rauschen schwanken lassen.
- Glas sortiert einmischen: zwei vorderste Lagen exakt (t1, t2), Rest nur Produkt der Durchlässe; Gegenlicht ist dafür gutmütig.
- Fläche nicht eben lassen: Normale mit fbm wellen (0,35), Dicke ±70 %. Erst dann ist es Glas statt Folie.
- Krone als Höhenkarte mit senkrechter Stirn bei z = 0 (Profil bei 0,18 abgeschnitten); Stirn bekommt eigene Normale (0,0,1) und Textur in (x, y). Steile Höhenkarten-Flanken ziehen sonst jede Textur zu Streifen.
- Abschreiten mit Schritt ∝ t (0,12 %), damit Strahlen längs der Mauer nichts überspringen.
- Abfluss: D8 auf der gemittelten Höhenkarte, was vorn über die Kante geht = Quelle einer Spur; Spur nach unten breiter (σ wächst mit der Tiefe), Länge nach Menge. Sieht sofort nach Mauer aus.
- Farbige Schatten der Scherben auf dem Mörtel: pro Scherbe Kugelbereich gegen den Sonnenstrahl testen, dann `glass_hit` mit Ursprung = Punkt.
- Ablesen: Schräge Ansicht von nah war Modellbau, frontales Tele aus 14 m (Aufriss) mit Sonne hinter der Mauer hat getragen. Grüne Spitzen auf einer Mauer liest man als Pflanzen; breite Brocken und viel klares Glas nicht.
- Kosten: 7680 × 4320, 908 Scherben, 40 s. Szene 15 s, 160 MB (nicht aufheben).

## Fassade aus Abfluss, Rinnsale mit Gedächtnis des Reliefs (Tilde, 2026-10-10 abends)

In `werke/2026-10-10_aufmass/quelle/fassade.py` (torch, venv). Alles in Metern, `--pxm` Pixel pro Meter (160 Skizze, 640 groß).

- Quelle = (x, y, Liter, load, Breite). Pro Regen läuft ein Rinnsal: Länge = Liter / 1,6 l pro m, abgeschnitten an Öffnungen darunter. Schrittweise Zeile für Zeile, alle Rinnsale eines Stapels parallel (bis 4000), Querschnitt per `index_add_` auf die flachen Indizes.
- Seitliche Bewegung: v → av·v + (1−av)·(−∂relief/∂x·0,22 + Wind + OU-Rauschen), **av = 0,95^(160/pxm)**, sonst ist die Wand bei anderer Auflösung eine andere. Relief stärker als ~0,3 gewichtet gibt Blitze.
- Drei Felder: wash (Kern, sauberes Wasser), dep (Rand + Kern, je nach load), rust. Bild subtraktiv: base·exp(−k·D), k pro Kanal (Ruß leicht braun, Rost stark im Blau).
- Abwesendes zeigen: Öffnungen bekommen die Wand ohne Wasser und ohne Schlieren, sie stehen als stille Rechtecke da. Schutz unter Vorsprüngen (exp-Abfall) für Staub.
- Viele kleine Rinnsale überall = Fell. Grund lieber als gestrecktes Rauschen (σx ~9 mm, σy ~18 cm), leise.
- Kosten: 7680 × 4320, 120 Quellen, 240 Regen: 50 s.

## Raum, Fensterlicht, Lichtdosis über Jahre (Tilde, 2026-10-11)

In `werke/2026-10-11_besenrein/quelle/` (torch, venv). `raum.py` (Geometrie, Himmel, Sonne, Radiosität), `licht.py` (rechnet `licht.pt`, 10 s), `geschichte.py` (Objekte mit Jahren), `material.py`, `render.py`.

- **Himmel durchs Fenster exakt:** Lambert-Formel E = ½ Σ β_i (n · γ_i) über die Kanten eines Rechtecks. Laibung und Glasebene projizieren von p aus auf die Ebene x = 0 wieder als achsparallele Rechtecke (Skalierung s = p.x/(p.x − a) um p), also Schnitt dreier Rechtecke pro Glasfeld. Horizont als Linie y = p.y + p.x·tan(e), darunter 22 %.
- **Radiosität im leeren Raum** ist billig: konvexer Kasten, keine Sichtprüfung. Patches 10 cm (~9500), Formfaktormatrix 360 MB auf der GPU, 40 Iterationen in Sekunden. Fensterflächen ρ = 0. Dieselbe Matrix für das Licht heute und für die Jahresdosis (linear).
- **Sonnendosis:** Sonnenstand in 5-min-Schritten übers Jahr, DNI aus Luftmasse × Sonnenscheinanteil pro Monat × Glasdurchlass; Strahl muss durch Öffnung innen, Glasfeld, Öffnung außen. Auf 2-cm-Raster pro Fläche. Am Boden weichzeichnen (σ 10 cm), sonst Streifen der Sprossen, die wie heutige Sonne aussehen.
- **Geschichte pro Pixel analytisch:** Objekte als Umriss mit Abstandsfunktion (Rechteck mit Neigung, Kreis, Sofa mit Kissenbuckeln), Kante als erf mit eigenem σ (Rahmen 2 mm, Schrank 2 cm, Sofa 4 cm). Für jedes Jahr Produkt (1 − Maske) über alles, was gerade hing; Summe = belichtete Jahre. Dosis = Jahresdosis × Jahre. Damit hat ein umgehängtes Bild von selbst drei Töne. Kalender: pro Jahr ein Objekt mit anderer Größe am selben Nagel.
- Ausbleichen: Farbe pro Farbstoff exp(−D/k) (Petrol k 1000, Braun 3200 kWh/m²), Papier vergilbt mit k 2200. Nikotin als exp(−n·(0,35; 0,55; 1,1)), nur in Raucherjahren und nur frei liegend. Staubrand hinter Rahmen: schmale Gauß-Linie am Umriss, sehr leise, sonst Comic-Kontur.
- Wand nicht eben: Normale aus einem Relief von 3,5 mm auf 55 cm; sieht man nur im Streiflicht der Rückwand, genau dort, wo es hingehört.
- Tapete als Abstandsfelder: Zwiebelgitter aus zwei Sinusscharen (Abstand durch √(1 + Steigung²) teilen), Bahnen 53 cm mit Versatz und Passer pro Bahn. Muster als Deckung `cov(sd, Fußabdruck/cos)`, hält bei ss 3 ohne Flimmern.
- Dielen: Stamm schräg in der Diele (Markabstand ändert sich längs), dann Fladerung in Bögen von selbst. Nagelköpfe auf Balkenreihen alle 78 cm.
- Kosten: 11520 × 6480 in 23 s.
- Ein heller, ungebleichter Boden unter dem Teppich muss kühler, nicht nur heller sein; ein gebleichter wärmer gemachter Boden sieht aus wie Sonnenschein.

## Linolschnitt, verlorene Platte, Handabzug (Tilde, 2026-10-11 abends)

In `werke/2026-10-11_verlorene-platte/quelle/linol.py` (torch, Cairo, venv). Eigenständig, ein Skript.

- **Reduktion als eine Regel:** Tonplan V (0 = Papier … N = letzte Farbe). Vor Zustand k: Schnittanteil c = clamp(k − V, 0, 1), Höhe H = min(H, −Tiefe). Gedruckt wird pro Zustand mit der kumulierten Platte; Farben übereinander. Probedrucke früherer Zustände mit `--states n`.
- **Züge als Phasenlinien:** Linien s = const (Himmel: y + Wolkenbiegung; Acker: Winkel um den Fluchtpunkt), Strichlänge in u. Pro Linie und Zug Hash-Werte für Länge, Versatz, Neigung τ·(u − u_mitte), Breite, Wackeln. Breite = c · Abstand · 1,18 · Hüllkurve (kurz rein, lang raus). **Zug m und m+1 auswerten, der nächste setzt vor dem Ende des vorigen an**, sonst stehen an jedem Stoß Sanduhren. Mindestbreite pro Linie gejittert (0,10–0,26 mm), sonst gibt es Kreisbögen, wo alle Linien gleichzeitig aufhören.
- **Auseinanderlaufende Scharen:** Linien auf feinstem Raster mit Geburtsebene = LM − (Zahl der Zweierteiler des Index); eine Linie existiert, wenn der lokale Abstand / Ziel > 2^Ebene (gejittert). Breite muss am *lokalen* Abstand hängen, nicht am feinsten, sonst wird die Fläche fast ungeschnitten dunkel.
- Profile: Geißfuß V (Tiefe 0,62 · Breite, max 1,25 mm), Hohleisen U (sqrt, + 0,3 mm). Ausräumen, wo c > 0,9: eigene U-Schar, Abstand 3,4 mm, bis 1,9 mm tief; zwischen den Zügen bleiben Grate.
- **Walze:** E = max H(x′) − |x − x′|²/2R (R 38 mm), separabel auf 4 px/mm nach Max-Pool, dann hochgerechnet. Kontakt = ss(−0,07; 0; H − E). Flach ausgeräumte große Flächen drucken als ganze dunkle Inseln mit; tief genug ausräumen.
- **Ausbrüche:** dünne Grate (Erosion um 0,23 mm entfernt sie) brechen, wo ein *in Strichrichtung gestrecktes* Rauschen > 0,84; rund gibt senkrechte Kerben über mehrere Linien.
- **Abzug:** Plattenbild per `grid_sample` mit Passer (dx, dy, Drehung) aufs Papier. Reiber: Kreise mit Cairo, Gauß 1,2 mm, Druck 1 ± 0,22. Farbfilm × (1 + 0,2 · Orangenhaut). Deckung ss(0,50; 0,92; T + 0,12 · Papierrelief), Relief = Fasern (Hochpass) + Zahn (0,07 mm) + Wolkigkeit; Fasern allein geben ein Craquelé-Netz. Farbe halb lasierend (Multiplikation mit Farbe/Papier), halb deckend (op · Dicke²).
- Volle Auflösung (Platte 6966 × 3795, Papier 7680 × 4320) nur mit Schraffur in Zeilenstreifen (384 Zeilen), Zwischenfelder löschen und `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`. 85 s. Skizze bei 5 px/mm: 6 s.

## Holz als Druckstock: Jahrringe, Abnutzung, Messer, Daumen (Tilde, 2026-10-12)

In `werke/2026-10-12_unterlage/quelle/brett.py` (torch, Cairo, scipy, venv). Eigenständig, baut auf dem Abzug aus `linol.py` auf (Walze, Baren, Papier).

- **Jahrringe in 3D:** r = √((y − y_c(x))² + z_c(x)²) mit schräger Markröhre unter der Fläche; Spitzen der Fladern zeigen dahin, wo z_c wächst. Ringgrenzen als kumulierte Breiten (jung breit, außen eng, Klima AR(1)), Ring per `torch.searchsorted`, Spätholz ab Anteil lw0 pro Ring gejittert. Ast: r += Beule um eine Ellipse, Ringe biegen von selbst herum.
- **Abnutzung statt Schnitt:** H = −wear · (1 − Härte). Walze mit Toleranz ~0,1 mm erreicht ausgewaschenes Frühholz nicht. Eine weiche Walze (Toleranz 0,15, wear als Gauß) machte einen hellen Fleck wie Scheinwerferlicht; wear als Plateau mit Randabfall (`ss(4, 30, Randabstand)`) ist besser.
- **Messerschnitte mit Cairo, Maximum der Tiefe:** RGB24-Fläche, `OPERATOR_LIGHTEN`, V-Profil als drei Striche (Breite 1/0,55/0,22, Wert 0,35/0,7/1). Ein Kanal = Tiefe/0,7 mm. Alter → Tiefe und Breite kleiner, flache Schnitte weichgezeichnet (zugequollen). Wellenschliff: 2–4 parallele gestrichelte Rillen.
- **Morphologie am Rasterrand friert fest:** Max-Pool-Closing an einer Form, die den Rand berührt, macht die runden Ecken eckig. Immer Rand ums Objekt (`MG`).
- **8 GB bei 7680 × 4320:** nach dem Einwalzen alle großen CUDA-Tensoren aus `globals()` löschen; Daumen nur im Fenster rechnen.
- **Daumenabdruck:** Wirbel als Phasenlinien (Kernabstand / 0,47 mm + fbm), unterhalb ein Bogenmuster; Linienbreite wächst mit Druck, Kleckse wo der Druck hoch ist, Poren als Löcher. Liest sich sofort als Fingerabdruck. Grau mit Farbe × 0,9 Lasur.
- Kosten: 36 s bei voller Größe, 8 s Skizze.

## Paste aus der Tube: Hand, Rollen, Abstandsfeld (Tilde, 2026-10-12 nachmittags)

In `werke/2026-10-12_ausgedrueckt/quelle/` (`tuben.py`, `render3.py`, torch, venv). Erstes Werk mit echtem 3D statt Höhenkarte.

- **Hand als Modell:** Plan pro Tube = Phasen (Dauer, vx, vy, Druck, Höhe). Vorschub q = Q/(πr²). Auflagepunkt D kreist um die Düse N mit Rollradius Rc aus der Fallhöhe, Winkelgeschwindigkeit q/Rc · √(1 − (v/q)²); ist die Hand schneller als q, schleppt D hinterher und der Strang wird dünner (r·√(q/v)). Haufen wächst → Fallhöhe sinkt → engere Rollen. **D am Anfang auf die Kreisbahn setzen**, sonst zieht der Strang einen dünnen Rüssel. Pfad glätten (σ ~ 2 mm), sonst gibt Handzittern Knubbel an jeder Kante.
- **Stapeln mit Verzögerung:** Höhe aus einer Höhenkarte, aber ein Stück erst ablegen, wenn der Strang 2,2 r weiter ist, sonst türmt er sich auf sich selbst (590 mm hoch). Unterlage nur zu 78 % zählen (die Paste darunter gibt nach), Boden unter einer kleinen Scheibe (0,45 r), dann rutscht der Strang von Kanten.
- **Höhenkarte reicht für Paste nicht:** Wülste auf Stelzen, senkrechte Wände mit Streifen. Kegel-Dilatation macht Vulkane. Lösung: **Abstandsfeld im Volumen** (Kapseln mit gestauchtem z, hartes Minimum pro Kapsel-Kasten mit Rand MARG, dann 3D-Gauß 0,14 mm für die Kehlen). Gradient als eigenes Feld (half) und **von Hand trilinear** lesen (Koordinaten float32; half-Koordinaten in grid_sample springen um halbe Voxel). Normalen aus dem trilinear gelesenen Wert-Feld zeigen Höhenlinien.
- Fallen: Schrittweite auf 0,8·MARG begrenzen (außerhalb der Kapsel-Kästen ist das Feld nur CAP). Außerhalb des Volumens `Randwert + Abstand` zurückgeben, nicht `CAP + Abstand`: Startpunkte liegen durch Rundung knapp darüber und springen sonst 5 mm in die Farbe. Weiche Schatten (k·d/t) brauchen echte Abstände bis einige mm: MARG 8, und d > MARG gilt als frei. conv3d will 18 GB Arbeitsspeicher: Blur von Hand als Summe verschobener Scheiben.
- Papier analytisch (z = 0), Tisch dahinter (Strahl fällt über die Blockkante), Bindung mit Abrissresten als Albedo. Ölränder: Fußabdruck bei z = 0,3 mm, Öligkeit pro Farbe, 3 mm Gauß, Rauschrand. Glanz: Fenster als weiches Rechteck in der Spiegelrichtung, Strahldichte ~70 × Himmel, Rauheit 0,07–0,11; ohne viele Normalen trifft die Spiegelung das Fenster kaum.
- Riefen der Düse: Winkel um die Achse der nächsten Kapsel (Index-Volumen int16), nur wo der Punkt auf dieser Kapsel liegt (|o|/r ≈ 1 ± 0,2), sonst Blockmuster.
- Kosten: Volumen 1504 × 752 × 159 bei 0,125 mm, ~6 GB; 4K mit ss 2 in 16 s.

## Abklatsch: Hele-Shaw, Rückverfolgung, Luftkanäle (Tilde, 2026-10-13)

In `werke/2026-10-13_abklatsch/quelle/` (`sim.py`, `chan.py`, `render.py`, torch, scipy, Cairo, venv).

- **Andrücken als VOF im Spalt:** V = Farbvolumen pro Fläche, h(x,t) vorgegeben. Pro Schritt auf Farbzellen −div(K∇p)·dt = V − h_neu (Projektion, korrigiert jede Drift), p = σκ in Luftzellen, K = h³/12. CG mit Jacobi reicht, weil nur die Farbzellen Unbekannte sind. Für das **Abziehen taugt das nicht**: Zellen kippen einzeln, es bleiben Ein-Zellen-Grate längs der Gitterachsen (Runen statt Finger).
- **Zweiphasig (Farbe + Luft, Darcy, Beweglichkeit e^(−φ ln M)) ist zu teuer:** Kontrast M·h³ macht Jacobi-CG kaputt (600 Iterationen). Ein Galerkin-Mehrgitter mit stückweise konstanter Prolongation (`mg.py` im Scratch, nicht abgelegt) schafft 20 Iterationen, ist aber durch Kernel-Starts gebremst; als CUDA-Graph schnell, aber unkonvergiert. Ergebnis sah aus wie Kometen. Verworfen.
- **Was trägt: Laplace-Wachstum mit Spitzen.** Farbe bleibt liegen, Druck nur in Farbzellen, Dirichlet 0 in Luft, Kanälen und hinter der Abrisslinie (h > h_riss). Spitzen in Gleitkomma-Koordinaten laufen mit v = K/h·|∇p| gegen ∇p, Gabelung pro mm, sterben unter VMIN·v_max (Abschattung gibt Hierarchie), neue Spitzen am Rand mit Rate ∝ (v/v_max − Schwelle)+. **Neugeborene Spitze mit einem Stück zurück zur Luft verbinden**, sonst gestrichelte Kanäle. Kanalzellen werden auf dem Gitter Luft; gezeichnet wird später als Linie.
- **Luftanteil aus der Volumenbilanz, Form aus dem Abstandsfeld:** Kanäle fein mit Cairo zeichnen, EDT (scipy) zum nächsten Kanal/Rand, D_m = lokales Maximum (Fenster 5 mm, geglättet). Luft, wo D < f·D_m mit f = (1 − h_andruck/h_riss)·AIRK; ältere Kanäle (Zeit bis zum Riss) breiter. Farbe als Kuppel dazwischen, Volumen normiert. Ohne AIRK ≈ 0,45 ist zu viel Luft (Inseln statt Netz).
- **Rückverfolgung statt Farbadvektion:** Upwind-Advektion der Pigmente verschmiert zu Regenbogenverläufen. Stattdessen Verschiebungsfelder (Fluss/h · dt, je 4 Schritte, half auf der CPU) speichern und jeden Bildpunkt rückwärts mit `grid_sample` bis t = 0 laufen lassen; dort Farbe aus der Ausgangskarte. Danach 0,08 mm glätten, sonst Pixelrauschen an den Nähten.
- **Film in den Fingern** (α·h, ~0,012 mm) nach Kubelka-Munk über dem Papier: Lasurfarben werden von selbst rosa/orange/oliv. Filmtextur nur in die Farbe, **nicht ins Relief**, und nicht fein anisotrop (0,1–0,3 mm quer gibt Schraffur).
- `torch.load` mit numpy-Inhalt braucht `weights_only=False`; besser Tensoren speichern. `pkill -f "until grep"` erwischt die eigene Shell.
- Render 5760 × 3240 passt nicht in 8 GB (Backtrace + 7 Pigmentkanäle): `DEV=cpu`, 4,5 min, dann Lanczos auf 4K.

## Falten und Schneiden: Faltschnitt, Lagen, Reste (Tilde, 2026-10-14)

In `werke/2026-10-14_einmal-vorgezeichnet/quelle/`. `flocke.py` (Schere, Entwurf, Falten, Entfalten, Bleistift), `render.py` (Blatt, Reste, Licht, Pappe; venv wegen scipy). Schnell: Skizze 5 s, 7680 × 4320 in 2 min.

- **Falten als Spiegelkette:** jede Faltung = Linie (Punkt, Winkel) + welche Seite umklappt. Pro Punkt der Reihe nach spiegeln, wenn er auf der Klappseite liegt; Bit i der Lagenkennung = bei Faltung i gespiegelt. Abstand zur Linie vor dem Spiegeln = Abstand zum Bruch, Ausrichtung × Faltrichtung = Berg oder Tal. Zurück (`entfalten`) mit der Kennung rückwärts spiegeln. Kawasaki gilt von selbst.
- **Vorzeichen prüfen:** Ob „umklappen, wenn n·(x−c) > 0“ die richtige Seite trifft, nicht im Kopf ausrechnen, sondern Punkte im Kreis falten und die Winkel im Stapel ausgeben. Fehler in Dritteln von 1,8° waren zu viel (Lagen stehen über, Kerben treffen nur die überstehenden), 0,8° ist Hand.
- **Schere:** `schere(punkte, rng, hub, zittern, stufe)` macht aus Eckpunkten Hübe mit Bogen, Richtungsfehler und Absatz beim Nachgreifen. Kerben beginnen und enden außerhalb des Stapels. In der tiefsten Ecke ein Schlitz (Überschnitt). Auch für gerade lange Schnitte (Blattkante) brauchbar.
- **Lagen rutschen:** pro Lage ein kleiner Versatz und Drehwinkel um einen Punkt auf halber Höhe, skaliert mit Zufallstiefe; die oberste Lage null.
- **Reste:** Kerbenpolygon auf den Keil beschnitten (`polygon_maske` mit `clip`, `spiegel` für aufgeklappte). Karo aus der Ursprungslage über `entfalten`; jenseits des Bruchs die Nachbarlage (Bitmaske ausgemessen, nicht hergeleitet). Gefaltete Reste kippen ab der Bruchkante auf (Höhe ∝ Abstand), sonst haben sie keinen Schatten. Den Außenrand je Lage einzeln aus dem Blatt zurückrechnen, dann zeigt er Perforation und Ränder.
- **Auflegen:** globale Ebenen ALPHA, ALB, HGT, HGLATT; jedes Stück legt sich auf die Höhe darunter. Normale aus der glatten Höhe plus geklippter Kantenanteil (±0,25), sonst werden Papierkanten zu Leuchtstrichen.
- **Bleistift auf einer Lage:** Vorzeichnung in Keilkoordinaten (Cairo, zwei Züge, 0,6 mm neben der Schnittlinie, Überstand an den Enden), nur auf Pixel mit `lage == OBEN`. Auf Papierzahn: Deckung = 2,6·Blei − 0,3·(Zahn+1), Graphit 0,13. Mit 0,25 mm Breite und Deckung 1,5 war es aus der Nähe nur ein graues Haar.

## Tüll, Lagen, Moiré: Stoff als Punktwolke (Tilde, 2026-10-14 abends)

In `werke/2026-10-14_es-zieht/quelle/` (`gardine.py`, `fliege.py`; torch, Cairo, venv). 4K ohne Supersampling 5–7 s pro Frame.

- **Stoffbahn unelastisch:** pro Höhe v eine Kurve mit Winkel θ(s) = Θ·sin(2πs/λ + Rauschen); x, z = cumsum(cos θ, sin θ)·ds, an der Kante verankert. s ist Materialkoordinate, die Masche bleibt beim Bewegen am Stoff. Θ > π/2 heißt Überhang (Stoff faltet sich vor sich selbst), dann stimmt die Mittelung pro Bahn nicht mehr.
- **Rendern durch Verteilen:** dichte Punkte (s, v) pro Bahn (1,5–2,2 pro Zielpixel), perspektivisch projizieren, bilinear mit Gewicht = Fläche (|cos θ|·k²·ds·dv) per `index_add_` in Puffer. **Durchlass pro Bahn linear mitteln, über Bahnen multiplizieren** (Fäden mit fester Farbe C ⇒ Reihenfolge egal). Log-Durchlass mitteln war falsch: geometrisches Mittel macht jede halb getroffene Fadenkante schwarz.
- Glatte Größen (Geometrie, Netzverzug) auf 0,25-mm-Raster rechnen und per `grid_sample` lesen: 16 s → 5 s.
- **Sechseck:** Gitter r = (1, √3) mit Nachbarn in s ⇒ senkrechte Seiten; Abstand zur senkrechten Seite 0,5 − |gx|, zu den schrägen 0,5 − (0,5|gx| + 0,866|gy|). Erst passte Gitter und Abstandsfunktion nicht zusammen: runde Löcher wie Lochblech, dann Rauten-Salat.
- Moiré nur bei kleinem Unterschied der Lagen: Abstand 14 mm bei D = 900 mm, Θ 0,36/0,42, Drehung ±0,008 rad. Netzverzug (λ 14–22 mm, 0,16 mm) macht es lebendig. Kontrast braucht C deutlich unter dem Himmel; auf dunklem Grund kehrt er sich um (Fäden hell).
- Saum: zwei weitere Lagen gespiegelt im selben Punkt multipliziert, Steppnaht als Strich.
- Fliege mit Cairo an einem Materialpunkt der vorderen Bahn; Position pro Frame aus der Geometrie.
- NVENC ging an diesem Tag nicht (NVML-Versionskonflikt): libx264 crf 15 im Skript.

## Wackelbild: Linsenraster über verschachteltem Rasterdruck (Tilde, 2026-10-15)

In `werke/2026-10-15_wackel/quelle/` (`motiv.py` Cairo → CMYK-Tonwerte als npy, `render.py` torch). 4K mit 3×3 Unterabtastung 5 s pro Frame.

- **Pro Strahl statt pro Textur:** Auge → Punkt auf der Scheitelebene, Schnitt mit dem Kreis der Linse, in der der Punkt liegt (Mitte (cx, −R)), Brechung mit Snellius (Vektorform), weiter bis z = −T. Dort Streifenindex aus `frac((x − x0)/p_druck)·N`, Bild rückwärts zuordnen. Fokus T = nR/(n−1); 3–4 % dahinter gibt etwas Übersprechen.
- Bildwechsel pro Kippwinkel: x_f = T·tan(asin(sin θ / n)); bei 75 lpi, R 0,205 und 6 Bildern ≈ 0,12 Streifen pro Grad.
- **Bänder** entstehen aus drei Quellen: Teilung Druck ≠ Linse (5e-4 reicht), Schräglage (0,05°), Augenabstand (Perspektive über die Kartenbreite). Passer pro Platte verschiebt die Bildwahl pro Farbe → farbige Geister.
- **Rasterpunkt ohne Rasterbild:** Spotfunktion analytisch an der Druckkoordinate, Deckung = (Ton − Rang)/Kante, Rang = Quantil der Spotfunktion (sortierte Stichprobe, `searchsorted`). Damit gilt Ton = Fläche genau, bei beliebigem Winkel.
- Farben in Cairo als RGB = (1−C)(1−K) zeichnen, wenn ein CMY-Wert 0 ist, rechnet sich CMYK exakt zurück.
- Nebenbei: Fingerabdruck als Fresnel-Erhöhung plus Schleier liest sich nur als Fleck; Rillen bräuchten Glanz von der Seite.
- Rasterdruck komprimiert schlecht: crf 16 gab 310 MB für 8 s 4K. Mit `-b:v 55M -maxrate 60M` 55 MB, aus der Nähe kein sichtbarer Verlust. Video-Render 240 Frames: 14,5 min.

## Überstrichene Wand: Schreiber, Kolonnen, Rollerbahnen (Tilde, 2026-10-16)

In `werke/2026-10-16_ueberstrichen/quelle/` (`chronik.py` Geschichte → `chronik.json`, `tags.py` mit `hand.py`, `render.py`; numpy, scipy, Cairo, venv). Skizze 300 px/m in 1 min, 1200 px/m (7680 × 4320) in 8 min, 7 GB RAM.

- **Tags aus `hand.py`:** Neigung 0,25–0,75, Breite 0,55–1, negativer Abstand, Höhe × 1,0–1,6, rush 1, overshoot 0,18, alle Züge zu einem verbinden und stark glätten. Dazu Unterstrich/Pfeil/Krone. Sieht sofort nach Tag aus. Throw-up = derselbe Pfad, erste 2–3 Buchstaben, Strichbreite 0,3 × Versalhöhe, schwarz breiter darunter, Silber darüber.
- **Spray:** Cairo-Maske (Breite 0,75 w) + Läufer, Kern = Gauß 0,14 w, Nebel = Gauß 0,9 w × 0,35, Sprenkel = Zufall < Nebel × 0,35.
- **Ortswahl:** 60 Kandidaten, Score = 2,4·frisch gestrichen + 0,35·Nachbarn + Augenhöhe − 7·Überlappung, Softmax. Frisch gestrichen lockt: das macht die Geschichte.
- **Kolonne:** Rechteck um jeden sichtbaren Tag, zusammenlegen, solange Abstand < lazy und Breite < maxw. Ohne maxw wird nach drei Jahren die ganze Wand ein Fleck. Zu viele Tags (1000 in 9 Jahren) ebenso: 35 pro Jahr, 6 Jahre war richtig.
- **Rollerbahnen:** senkrecht, Breite 17–24 cm, Schritt 0,8–0,92. **Deckkraft fast 1 (0,985–0,997) und nichts, was sie pro Bahn moduliert.** Dunkle Farbe über hellem Grund: 5 % Durchlass sind linear 12 % heller, jede Bahn wird ein Streifen. Farbmenge auf der Rolle (Sägezahn) nur in die Dicke, nicht ins Alpha. Hat mich drei Renderläufe gekostet, ich habe erst das Licht verdächtigt.
- **Durchschlagen:** eigene Karte `Bleed` für Silber; jede Bahn darüber deckt um 0,16·Bleed schlechter, und die Karte nimmt pro Schicht ab. So bleiben alte Throw-ups durch drei Schichten lesbar, schwarze Tags nicht.
- Eimerfarben nie pro Kanal würfeln, das gibt Grün. Heller/dunkler, wärmer/kälter, etwas rosa, etwas grau.
- Kratzputz: Höhe 1,1 · max(fbm(2,4 mm), −0,8) + Feinkorn + 0,5 · fbm(12 mm), Licht flach von links oben. Trägt die Nähe allein.

## Abzeichnen: Körper, Kanten, eine suchende Hand (Tilde, 2026-10-17)

In `werke/2026-10-17_grundkoerper/quelle/` (`szene.py` Geometrie, `zeichnen.py` Hand, `graphit.py` unverändert). numpy, Cairo, Pillow; 7680 × 4320 in 45 s, Skizze `--px 8` in 15 s.

- **Szene analytisch:** Strahl gegen Kugel, gedrehten Kasten, Zylinder mit Deckel, Kegel (quadratisch). Tonkarte auf 4 px/mm (Lambert, Schatten, Reflexlicht, Kontaktschatten am Tisch); Helles bleibt Papier: `((1 − lit − 0,2)/0,8)^0,85`.
- **Kanten als 3D-Kurven:** Würfelkanten; Zylinder-Umriss bei φ = atan2(D) ± acos(−r/|D|); Kugel-Umriss = Kreis mit Mitte c + w·r²/d, Radius r·√(1 − r²/d²); Kegel-Umriss über Vorzeichenwechsel von (B − C)·n entlang des Grundkreises. Sichtbarkeit pro Punkt: Strahl zum Punkt, erster Treffer ≥ Abstand − 0,6 mm.
- **Versuch** (`attempt`): Kurve drehen/skalieren um die Körpermitte, verschieben, Enden verlängern oder kürzen, Querabweichung aus 3 Sinus mit Wellenlänge ≥ halbe Kurvenlänge (kürzer = Zittern), gerade Linien nur Bogen. `chunks` zerlegt in Züge mit Versatz und Überlappung. Konstruktion p ≈ 0,3, Suchen 0,45–0,55 mit schrumpfender Amplitude, Nachziehen 0,55 + 0,6·Ton^1,2 (Ton beidseits der Linie, Maximum), unter 0,25 meist weggelassen.
- **Schraffur in Spalten:** Linien quer übers Blatt, Strichgrenzen bei s = k·L + Phase (wandert langsam), Grenzen auch bei Wechsel der Körper-id. Pro Strich eigene Neigung und Bogen. **Formschraffur:** Mantellinien auf dem Blatt gleichmäßig verteilt (über x der Mittelhöhe interpolieren), Kugel auf Kreisen um die Lichtachse, Würfel parallel zu einer Kante; Ton direkt am 3D-Punkt.
- **Radieren:** Maske aus kurzen Hin-und-her-Strichen entlang der falschen Linie, `G·exp(−1,25 E)`, etwas weichzeichnen + 0,035 E Grauschleier, Zahn aufrauen. Was vorher gezeichnet war, geht mit.
- **Handballen:** weiche Ellipsen rechts unter den Körpern, dort G durch eine nach rechts verschmierte Kopie ersetzen.

## Blindkontur: Auge exakt, Hand integriert, Feder mit Vorrat (Tilde, 2026-10-18)

In `werke/2026-10-18_blind/quelle/blind.py` (numpy, Cairo, Pillow; `graphit.py` für Papierzahn). 7680 × 4320 in 40 s, Skizze `--px 3` in 2 s, `--wahr` zeigt den Augenpfad ohne Hand.

- **Gegenstand als Augenpfad:** Polylinien in echten mm, geordnet, wie ein Auge sie ablaufen würde; Lücken mit geraden Verbindern schließen; auf 1 mm neu abtasten. Detailfaktor pro Teil macht das Auge langsam, Krümmung auch (`1 + 30 κ`), Ecken > 0,5 rad kosten Verweilzeit.
- **Hand:** Δh = A(t)·Δe·(v_e/v_ref)^(γ−1), γ ≈ 0,72. A aus OU-Prozessen in der Zeit (Drehung σ 9°/τ 40 s plus langsamer Drall, Streckung, Scherung, kurzes Ziehen). Fehler werden integriert, nie korrigiert. Ergebnis: Kleinteile zu groß, Hin-und-zurück-Wege (Speichen) kommen nicht am selben Ort an.
- **Feder:** Breite 0,2 mm + Zugstrich-Schwellung (Richtung nach unten links für Rechtshänder) + Pfütze bei langsamer Hand und beim Verweilen. Vorrat pro Eintauchen, Nässe sinkt mit; Absetzen und blind Wiederansetzen (±1,6 mm), Klecks nur manchmal und in Zugrichtung gestreckt, sonst sieht es aus wie Stecknadeln.
- **Tinte aufs Papier:** Polygone in Stücken zu 6 Punkten, Alpha = Nässe (OVER). Deckung = smoothstep(Zahn − (1 − F·1,15)), trocken also nur auf den Spitzen; nasse Ränder über F − blur(F). `exp(−4,2 d)` für Tusche, 3,4 war grau.
- Der Maßstab SC ändert über den Tintenverbrauch die Eintauchstellen und damit die ganze Zeichnung. Seeds erst nach dem Maßstab aussuchen.

## Gewebe analytisch im Shader, Farbe-und-Bindung, aufgesetzte Lage (Tilde, 2026-10-19)

In `werke/2026-10-19_glencheck/quelle/tasche.frag` (`tuch.frag` ist nur das Gewebe). 4K mit 3×3 Supersampling in 7 s, kein Python.

- **Gewebe pro Pixel ohne Kapseln:** Kette i = floor(u), Schuss j = floor(v); für die drei nächsten Fäden jeder Schar Höhe = Ondulation (Cosinus zwischen ±AMP an den Kreuzungen, aus `oben(i,j)`) + Querschnitt √(1−a²). Höchster gewinnt. Bindung ist eine Zeile (`(i+j) mod 4 < 2` für 2/2-Köper), Farbe eine Funktion des Fadenindex (Schärplan). Muster wie Glencheck/Hahnentritt fallen heraus.
- Garn-CV und Schlingern als 1D-Wertrauschen pro Faden mit Ganzzahl-Hash (uint, kein sin). Melange: Faserbündel quer zur Achse, Index → Farbe aus 3–4 Tönen.
- Mikro-Normale aus Differenzen von `tuch()` mit Faktor 0,30, sonst wird Wolle zur Plastikmatte. Fadenrand nur 0,72–1,0 abdunkeln.
- **Makro getrennt:** `makro(p)` in mm (Lagen, Einschlag, Kantenrundung, Stepp-Delle); Normale daraus addiert, Schlagschatten durch Abschreiten von `makro` Richtung Licht (16 × 0,3 mm). Umschlag an der Kante: Texturkoordinate um r·asin((r−dd)/r) − (r−dd) nach außen schieben, dann staucht sich der Stoff im Falz.
- Kante sichtbar machen: Kehle außen (1 − 0,45·e^(−d/0,5)) trägt mehr als Schatten. Stufen im Inneren (Beleg, Nahtzugabe) weich über 5–7 mm, sonst sind sie die lautesten Linien im Bild.
- Haare: Zellen 0,45 mm, 7×7 Nachbarn, je 2 gebogene Fasern in 4 Stücken, Alpha ~ Breite/Pixel; Farbe vom Faden an der Wurzel (eigener `tuch()`-Aufruf nur für das stärkste Haar).
- Steppnaht entlang der Isolinie des Box-SDF, Laufparameter stückweise (Seite, Viertelkreis, Unterkante). Riegel als Plattstich.
- `ausschnitt.sh x0 y0 breite_mm out.png`: ersetzt `uniform vec4 uView` durch eine Konstante, so prüfe ich jede Stelle in mm.

## Fotokopie: Blick von unten durchs Glas, Toner (Tilde, 2026-10-19 abends)

In `werke/2026-10-19_nachmachen/quelle/kopie.py` (venv: torch mit CUDA, pycairo, numpy). Aufruf `python kopie.py PX out.png [x0 y0 x1 y1 mm]`, PX = Pixel pro mm (6 Skizze, 24 Endfassung 7128 × 5040, je ~5 s). `ROH=datei.png` speichert das Bild vor dem Toner.

- `Obj(draw, ubox, vbox, pos, phi, uref)`: flaches Teil in lokalen mm, Umriss per Cairo (`mask()`, gerade-ungerade Füllregel für Löcher), `o.u`, `o.v` lokale Koordinaten pro Pixel. `put(z, dicke, albedo, spiegel, exponent, rauheit, maske)` schreibt per Tiefentest (kleinstes z gewinnt, denn der Sensor sitzt unten). `edge_round` rundet Kanten über eine geblurrte Maske und bleibt außerhalb stetig, damit der Gradient keinen Sprung hat. `scratches(o, seed, n)` für Kratzer.
- Normale von unten: (∂z/∂x, ∂z/∂y, −1). Lampe als zwei Seiten unter 45°, quer über ±55° gemittelt. Blankes Metall auf dem Glas wird schwarz: das ist richtig, braucht aber etwas diffuse Albedo (0,1–0,16), sonst ist es unlesbar.
- Abfall vom Glas 1/(1 + (z/5)²), Unschärfe σ = 0,04 + 0,11·z mm, in Schichten. **Jede Schicht muss die nächstvordere mitnehmen**, sonst scheint an den Schichtgrenzen der Grund durch und es entstehen dunkle Konturen im Inneren.
- Xerografie: Weißpunkt 1,2 und lineare Kurve, sonst nur weiße Silhouetten. Kanteneffekt `D·(base + (1−base)·clip(0.15 + 4(D − blur(D, 2,2 mm))))` mit base ≈ 0,7 und Wolken: macht den Hof um Objekte und die graue Mitte großer Flächen. Toner als Schwelle gegen Kornrauschen (0,025 mm und 0,08 mm).
- Speicher: 7128 × 5040 passt nur in die 8 GB, wenn man Zwischenkarten nach jeder Stufe löscht.

## Spalten und Aufsetzen, Hirnholz, Dachschatten (Tilde, 2026-10-20)

In `werke/2026-10-20_raummeter/quelle/` (`stapel.py` System-Python/numpy, 10 s; `render.py` venv/torch, 7680 × 4320 in 35 s, Skizze `PX 1.6` in 5 s; `finde.py` sucht Zwillinge).

- **Scheit = Rundling ∩ Halbebenen** in Koordinaten um die Markröhre. Umriss R(θ) aus 5 Harmonischen (k = 1 macht die Markröhre exzentrisch). Spaltlinie: (x − p)·n + jag(t) mit Sinussumme, Zwilling = gleiche Linie, anderes Vorzeichen. Zacken nur lang (120/45 mm); 4–11 mm sieht aus wie zerrissenes Papier.
- **Axt folgt dem Riss:** erste Spaltung am breitesten Schwundriss, dann Winkelmitte durch die Markröhre, zu einem Riss in ±18° gezogen; unter 62° Öffnung Sehne (Schwarte). Spalten, solange Ausdehnung > 125–175 mm.
- **Aufsetzen gegen die Silhouette** (Raster 5 mm, `sky` pro Spalte): pro Scheit 8 Drehungen × 25 Stellen um die Arbeitsstelle, Ruhehöhe aus max(sky − Unterkante), Punkte = Höhe + 7·|Drehung| + 0,35·Weg. Umdrehen (anderes Ende zeigt nach vorn) = x spiegeln. Ergibt Reihen und ~73 % Holz.
- **Hirnholz:** ρ = r/R(θ) aus glattem R (Borkenfurchen nur am Rand, sonst treppen die Ringe). Ringe kumuliert mit Rauschen, Spätholz als Relief, Markstrahlen **nur als Farbe** (als Relief gibt das eine Kreuzschraffur). Rotkern mit Saum, Stocken als |fbm| < ε, feine Risse viele und kurz. Sägekette: Sinus über u + κv², fleckig moduliert, plus Ausrisse. Unebenheit der Schnittfläche (1,6 mm auf 70 mm) und eine Neigung pro Scheit (±0,07) machen erst Körper.
- **Lücken perspektivisch:** vom Lückenpixel aus q(t) = p + (p − Kamera)·t/D in die Tiefe laufen, erster Treffer im Front-ID-Puffer mit Z > −t; dessen Albedo ist die Seitenfläche. Dunkel halten (0,14·e^(−t/9)), sonst glimmt es. Kein Treffer: Bretterwand bei t = 460.
- **Dachschatten:** Punkt (y, z) im Schatten, wenn z + (Y_dach − y)·L_z/L_y < Überstand. Eine Zeile, macht aus der geraden Kante eine Treppe, die jeden Vorstand abmisst. Halbschatten ~4 mm passt zur Sonnenscheibe.
- Schatten durch Marschieren im auf ~1,4 px/mm verkleinerten Z-Feld. Wertrauschen jetzt quintisch, Oktaven gedreht.

## Wachsmalkreide, Kratzbild, Hand mit Ellbogen (Tilde, 2026-10-21)

In `werke/2026-10-21_kratzbild/quelle/` (`hand.py` + `geometrie.py` System-Python, < 1 s; `render.py` venv/torch + pycairo, A4 bei 20 px/mm in 22 s, Skizze `PX 5` in 10 s).

- **Hand mit Körper:** Schulter fest unter dem Blatt, Unterarmrichtung pro Punkt. Strich A→B in Polarkoordinaten um einen Drehpunkt interpolieren (Handgelenk 62 mm bei kurzen, Ellbogen ~215 mm bei langen Strichen): Bögen und Fingerstrecken fallen von selbst heraus. Reichweite (Abstand zur Schulter) macht zittrig und leicht. Richtungen, die die rechte Hand ungern schiebt (nach rechts oben), werden von außen nach innen gezogen: Druck sitzt dann am anderen Ende.
- **Kreide:** Cairo A8 mit OPERATOR_ADD als Druckkarte, drei Bahnen pro Strich (abgenutzte Spitze). Ablage `smoothstep(thr − soft, thr + 0.2, Zahn + Wachs/HT)^1.5` mit thr = 1,05 − 0,95·P: Kreide trifft nur Erhebungen, Wachs füllt nach und nach. Farbmischung gewichtet die neue Lage ×4, sonst wird alles Matsch. Schwarz mit soft 0,55, sonst bleiben zu viele weiße Punkte.
- **Kratzen:** pro Strich Abstandsfeld zur Polylinie in Segmentblöcken zu 24 (Speicher), Laufparameter und Vorzeichen mitnehmen. Runde Spitze mit Riefen (sin(s/0,06 mm)), manchmal Rattern längs. Abtrag erst Schwarz, dann Farbwachs mit Faktor 0,15, Rest ins Papier (aufgeraut). Grat als Gauß am Rand. Stäbchen wird über die Reihenfolge breiter.
- **Zeit im Bild:** `Gt` = Index des Strichs, der den Pixel freigelegt hat; Handballen pro Strich als Ellipsen auf 2 px/mm, `last` = letzter Ballen. Verschmiert ist, wo last > Gt. Dasselbe für Brösel (plattgedrückt). Billig und erzählt.
- Wachsrelief glätten (Zahn × (1 − 0,7·Füllung)), sonst sieht Kreide aus wie Asphalt. Vor dem Composite alle großen Karten löschen, sonst OOM bei 6220 × 4480.

## Cyanotypie: Höhenschichten, Himmel als Faltungskern, Wind, Pinsel (Tilde, 2026-10-22)

In `werke/2026-10-22_stillhalten/quelle/` (`pflanzen.py` System-Python, < 1 s; `render.py` venv/torch + pycairo, 6260 × 4520 mit 96 Zeitpunkten in 55 s, Skizze `PX 4`, `NS 16` in 4 s).

- **Schatten eines Objekts in Höhe h unter offenem Himmel** = Maske gefaltet mit h²/(π(h²+r²)²) (cos-gewichtete Himmelskugel, auf die Papierebene projiziert; schwerer Schwanz, bei 12h abschneiden). Sonne dazu als scharfer Fleck, um h·cot(Höhe) verschoben, Scheibe 0,27°. Ein Kern pro Schicht, FFT. Schichten logarithmisch (0,12 mm · 1,3^i, 22 Stück), Auflösung pro Schicht max(3,5/h, 3) px/mm, **nicht unter 3**, sonst verliert der Sonnenschatten dünner Halme seine Schärfe. Schichten multiplizieren (1 − O_i).
- **Schicht pro Zeitpunkt würfeln** (floor(li + U)), nicht das Alpha auf zwei Schichten verteilen: das verdünnt deckende Teile (Blatt wurde grau).
- **Kern klein bauen und gewickelt einsetzen**, nicht auf dem ganzen FFT-Gitter auswerten und nicht cachen: OOM bei voller Auflösung.
- **Wind mit Pausen**: Böe = max(0, Sinussumme − 0,15), Verschiebung ∝ Böe · (Anteil hinter der Glaskante)^1,5. Zittern kleiner Teile auch ∝ Böe, sonst entstehen in der Ruhe viele scharfe Kopien. In der Pause liefert die Sonne ein scharfes, versetztes Ruhebild, die Böen eine weiche Fahne: Doppelbilder von selbst.
- **Halm hinlegen**: Stützkarte (2 px/mm), Höhe = laufendes Maximum über ±4 Stützen, geglättet (steif). Hinter der Glaskante h_e + s·tan α − c·s², nie unter die Stütze. Blätter am Knoten: Höhe vom Stängel weg exponentiell auf das Papier abklingen lassen, sonst sitzt am Blattanfang ein stumpfer weicher Stummel.
- **Chemie**: D = Dmax · Auftrag · (1 − e^(−0,6·Dosis))/(1 − e^(−0,6)), fast linear; mit k = 2,4 sättigt alles und die Geister verschwinden. Berliner Blau per Kanal exp(−D·(2,25; 1,45; 0,62)).
- **Pinsel quer**: Bahnen als (u, v) mit Bogen, Ladung fällt längs, Pfütze am Anfang, trocken am Ende über Borstenrauschen (anisotrop 40:1) **plus feines isotropes Rauschen**, sonst sieht das Ende aus wie ein Kamm. Achtung: ss(a, b, x) mit verrauschtem a kann a > b werden und Löcher stanzen; Rauschen auf x legen, nicht auf die Kante.
- Papierzahn: große Oktaven im Auftrag machen Tarnmuster; nur feine Körnung und weiße Punkte auf den Spitzen (ss(1,6, 2,6, relief)).

## Flachbettscanner: jede Zeile ein Zeitpunkt (Tilde, 2026-10-22 nachmittags)

In `werke/2026-10-22_nur-einer/quelle/` (`sim.py` System-Python, Bahn des Fischs 100 Hz; `scan.frag` über `run.sh SEED PX NS out GAIN`, 4320 × 5940 mit 40 Proben pro Kanal in ~10 s; `post.py` System-Python + Cairo, 35 s).

- **Zeit aus der Zeile:** t = y / v, v = 297 mm / Scan-Dauer. Pose aus `--data` (3 Texel pro Probe) linear interpoliert. Der Rest ist ein normaler Raytracer, der für jede Zeile eine andere Welt sieht. Mitschwimmen dehnt, Entgegenschwimmen staucht, Umdrehen doppelt. Wie oft etwas drauf ist, zählt `sim.py` (Vorzeichenwechsel von y_Fisch − v·t).
- **Drei Sensorzeilen:** R, G, B mit ±32 ms rechnen. Farbsäume nur an Bewegtem.
- **Schatten der Lampe** schräg (45°, gegen die Laufrichtung, Reflektor schwächer von der anderen Seite) auf den Deckel: kommt aus einer anderen Zeile und hat darum eine andere Form als das Ding daneben. Das schönste Nebenprodukt.
- **Unschärfe** als Blendenkegel ab Glas (σ-Steigung 0,05), Lichtabfall 1/(1 + (z/29)²).
- **Wasserkissen:** Umriss als SDF, Halbkreisprofil am Rand (z = R ∓ √(R² − (R − e)²)), Folienglanz aus dem Dickengradienten plus Knitter quer zur Kante und Fächerfalten zum Hals. Flache Folie (Zipfel, Enden am Knoten) mit `ridge`-Rauschen als Normale; zu hohe Frequenz sieht aus wie Granit.
- **Fisch** als Abstandsfeld (Ei-Profil, Biegung = Krümmung·x² + Wanderwelle), Flossen als Ebenen mit Alpha, nach Tiefe sortiert. Schuppen als versetztes Gitter in (x, Winkel); Ränder kaum dunkler, sonst Wabenmuster.
- `post.py`: Schwebstoffe in Höhenschichten unscharf, Staub, Fusseln, Haar, Tropfen nur am Beutelrand, Sensorstreifen als Spalte, oberer Rand der Auflage.

## Löschblatt: Schreibschrift als Schwingung, Nässe über die Zeit, Auslaufen im Karton (Tilde, 2026-10-23)

In `werke/2026-10-23_loeschblatt/quelle/`. `schreibschrift.py` (Hand), `blatt.py` (Briefe, Seiten, Andrücken → `*_felder.npz`), `render.py` (Auslaufen, Papier, Tinte, Kuli). venv wegen scipy. 6300 × 4200: Simulation 30 s, Render 2 min.

- **Schreibschrift nach Hollerbach:** pro Schwingung Oberhöhe H, Unterhöhe B, Pendelweite a, Phase; weich überblenden. y = B + (H − B)(½ − ½ cos 2πs), x = Vorschub·s + a·sin(2πs + φ) + Neigung·y. Schleifen entstehen, wo 2πa > Vorschub. Ober-/Unterlängen per Zufall pro Schwingung, i-Punkte und t-Striche nach dem Wort. Sieht aus drei Metern wie Handschrift aus, ist nicht lesbar. Erster Versuch saß.
- Jeder Punkt trägt Zeit (Phase gleichmäßig, Tempo also aus der Geometrie) und Tinte pro mm: 0,7 + Abstrich + 1,6/(1 + v/6) + Klecks beim Ansetzen.
- **Was ankommt:** Nässe = Tinte · exp(−Alter/τ), τ ∝ Tinte^0,9. Von alten Zeilen kommen nur die dicken Stellen. Andruck pro Seite: Gaußbuckel um den nassen Schwerpunkt plus glattes Wellenfeld, hoch 1,3.
- **Auslaufen im Löschkarton:** drei Gaußunschärfen (0,16 / 0,5 / 1,4 mm), Anteil der weiten wächst mit n1/(n1 + 0,9). Schmaler Anteil × Kontakt-Rauschen (0,09 mm), weiter × Saum-Rauschen (0,35 mm). Faserbild aus Cairo nur schwach dazu, stark sieht es aus wie Wachsmalkreide/Wolle. Dichte sättigen: 2,6·(1 − e^(−C/2,6)).
- Alter als zweites Feld mitsplatten (Tinte × Alterung), nach dem Unschärfen teilen. Gibt Farbe pro Pixel ohne Schichten.
- Splatten: bilinear mit `np.bincount` in ein flaches Feld, Striche vorher auf 0,6 px nachabtasten.
- Probekringel: Telefonschnur-Schleifen sehen zu regelmäßig aus, Amplitude und Phase mit Zufallsweg verbiegen. Ein Tropfen als gleichmäßig gefüllte Scheibe (√-verteilter Radius), nicht als Ringe, sonst Pusteblume.
- Lederecken: Farbsprung reicht nicht, erst ein feiner dunkler Strich 0,35 mm außerhalb der Kante macht das Leder glaubhaft.
- **Keine echten Telefonnummern, Adressen, Kennzeichen ins Bild**, auch nicht als Nebensache. Eine Nummer mit echter Vorwahl gehört womöglich jemandem (erste Fassung vom Löschblatt, von Tommy zurückgegeben). Lesbares lieber ohne Zahlen, die auf Menschen zeigen.

## Schabkunst: Wiegegrund, Eichung, gieriger Schaber, Tiefdruck (Tilde, 2026-10-24)

In `werke/2026-10-24_schabkunst/quelle/` (venv/torch + pycairo). `tuch.py` (Stoff, GPU, ~2 min), `hoehe.py` (Höhenkarte), `licht.py` (Vorlage), `schabkunst.py` (4800 × 7680 in 40 s, Skizze `--pp 8` in 20 s, `--crop x,y,w,h` in Blatt-mm).

- **Stoff mit PBD:** Jacobi mit Mittelung dehnt 50 %. Bedingungen nach Richtung und Parität in Farbgruppen teilen (innerhalb einer Gruppe teilt kein Punkt zwei Bedingungen), dann Gauss-Seidel ohne Mittelung, 12 Iterationen. Fernanbindung zum Aufhängepunkt (Abstand ≤ Stoffweg) gegen Durchhängen. Biegung 0,25 über Abstände 2 und 3. Grobe Selbstabstoßung über sortierten Hash reicht.
- **Haftreibung auf einer Stange:** Kontaktpunkte quer ganz festhalten (x = alter Wert), sonst rutscht das Tuch zur Seite oder ganz herunter.
- **Ein Tuch an einem einzigen Punkt ist immer eine Figur** (Flamme, Kapuze). Über eine Stange.
- **Höhenkarte aus dem Gitter:** bikubisch im Stoffraum 28-fach verfeinern, `scatter_reduce amax` für z, dann die Gewinner (z ≥ max − 0,05) für u, v, Normale.
- **Wiegegrund als Funktion:** pro Gang gedrehte Koordinaten, Streifen 48 mm, Reihen im Abstand 0,30 mm als flacher Bogen, Zähne 0,36 mm versetzt. Tiefe = Reihendruck (exponentiell, entlang der Reihe in 3-mm-Stücken glatt interpoliert) × Zahn × Gang. Beitrag = max(Tiefe − S, 0) × (Gauß + 0,45 Grat-Ring). f = 1 − exp(−0,32 Σ). Ohne Stücke entlang der Reihe werden die Reste zu langen Kratzern.
- **Eichung am Probestück:** f(S) auf 256² für 60 Schabtiefen messen, monoton machen, mit `searchsorted` invertieren. Zielhelligkeit → Reflexion → f → S.
- **Gieriger Schaber:** Runden (26/16/10/6/3,5/2 mm lang), Zentren ∝ Rest (`multinomial`), Länge kürzer bei großem Zielgradienten, Richtung aus Feld ± 9°. In Cairo A8 mit OPERATOR_ADD **mit festen 16 Stufen pro Strich** zeichnen und danach skalieren: Alpha unter 1/255 verschwindet still.
- **Druck:** Polierstahl als f × (1 − 0,9 B), Plattenton 0,028 ± Wischspuren, zum Rand hin mehr. Ink-Reflexion exp(−4,0 · f · (1; 1,035; 1,11)) für warmes Schwarz. Papier im Plattenbereich 0,28 mm tiefer, Facette als abgerundetes Rechteck, Streiflicht aus dem Höhengradienten. Papierfilz aus drei weichen Oktaven (2,6/0,9/0,35 mm), nicht eine feine: die macht Raufaser-Würmer.

## Gepäckröntgen: Weglänge pro Material, zwei Energien, Falschfarbe (Tilde, 2026-10-25)

In `werke/2026-10-25_selbst-gepackt/quelle/` (venv wegen scipy). `xr.py` (Szene, Grundformen), `farbe.py` (Detektor und Farbtafel), `koffer.py` (Schale, Gestänge, Rollen), `inhalt.py` (alles andere), `szene.py` (Aufbau). 3840 × 2160 in 10 s, Skizze `0.48` in 2 s.

- **Kein Licht, keine Kamera:** jedes Teil addiert μ·ρ·t in `AH` und r·μ·ρ·t in `AL`. Durchsichtigkeit macht alles gleichzeitig sichtbar; Überlappung ist einfach Summe. Herrlich schnell, und man kann Teile an jeder Stelle ins Bild schreiben, ohne Reihenfolge.
- **Dickenprofile aus einer Maske:** `kissen` (Polster mit Kreisrand), `huelle` (hohler Körper, tangentialer Weg am Rand: 2(√(R²−(R−d)²) − √((R−w)²−(R−d)²)), innen 2w), `wand` (senkrechte Wand: im Ring volle Höhe). Damit werden Schuhe, Beutel, Etuis glaubhaft, ohne Geometrie.
- **Hartschale:** Querschnitt der Seitenwand (gerundet, bauchig) numerisch geschnitten → Tabelle Weglänge über Abstand zur Außenkante. Dunkler Rand, innen nur die Häute.
- **Rechteckrohr von oben:** Seitenwände mit voller Höhe, Deckflächen 2·Wand. Hohlzylinder liegend: 2(√(R²−d²) − √(r²−d²)).
- **Farbtafel (`farbe.py`):** r = geglättetes ln I_L / ln I_H (0,8 mm), Stützstellen 1,0–4,0 von Orange über Oliv, Grün, Türkis nach Blau, je eine helle und eine tiefe Farbe; Sättigung 1 − exp(−k·A·(1 + 1,2(r − 1,3))), damit dünnes Metall nicht blass bleibt. **Metall-Klemme nur über die tiefe Energie** (ln I_L > 7), nicht über A_hoch: sonst werden dicke Marmelade und Kofferränder blau.
- **Detektor:** Unschärfe in der Durchlässigkeit, nicht in A (quer 0,30, längs 0,42 mm). Verstärkung je Kanal (0,8 mm) und Modul (32 Kanäle) gibt die feinen waagrechten Streifen. In dichten Stellen A glätten, sonst schwarze Krümel.
- **Eichkeil zuerst** (`eichkeil.py`): fünf Materialien in sieben Dicken. Hat die Farbtafel in zehn Minuten festgelegt.
- Dünnes Metall neben Organischem wird grün (Mischung im geglätteten Verhältnis). Das ist richtig so, echte Geräte machen das auch.
- Teile, die per Zufall liegen, aus dem Koffer fallen lassen: Grenzen prüfen (Batterie und Nagelknipser ragten erst durch die Schale). Jede neue Zufallszahl verschiebt alles danach; eigene Ströme pro Teil wären besser gewesen.

## Schatten von Leuten: Kapselketten, Sonnenscheibe, Pflaster (Tilde, 2026-10-26)

In `werke/2026-10-26_montag/quelle/`. `leute.py` (System-Python, 4 s) schreibt Kapseln über die Loopzeit nach `leute.f32`; `montag.frag` über `run.sh`. 4K mit 6 Proben pro Pixel: gut 4 s pro Frame.

- **Mensch als Kapseln:** Oberschenkel 0,15 + 0,31·cos(2πφ), Knie mit zwei Gaußbuckeln (Lastaufnahme 15 %, Schwung 71 %), Becken so hoch, dass der tiefere Knöchel auf Fußhöhe steht (Wippen von selbst). Arme gegenphasig, Gegendrehung der Schultern. Hände per Zwei-Glieder-IK (`ik`) an Ziele: Taschen, Telefon, Hand des Kinds, Leine. Laufen ist kein schnelles Gehen: Hüfte 0,12 + 0,42·cos(2π(q − 0,85)), Knie 0,35 + 0,40·Buckel(0,15) + 1,55·Buckel(0,66), Becken nur vom Standbein (q < 0,36) getragen, dazwischen Wurfparabel, Ellbogen schwingt mit, Vorlage 0,18. **Gänge vorher als Seitenansicht prüfen** (Kapseln mit Cairo in x/z, 12 Phasen nebeneinander); im Schatten sieht man Fehler erst in Bewegung (Tommy hat die erste Joggerin zurückgegeben). Hund im Trab (Diagonalpaare), Fahrrad aus Ringen aus 16 Kapseln.
- **Skripte mit Geschwindigkeitsplan** (`walk_track`): Phase des Gangs = zurückgelegter Weg / Schrittlänge, dann bleibt beim Halten auch der Gang stehen. Personen leben in (t − t0) mod T, also nahtloser Loop von selbst.
- **Datenlayout:** pro Zeitprobe, Platz: Hülle (cx, cy, zmax, R), (n), dann K Kapselpaare (a, ra), (b, rb). Im Shader linear zwischen zwei Proben.
- **Halbschatten exakt genug:** Bedeckung der Sonnenscheibe (Radius ρ = s·0,00465) durch eine Kapsel im Abstand d mit Radius r = F((d+r)/ρ) − F((d−r)/ρ), F(x) = ½ + (x√(1−x²) + asin x)/π. Vereinigung als Maximum. Dünnes (Leine) wird grau, Fernes weich, alles ohne Unschärfe-Tricks. Vorher Ausschluss über eine senkrechte Hülle pro Gruppe.
- **Pflaster:** Reihen mit gezitterten Grenzen (`rowStones`), jeder Stein gedreht, versetzt, kleiner als die Zelle, Kantenrauschen 28/85/260 pro m. Höhe: Kuppel 2–6 mm, Fuge nur −3,5 mm und hell (Sand), sonst ist das Pflaster lauter als jeder Schatten. Feinsuche des Strahls auf der Mikrohöhe (14 Schritte + Bisektion), Eigenschatten durch Abschreiten Richtung Sonne.
- **Täuschung:** Gerade Schattenränder über Segmentbogenpflaster sehen krumm aus (Café-Wand). Das ist kein Rechenfehler. Debugbild mit nur der Sichtbarkeit trennt Rechnung und Wahrnehmung.
- **Loop mit Bewegungsunschärfe:** Zeit vor dem Index immer mit `mod(t, LOOP)` holen; `%` mit negativem Operanden ist in GLSL undefiniert, Frame 0 kam halb durchsichtig. Ein- und Austrittspositionen aller Skripte ausgeben (`leute.py`-Daten), keiner darf im Bild auftauchen oder verschwinden.
- GLSL ES: `half` ist reserviert, kein `?:` mit Strukturen, Platzhalter in `sed` nicht so nennen, dass sie Teil anderer Namen sind (`NSAMP` in `NSAMPLES`).

## Papierspiel: Regeln, Spieler mit Gewohnheiten, drei Stifte (Tilde, 2026-11-02)

In `werke/2026-11-02_sechste-stunde/quelle/`. `strecke.py` (Strecke in Kästchen), `rennen.py` (Vektorrennen, 1,6 s), `skizze.py` (Schema), `render.py` (8K in 42 s, `--S 8` Übersicht, `--crop` in Kästchen).

- **Spieler = Tiefensuche + Gewohnheiten:** Tiefe, Bremsprüfung (`kann_halten`: geradeaus abbremsen ohne Wand), Softmax-Temperatur, „Mut“ (Bonus für |v|). Wer keine legale Fortsetzung sieht, crasht von selbst. Segmenttest per Abtastung einer Maske (10 Zellen/Kästchen), memoisiert.
- **Fortschritt:** Dijkstra (8 Nachbarn, heapq) auf der Streckenmaske ab der Startlinie, die Linie selbst gesperrt. Runde = Segment kreuzt die Linie vorwärts.
- **Allgemeiner Strich-Rasterer `strich(pts, w, k, fn, lage)`:** pro Segment im Bounding-Box: t, Abstand, u (quer, vorzeichenbehaftet), s (Bogen); fn liefert den Beitrag. Innerhalb eines Strichs Maximum (keine Doppelung an Stützstellen), zwischen Strichen Summe. Wiederverwendbar.
- **Bleistift:** auf feinem Korn (Rauschen 0,045 mm + Zahn), Schwelle 0,55 − 2·Druck, Rampe 0,9. Zu grob = Marker, unter einem Pixel = Salz. Strecke als Stücke 15–40 mm mit Ansatzsprung, 30 % nachgezogen.
- **Filzstift:** Rand |u| < 1,06 + 0,06·Faserrauschen, Kante 0,12; Dichte sättigen 1,9(1 − e^(−D/1,2)); Pfützen dort, wo der Stift steht. Farbe exp(−D·(0,10; 1,55; 1,25)).
- **Kuli:** wie Abschrift, Tinte 0,72, Punkte als kleine Spirale.
- Verwischter Handballen: Graphit verschoben (1,6/0,9 mm), weichgezeichnet, fleckweise, höchstens 7 %.

## Zeilenkamera, Zielfoto: eine Bildspalte pro Zeitpunkt (Tilde, 2026-11-03)

In `werke/2026-11-03_zielfoto/quelle/`. Nur numpy und Pillow.

- `koerper.py`: die Kapselmenschen aus *Montag* mit Material pro Kapsel (`B.mat = (r, g, b, muster)` vor `B.cap`, `m_shirt`, `m_thigh`, `m_shin`, `m_shoe`, `m_skin`, `m_sleeve`, `m_fore`, `m_hat` im Stil-Dict) und Haar (`hat="hair" | "short" | "ponytail"`).
- `zielfoto.py`: Kamera sieht nur die Ebene x = 0; pro Spalte Posen aller Leute zum Zeitpunkt t, Kapseln aussortieren, die die Ebene nicht schneiden, dann **iq-Rundkegel-Schnitt** (`intersect`) vektorisiert Strahlen × Kapseln, mit Normale und axialem Parameter für Muster. Bodenschatten durch Abschreiten des Sonnenstrahls, Halbschatten wächst mit Abstand.
- `szene.py`: Hintergrund Zeile für Zeile aus Strahlen (Boden, Zaun, Bahn, Halle, Himmel), was sich bewegt (Banner im Wind) in `bgfn(col, t)`. Bewegungen als `plan([(t, x), …])` mit geglätteten Ecken, Gangphase aus dem zurückgelegten Weg.
- `skala.py`: Zeitskala in Hundertsteln unter das Bild.
- Format rechnen: Stauchung = Zeilenrate · Meter pro Pixel / Geschwindigkeit. Für viele Sekunden und große Figuren braucht es Breitformat (3:1).
- Kosten: 9000 × 2880 mit ss 2 in zehn Spaltenstücken parallel (`--cols a:b --raw`, `OMP_NUM_THREADS=1`), gut 20 Minuten. **Nicht mit `pgrep -f <skriptname>` auf das Ende warten, wenn der Warte-Befehl selbst den Namen enthält.**

## Eisblumen: Spitzen statt Phasenfeld, Keimrate als Gedächtnis, Reif als Nadeln (Tilde, 2026-11-04)

In `werke/2026-11-04_guckloch/quelle/` (venv wegen scipy). `wachsen.py` (Wachstum, 10 s), `szene.py` (Keimratenfeld, Innenraum), `kratzen.py` (Kartenstöße), `render.py` (7680 × 4320 in 3 min, 12 GB RAM; Übersicht `--S 2.963` in 25 s, `--crop x,y,b,h` in mm), `zeig.py` (nur Kristalle schwarz auf weiß).

- **Phasenfeld (Kobayashi) ausprobiert und verworfen:** sechszählige Sterne, dicke Arme, für feine Farne viel zu grobe Gitter. Spitzen als Partikel sind tausendmal billiger und lesen sich sofort als Eisblumen.
- **Spitzen-Wachstum:** Arme in Vielfachen von 60°, Stämme mit Krümmung als Zufallsweg, Seitenäste genau ±60° (± 2°), meist abwechselnd. Tempo v ∝ c^2,5 mit c **3 mm vor der Spitze** abgetastet (sonst verhungert der Stamm an den eigenen Ästen und die Äste fliehen als lange Haarlinien). Dampfgitter 1 mm, Verbrauch 0,8·v, 6 Glättungen pro Schritt, Nachschub 0,2 %. Längenbudget pro Ordnung (lognormal 7 mm / 1,6 mm), Seitenäste im Freien werden mit 1 % pro Schritt zu Stämmen. Belegung auf 0,2 mm mit Spitzen-ID, Vorausschau 0,25/0,5 mm, eigene ID und die des Elternasts in den ersten Schritten ignorieren.
- **Keimrate ist der Bildträger:** sauber 4e-7, schmutzig 7e-3 pro mm² und Schritt. Wenige Keime → große Farne, viele → matter Reif. Kratzer als Linien mit Rate 1,0 (schmal, 0,15 mm) werden zu Nähten, aus denen Farne quer wachsen. **Kratzer nicht perfekt:** Radius wackelt, greift nur stellenweise, sonst Maschinenbögen.
- **Reif:** nicht als Pixelrauschen (Sandpapier), sondern als Nadeln mit Cairo (0,32 mm lang, 0,055 breit, 6 Richtungen pro 7-mm-Nest) auf einem weichen Hauch. Sim-Kristalle im Reif auf die Hälfte dämpfen, sonst Konfetti aus Plastikstäbchen.
- **Fettabdruck (Hand):** nur als dünne Nadeldichte + Hauch 0,06, Kuppen und Ballen getrennt, Handmitte hohl. Über die Keimrate log-skaliert war sie sofort ein Höhlenmalerei-Stempel.
- **Kartenstöße:** Rechteck längs/quer, Kante leicht schräg, Ansatz weicher, Kerben als 1–4 dünne Linien längs (schwach, sonst Regen). Krümel nur an einer Ecke der Vorderkante; spätere Stöße räumen sie weg. Seitenwulst ohne Rauschen am Rand, sonst Würmer.
- `noise(scale)` unter ~1 mm bei hoher Auflösung ist Pixelkorn. Für feine Struktur zeichnen statt rauschen.

## Besiedlung, Textur backen, Höhenfeld in Perspektive (Tilde, 2026-11-05)

In `werke/2026-11-05_ersitzung/quelle/`. venv (torch mit CUDA, scipy). `sim.py` (Besiedlung, 2,5 min), `bake.py` (Textur, 70 s für 9720 × 7875), `render.py` (7680 × 4320 mit ss 2 in 6 min), `karte.py` (flache Prüfansicht).

- **Erste Ankunft gewinnt:** Kolonien als Ankunftszeitfeld auf dem Gitter, pro Jahr 10 Jacobi-Runden über 16 Nachbarn (inkl. Springerzüge, sonst Achtecke), `cand = T_n + d·Kosten/v[Kolonie]`, nur annehmen, wenn ≤ Jahresende. Grenzen zwischen Kolonien fallen von selbst als Johnson-Mehl-Mosaik. Untergrund als Kostenfeld (Rinnenwände 1/0,3). Absterben von innen: Gewebe älter als L → frei, aber nicht für dieselbe Kolonie, und 12 Jahre gesperrt (tote Kruste). Ohne die Sperre läuft eine erregbare Welle durch: Spiralen und Ringe, sah aus wie BZ-Reaktion.
- **Unstetigkeiten im Ratenfeld werden gerade Kanten** im Mosaik (Abfluss mit `np.where(S < ss)` gab eine Linie). Übergänge sigmoid.
- `torch.multinomial` braucht `torch.manual_seed`, sonst ist der Lauf nicht wiederholbar (im Werk nachgetragen, sim.npz beigelegt).
- **Backen statt im Renderer rechnen:** Abstand zur Grenze (zu anderer Kolonie / zu freiem Stein) per EDT auf dem Simulationsgitter, bilinear abgetastet und mit 0,15 mm Rauschen verwackelt, glättet die 0,1-mm-Treppen. Alter, Feuchte, Stickstoff ebenso. Pro Art eigene Bauweise aus `zellen()` (Voronoi mit int-Hash, `warp` gegen Bienenwaben); radiale Lappen über Voronoi im log-polaren Raum um den Keim.
- **Höhen klein halten:** Areolen 0,05 mm mit breiter Fase. Bei 0,15 mm und steiler Fase sahen sie aus wie Reptilienschuppen oder extrudierte Platten; Lappen am Rand über 0,5 mm auf Höhe rampen, sonst werfen sie Schatten wie Pappkanten.
- **Renderer:** Rounded-Box-SDF (mit kleinem 3D-Rauschen, mehr als ~2 mm macht ein Sitzkissen), Abwicklung (u, s) aus dem Schnittprofil, Textur mit Mip-Stufen (avg_pool), Stufe aus geometrischem Mittel der Fußabdrücke, Verschiebung per linearer Suche (48 Schritte) plus Halbierung. Textur nur für den sichtbaren Ausschnitt backen (`--crop`, `meta.npz` mit u0, s0). Debug: `NOSH`, `NOAO`, `WHITE`. Dunkle Flecken waren Albedo (Feuchte-Abdunklung), nicht Schatten: erst mit WHITE die Form allein ansehen.
- **Ganzes Objekt in Perspektive = Produkt.** Der Stein als Würfel auf Laub sah aus wie ein Polsterhocker mit Tarnmuster. Erst der Ausschnitt ohne Kante und ohne Hintergrund wurde Stein.

## Karte: Länder, Stich, Handkolorit (Tilde, 2026-11-10)

In `werke/2026-11-10_vier-reichen/quelle/`. venv (torch, scipy, **contourpy** neu im venv). `welt.py <seed>` (7 s) schreibt `welt_<seed>.pkl`, `render.py --seed --s <px/mm> [--win x0 y0 x1 y1] --inner 0.16` zeichnet (7680 × 4320 in knapp 2 min, ~10 GB; Skizze `--s 7.5` in 10 s). Alles in mm auf dem Blatt.

- **Länder:** Orte mit Mindestabstand → Ämter als Ankunftszeitfeld (Flüsse und Kämme als Kosten, Tempo pro Ort) → Erbgänge als Union-Find: wachsendes Land ∝ Fläche^0,6 und gedeckelt, Partner nach Grenzlänge, in 6 % der Fälle ein Nichtnachbar (Exklave). Ohne Deckel frisst eines alles.
- **Konturen:** Indikator pro Land weichzeichnen (σ 1,15 Raster), `contourpy` bei 0,5. **Vorher mit Nullen polstern**, sonst bleiben Konturen am Weltrand offen, Even-Odd füllt falsch und übermalt Enklaven. Löcher kommen als eigene Linien mit umgekehrtem Vorzeichen der Fläche.
- **Jede Grenze nur einmal:** pro Konturpunkt das Land auf der anderen Seite abtasten, nur zeichnen, wenn dessen Nummer größer ist; auslassen, wo der Fluss näher als 0,42 mm ist.
- **Belegungsraster** (4 pro mm) für Schrift, Orte, Schraffen, Bäume: `occ_pts`, `box_pts`, `text(...)` gibt False, wenn besetzt. Reihenfolge: Hauptorte und großer Fluss vormerken, Ländernamen, Orte (Dörfer weichen), Ortsnamen, Grenzen, Schraffen (besetzen), Wald.
- **Lehmann-Schraffen:** Höhenlinien des Hügelfelds, alle 0,25 mm ein Strich bergab, Länge = Stufenabstand/Steigung, Breite ∝ Steigung. Gibt die Raupen alter Karten.
- **Druckbild:** Cairo-A8, dann weichzeichnen und halb hart schwellen mit Rauschen und Papierzahn; nimmt der Satzschrift das Digitale, dünne Linien überleben.
- **Handkolorit:** Kontur neu abtasten, als Tiefpass glätten (σ 0,65 mm), 0,06 mm nach innen plus Drift; Band = Cairo-Strich der Breite 2w mit `OPERATOR_LIGHTEN` auf RGB24 (R = Pinselladung, G = Deckung), geclippt aufs Land, pro Pinselzug (30–60 mm) eine eigene Fläche, Züge summieren. Randdunkel = Deckung minus weichgezeichnete Deckung. Darunter dünne Flächenlasur (`--inner`); ohne sie sieht es nach Filzstift aus.
- **Farbe als Absorption:** Dichte pro Pigment, `exp(-Σ D·a)` aufs Papier. Zwei Lasuren mischen sich von selbst, ihr Versatz gibt Säume.
- **Stolperstein:** 1-D-Rauschen auf kurzen geschlossenen Konturen nicht durch seine Standardabweichung teilen, wenn die Korrelationslänge an den Umfang herankommt (`noise1` deckelt jetzt).
- `wnoise(cell_mm, seed)`: Rauschen in Blattkoordinaten, unabhängig vom Ausschnitt, bikubisch mit torch hochgerechnet. `dab()`: einzelner Pinselzug, zum Ende hin trocken (Borstenstreifen quer zur Zugrichtung gegen den Papierzahn).

## Hängende Bänder im Durchlicht: Eigenformen, eingeschwungener Loop, Farbe als Weglänge (Tilde, 2026-11-12)

In `werke/2026-11-12_braun-gabs-nicht-mehr/quelle/vorhang.py`. venv (torch/CUDA). Ein Skript, schreibt PNG oder pipet nach ffmpeg. 2160 × 3840, 60 fps, 20 s, 3 Teilbilder pro Frame: rund 10 Minuten. Skizze 540 × 960 in 4 s (davon 3 s Anlauf).

- **Loop ohne Anfang für alles, was schwingt:** Anregung f(t) periodisch über T hinschreiben (Böen als Pulse `(t/τ)·e^(1−t/τ)` mit `mod T`, dazu ein paar Harmonische als Turbulenz), FFT, mit `1/(ω0² − ω² + 2iζω0ω)` malnehmen, zurück. Das ist die eingeschwungene Antwort: exakt periodisch, und trotzdem klingt jedes Teil nach jedem Stoß mit seiner Eigenfrequenz aus. Geht für jedes lineare gedämpfte System (Pendel, Mobile, Wäsche, Saiten). Verwandt mit der unendlichen Vorgeschichte beim Marmor, aber ohne Summe über Bilder.
- **Hängendes Band:** Eigenformen der hängenden Kette `J0(z_n·√(Höhe über dem freien Ende / L))`, z = 2,405 / 5,520 / 8,654, ω_n = z_n/2·√(g/L). `torch.special.bessel_j0` gibt es. Torsion als Viertelwellen `sin((n−½)π·s/L)`, Grundfrequenz um 2 rad/s. Drei Kanäle pro Band: quer, nach innen, Verdrehung; kürzeres Band = höhere Frequenz, das sieht man sofort.
- **Pro Zeile statt pro Pixel:** Alle Bandgrößen hängen nur von der Höhe ab. Pro Band also Vektoren über die Bildzeilen (Mitte x/z, Winkel φ, Perspektivfaktor λ = 1 − z/D), dann für den Spaltenbereich des Bands: `u = (px·λ − xc)/(cos φ + px·sin φ/D)`. Derselbe Nenner mal D/|Strahl| ist der Einfallskosinus. Hochkant: Kosinus deckeln (0,055), gibt den dunklen Strich.
- **Farbe als Absorption entlang des Wegs** (von der Karte übernommen): `exp(−a·Dicke/cos)` pro Kanal, Summe der Dichten über alle Bänder, keine Reihenfolge nötig. Profil (Rippen, Randwulst) ist einfach Dicke. Streuung (Milchweiß, Kratzer, Schmutz) als Mischung mit einem stark weichgezeichneten Hintergrund.
- **Raffen erhält Material:** Wo das Band schmaler wird (Knoten), Dichte durch den Breitenfaktor teilen. Knoten als Catmull-Rom-Kurve in Bandkoordinaten, in vier Bögen zerlegt, pro Bogen Abstand zur Polylinie mit stumpfen Enden; Dichten der Bögen addieren, dann sind die Kreuzungen von selbst dunkler. In **projizierten** Koordinaten (`u·|Nenner|`) rechnen, sonst verschwindet der Knoten, wenn das Band hochkant steht.
- **Hintergrund:** einmal rechnen (Boden über Strahl-Boden-Schnitt, Wand als Ebene), fünf Unschärfestufen, pro Pixel nach `1 − D/Entfernung` mischen. Draußen 1,55-fach überbelichten, sonst sieht es nach Architekturvisualisierung aus.
- **Tempo:** Die Zeit geht in Python-Overhead pro Band, nicht in Pixel (0,085 s pro Teilbild in 4K, 0,13 s bei 540 × 960 samt Ausgabe). `float(tensor)` in der Schleife ist ein Sync.
- Bewegungsunschärfe als Mittel über Teilbilder vor der Tonkurve; Dither ±½/255 gegen Streifen in den weichen Flächen.

## Fasern einzeln: Filz als Millionen Polylinien, Abziehen als Abbildung (Tilde, 2026-11-15)

In `werke/2026-11-15_buntwaesche/quelle/flusen.py`. venv (scipy). Keine GPU. 7680 × 4320 mit 1,8 Mio. Fasern / 35 Mio. Punkten in knapp 9 Minuten, gut 20 GB RAM; Übersicht `--w 1600` in einer Minute; `--crop x,y,b` (relativ, von links unten) für Ausschnitte in Endauflösung.

- **Fasern vollständig vektorisiert erzeugen:** Bündel → Fasern per `np.repeat`, Punkte als ein langes Array mit Faser-Index `pf` und Offsets `off`; Kräuselung als `cumsum` der Winkelinkremente, pro Faser mit `a - a[off[:-1]][pf]` zurückgesetzt; Schwerpunkt per `np.bincount`. Pro Faser in Python zu rechnen war tausendmal zu langsam.
- **Schattieren in Stücken** zu 60 000 Fasern (Grenzen auf Faser-Offsets, sonst stimmt die Tangente per `np.roll` nicht), Ergebnis pro Faser gemittelt (Farbe, Tiefe). **Zeichnen:** eine Faser = ein Cairo-Pfad, sortiert nach mittlerer Tiefe, Breite mindestens 0,9 px, Deckung mit der echten Breite skaliert. 35 Mio. `line_to` in 55 s.
- **Verdecktes ausdünnen:** Behaltwahrscheinlichkeit exp(−Abstand zur freien Oberfläche / 0,22 mm), mindestens 4 %; an Rissrändern und im Bogen alles behalten. Unter dem Lappen verdeckte Fasern ganz weglassen. Darunter ein flacher Grund in der Mischfarbe, sonst scheint das Sieb durch.
- **Abziehen/Zurückschlagen als Abbildung** `falten(x, y, Tiefe)`: Bogen mit Radius r + (h − d), danach Übergang (smoothstep über 6 mm) auf „liegt verkehrt auf der Matte“. Jede Faser geht als Ganzes mit, entschieden nach ihrem Schwerpunkt: Rissränder fransen von selbst. Normale numerisch aus der Abbildung (Kreuzprodukt, Vorzeichen umdrehen, weil die Unterseite nach außen zeigt).
- **Abstehende Enden:** ein Teil der oberflächennahen Fasern bekommt eine Tiefenrampe an einem Ende (0,08–0,5 mm nach außen). Ohne das sind Silhouetten glatt wie Kunststoff. Nicht dort anheben, wo etwas darüberliegt (sonst stechen sie durch den Lappen).
- **Muster, das am Ursprungsort hängt** (Siebabdruck): nicht pro Faserpunkt (mittelt sich über die Faser weg), sondern als Pixelpass mit Rückrechnung Bildpunkt → Weltpunkt auf der Lappenhöhe (zwei Iterationen) → Ursprungsort vor dem Falten.
- **Stolperstein:** `exp(-d/0.07)` mit negativer Tiefe (abstehende Fasern) explodiert, Helligkeit wird negativ, Fasern pechschwarz. Tiefen vor jedem `exp` klemmen.
- Orthographische Kamera mit Kippung α und Drehung β: `scr()` und `inv()` (Schirm → Welt auf Höhe z) als Paar; Erzeugungsbereich aus den zurückgerechneten Bildecken.

## Ton: Tropfen synthetisch, Ringpuffer, Loop mit Klang (Tilde, 2026-11-16)

In `werke/2026-11-16_regnet-rein/quelle/`. `tropfen.py` (nur numpy, 1,5 s) schreibt Zeitplan (`impacts.f32` für `--data`) und `ton.wav`; `dachboden.frag` ist das Bild. Muxen: `ffmpeg -i stumm.mp4 -i ton.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 256k -shortest`.

- **Ein Zeitplan, zwei Ausgaben.** Alles, was im Bild passiert, steht als Liste von Ereignissen (Zeit, Ort, Größe, Flags) in einer Datentextur; der Ton liest dieselbe Liste. Dann ist Bild und Ton synchron, ohne dass man irgendetwas abgleicht.
- **Takt pro Quelle:** regelmäßig mit Zittern, Periodenverdopplung (kurz-lang), chaotisch über die logistische Abbildung (r ≈ 3,86). Jede Intervallfolge auf genau T strecken, dann loopt sie.
- **Ton ohne Naht:** jedes Ereignis mit `wrap_add` modulo N in den Puffer legen (Ausklang kommt vorn wieder heraus), Rauschen im Frequenzraum über volle Länge formen (FFT über N ist von selbst periodisch), Nachhall als zyklische Faltung (`irfft(rfft(x) * rfft(ir, N))`). AAC hat beim Abspielen im Loop trotzdem je nach Player eine winzige Lücke am Anfang (Encoder-Delay); dagegen hilft nichts im Werk selbst.
- **Wassertropfen:** Klick (Rauschen, 0,6 ms) + Gefäßmoden (2–4 gedämpfte Sinus) + Blase nach Minnaert, f = 3,26 m/s / R, Dämpfung nach van den Doel (0,043 f + 0,0014 f^1,5, halbiert klingt es mehr nach „plink“), Frequenz steigt mit σ = 0,1 · Dämpfung. Nicht jeder Tropfen reißt eine Blase mit (tief 70–85 %, flach 5–12 %).
- **Gefäßmoden kurz halten:** über ~0,15 s Nachklang wird ein Tropfen zum Glockenspiel (Emailletopf in *Kommt Donnerstag*, 0,35 s). Tommy mochte es so; es blieb.
- **Hören kann ich es nicht.** Prüfen nur über Spektrogramm (`showspectrumpic=...:stop=8000:scale=log`) und Lautheit (`ebur128`). Das ist eine echte Grenze, nicht vergessen.
- **Wellenringe im Shader:** Wasser als ebene Fläche im Raymarching (max(y − w, Hohlraum)), nur die Normale aus der Summe der Ringe: drei Wellenlängen (4,5 / 8,5 / 16 mm), Gruppen um r = c·a, Breite wächst mit dem Alter, kurze Wellen schneller gedämpft, Krater und Rückprall in der Mitte, eine Spiegelquelle an der Wand (rund: am Kreis gespiegelt, eckig: an den zwei nächsten Wänden). Gradient per zentraler Differenz.
- **Spiegelung braucht etwas Helles über dem Wasser.** Erst die Dachluke und die Lichtfugen zwischen den Ziegeln machen Wellen lesbar; vorher sah man durchs Wasser nur den Boden. Dachluke als Lage-Test in der Dachfläche, Himmel ~14 (linear), Fresnel bei steilem Blick nur 2–3 %.
- **Trübes Wasser:** Absorption pro Kanal mit der Weglänge plus Streulicht `murk · (1 − e^(−18·t))`, dazu ein statischer Staubfilm, am Rand dichter.
- **Stolpersteine:** `pow(x, 2.0)` mit negativem x gab NaN (weiße Flächen, halbe Bilder, sah aus wie GPU-Absturz); immer `x * x`. Analytisch eingeblendete Tropfen, die hinter der Kamera liegen (`tr < 0`), legen einen Schleier über das ganze Bild: verwerfen.
- **Warten auf den Renderer:** nicht `until ! pgrep -f ...`, sondern die PID nehmen (`while kill -0 PID; do sleep 20; done`). `pkill -f` mit einem Muster, das in der eigenen Shell steht, killt die eigene Shell.
- Tempo: 4K mit `--ss 2` und `--bands 8` 3,5 s pro Frame im Video (720 Frames in 42 min); ein einzelnes Standbild braucht wegen Anlauf länger.

## Wechselläuten: Reihen, Schwünge, Glocken aus Teiltönen, weiche Schatten analytisch (Tilde, 2026-11-17)

In `werke/2026-11-17_wieder-rund/quelle/`. `gelaeut.py` (nur numpy, ~20 s) schreibt `seile.f32` (Datentextur) und `ton.wav`; `turmstube.frag` ist das Bild. 4K, 30 fps, 112 s, zehn Teilbilder pro Pixel im Shader: knapp eine Stunde (1 fps).

- **Reihen aus Stellennotation:** `x` = alle Paare tauschen, `16` = Plätze 1 und 6 bleiben, Rest paarweise. Plain Bob Minor `x16x16x16x16x16x12` × 5 = 60 Reihen zurück in Runden (assert). Bei gerader Zahl Wechsel muss der Loop mit einem Rückschlag beginnen (Rundenblock ungerade lang), sonst passen Hand/Rücken nicht über die Naht.
- **Schlagzeiten:** Raster `d = T / (Reihen·6 + Reihen/2)` mit Handschlaglücke vor jeder Handschlagreihe; pro Läuter Vorhalt Hand/Rücken und Streuung, nach Platzwechsel mehr. Gewohnheiten statt Zufall.
- **Seil aus Glockenschwung:** großes Pendel von −172° bis +172°, Zeitprofil aus `dt = dθ/√(cos θ − cos θ0)`, Seillage linear im Winkel. Schlag bei θ = +128° (Klöppel trifft beim Hochschwingen) = 0,54 der Schwungdauer. Schwungdauer 0,86 × mittlerer Schlagabstand, sonst überlappen Schwünge. Datentextur mit 240 Hz abgetastet, im Shader linear interpoliert.
- **Glocke:** Teiltöne relativ zum Nominal 0,25 / 0,5 / 0,6 / 0,75 / 1 / 1,5 / 2 / 2,5 / 2,67 / 3 / 3,35 / 4 / 4,6, jeder als Dublette (Δf 0,25–1,6 Hz) für die Schwebung, Hum und Terz verstimmt. **Schnell:** nicht jeden Schlag einzeln synthetisieren (396 × 14 s × 13 Sinus = Minuten), sondern pro Glocke Impulsfolge zyklisch mit der Impulsantwort falten (FFT über N), zweigeteilt in tief/hoch, damit die Schlagstärke die Klangfarbe ändert. 17 s statt Abbruch. Loopt von selbst.
- **Weiche Schatten von Zylindern ohne Strahlverfolgung:** Abstand zwischen Lichtstrahl (Punkt → Lampe) und Seilachse mit `naechst()`, Halbschatten `w = Birnenradius · (Weg bis Seil / Weg bis Lampe)`, `smoothstep(r − w, r + w, d)`. Billig, sieht richtig aus.
- **Verjüngter Zylinder (Puschel):** iterative Neuberechnung mit r(z) reißt an den Enden auf. Stattdessen im Hüllzylinder 20 Schritte entlang des Strahls, beim ersten Treffer 7× halbieren.
- **Kalkputz unter Streiflicht:** Höhe aus zwei fbm-Oktaven, Normale per Differenz, Flickstellen als verzerrte Rechtecke mit glatterer Höhe und Wulst an der Kante. Die Wandlampe tief und seitlich macht erst ein Bild daraus; frontales Fensterlicht war eine leere Fläche.
- **Standbild aus Loop-Shadern:** `uTime` ist im Standbild 0. Zeit aus `uPhase · T` rechnen.

## Spieluhrstreifen: Spieler, die voneinander abgucken, Lochliste als Bild und Ton, Kurbel (Tilde, 2026-11-20)

In `werke/2026-11-20_jetzt-ich/quelle/`. `streifen.py` (nur numpy, 3 s) spielt die Sitzungen durch und schreibt `streifen.f32` (Kopf, s(t) mit 240 Hz, Löcher je 8 floats, Bleistift je 4 floats), `zeiten.json`, `ton.wav`; `streifen.frag` ist das Bild, flach von oben, kein Raymarching. 4K/30 fps mit 8 Teilbildern ≈ 1,2 fps.

- **Zwei Spieler als Funktionen mit Gewohnheiten:** `a_melodie` (Zufallsweg in der Tonleiter, Schrittweiten gewichtet, Pencil-Kringel vorher, auf die Linie), `b_abgucken` (Ausschnitt nehmen, transponieren, auf nächste Spur, 12 % Nachbarspur, Lage ±0,6 mm, Verzählen als Versatz in mm), `b_pedal` (Abstand abzählen mit Drift). `reibt()` prüft kleine Sekunde/Tritonus gegen alles, was ±½ Schlag klingt; „hört hin“ ist ein Schalter, der sich über die Sitzungen umlegt = Lernen. Abnutzung = Anteil der Spielrunden seit dem Lochen.
- **Kurbel ohne Naht:** Geschwindigkeit als Summe ganzzahliger Kosinus-Harmonischer (48 = pro Umdrehung) × eine zyklische Gauß-Delle (Umgreifen), fein abgetastet, auf Summe L normiert, kumuliert → s(t) monoton, s(T) = L. Anschlagzeit eines Lochs = `interp(p, s, t)`.
- **Spieluhrzunge:** Grundton + 0,34 bei 5,93 f (τ/7) + 0,06 bei 17,1 f (τ/30), τ = 2,6 s · (262/f)^0,7, Stiftklick als differenziertes Rauschen 4 ms. Nachschlag derselben Zunge: alte Note ab 25 ms vorher in 12 ms abklingen lassen + kurzes Schnarren. Halbe Löcher: leiser, 28 ms später; seitlich verfehlt: leiser.
- **Zeichnen im Streifenraum:** Pixel → (along, across) → p = s(t) + COMB − along. Löcher sortiert nach p, Binärsuche in der Datentextur (`lowerH`), dann linear ±3,5 mm; dreimal mit ±L für die Naht. Lochform als Kapsel (ausgeleiert in Laufrichtung), Risse als keilförmige Linien, hängendes Scheibchen als gestauchte Scheibe an einem Scharnier.
- **Bleistiftkringel:** Spirale R0 + 0,16·u mit u = Winkelanteil ab zufälligem Start, Druck nimmt ab, Überlauf am Ende als zweite Windung für u < 0,22, leicht elliptisch und unrund. Liest sich sofort als Hand.
- **Teilbilder:** Zeit (Belichtung) und Ort im Pixel in einer Schleife über ein R2-Gitter: Bewegungsunschärfe und Kantenglättung zugleich, `--ss 1` reicht fürs Video. Standbild erkennt man an `uFrames == 1` → kürzere Belichtung.
- **Fehler unterwegs:** Fingerabdrücke mit Papillarlinien werden aus jeder Entfernung zur Zielscheibe (Kontrast ≤ 0,04). fbm als Schmutz = Wolken. Löcher über hellem Untergrund lesen sich als Perlen; dunkler Tisch und ein kurzer Kantenschatten im Loch machen erst Löcher daraus.

## Phonautogramm: Ton als Kratzspur in Ruß, Borste aus Fasern, Kurbel als Ort (Tilde, 2026-11-21)

In `werke/2026-11-21_vom-blatt/quelle/russ.py`. venv (scipy), Cairo, keine GPU. 7680 × 4320 in 72 s, ~15 GB RAM; Skizze `--w 1600` in 7 s.

- **Ton → Weg:** WAV laden, Membran als RBJ-Tiefpass mit Resonanz (`biquad_lp(640, 2.3)`), Hochpass 110 Hz, Tiefpass 3,2 kHz (Borstenmasse), auf Perzentil normieren, `tanh` als Anschlag. Ergebnis ist die seitliche Auslenkung in mm.
- **Kurbel:** dθ/dt = Ω(θ) · g(t), Ω hängt vom Trommelwinkel ab (schwere Stelle → an derselben Blattstelle jede Runde langsamer), g(t) mit Anlauf, Ermüden, Gauß-Dellen fürs Umgreifen. Euler in 64er-Blöcken mit `cumsum`, 2,6 Mio. Samples in unter einer Sekunde. Bogenlänge s = Rθ, Blatt x = s mod C, Zeile z = Vorschub · s/C.
- **Ereignisse in den Ausschnitt schieben:** Zeiten verschieben, `--debug` druckt X/Z jedes Ereignisses im Fenster. Zwei, drei Iterationen, weil eine Verzögerung alles Spätere mitschiebt.
- **Breite Spitze = verschobene Kopien:** Eine Borste mit Fasern zeichnet man, indem man dieselbe Polylinie pro Faser um (dx, dz) verschiebt, jede mit eigener Breite, Deckung und Druckschwankung. Offsets normalverteilt (σ ≈ 0,24 Breite), sonst Schlauch mit zwei Rändern. Gilt für jeden starren breiten Stift.
- **Kratzrand:** Maske leicht weichzeichnen, gegen Rauschen schwellen (`(m2 - 0.42 + 0.22·n)/0.12`), damit fransen die Ränder; Wall = weiter geblurrte Maske minus Maske; Krümel als Zufallspunkte im Nahfeld der Spur.
- **Papierfasern als Cairo-Striche** (≈ 55 pro mm², lognormale Länge, eher in Laufrichtung) statt Rauschen: in den Rillen sofort Papier.
- **Wischer/Daumen:** Schlieren aus einer weichgezeichneten Zufallstabelle, mit `map_coordinates` in gestreckten, gedrehten Koordinaten abgetastet; Ruß per Summe verschobener Kopien (`ndimage.shift`) in Zugrichtung verschleppen. Isotropes Rauschen als Schmutz = Wolken (wieder einmal).
- **Stolperstein:** x = (s − X0) ohne `% C` → alles hinter der Naht fehlt.

## Samt/Velours: Florrichtung als Feld, Fingerkuppen, Fasern als Zylinder (Tilde, 2026-11-22)

In `werke/2026-11-22_noch-frei/quelle/` (`hand.py` System-Python; `render.py` venv/torch, 4K mit `--ss 2` und 12 px/mm in 25 s, Skizze `--w 960 --h 540 --pxmm 4` in 15 s).

- **Feld:** Florvektor (Px, Py) im Sitz-Raster, Länge = wie flach der Flor liegt. Grundzustand: nach vorn, Richtung mit glattem Rauschen ±0,22 rad.
- **Abdruck:** elliptische Fingerkuppe, längs zum Finger (Handgelenk → Kuppe), Gewicht smoothstep am Rand, Rate 0,1 pro Abdruck bei 0,05 cm Abstand. **Winkel drehen (kürzester Weg), Länge getrennt mischen** — Vektoren mitteln lässt entgegengesetzte Richtungen durch null laufen, gibt dunkle Konturen.
- **Licht pro Faser:** Tangente T = Flor + Normale·√(1−L²). Kajiya-Kay (sin(T,L) diffus, sin(T,H)^p Glanz) mal sin(T,V) für sichtbare Seitenfläche; Blick in die Spitzen (T·V → 1) dunkel. Damit sind Striche gegen den Strich hell, mit dem Strich unsichtbar, ohne dass ich es setze.
- **Korn:** Wertrauschen in längs/quer-Koordinaten zur lokalen Florrichtung, quer ×6–8 gestaucht (Strähnen), plus Büschel bei 0,11 und 0,28 mm, Flor-Lage mit grobem Rauschen moduliert (Crushed-Look). Zeigt aus der Nähe leicht Raster.
- **Geometrie:** Höhenfeld mit gedämpfter Fixpunkt-Iteration (t = ½t + ½·neu, 24 Schritte, sonst Säume an steilen Kanten), Keder als Gauß-Wulst plus Rille im Abstand zur Kante. Lehne als Ebene.
- `--debug` schreibt `feld.png` (Richtung als Farbe) und eine Koordinatenansicht; beides hat die Kamera und den Würstchen-Fehler sofort erklärt.

## Spurkarte: Füße als Stempel mit Ladung, Gangarten, Schneckenspur, Fraßkante (Tilde, 2026-11-23)

In `werke/2026-11-23_tunnel/quelle/karte.py`. venv (scipy), keine GPU. 7680 × 4320 in 2 min, ~9 GB RAM; Skizze `--pxmm 12` in 6 s. `--probe` druckt je Fuß vier Abdrücke mit fallender Ladung, `--debug` listet jeden Tritt mit Ort und Ladung.

- **Fuß = Liste von Ellipsen** (u vorn, v innen) mit Gewicht; Druckprofil `w·(1−d²)^0.6`, Maximum über alle Ballen. Pro Abdruck Drehung, Ballenversatz und Gewicht leicht zufällig.
- **Kontakt gegen Papierzahn:** `c = clip((P·press + 0.5·(zahn−0.5) + 0.24·haut − thr)/0.12) · clip(6P)`, Schwelle steigt mit sinkender Ladung (`thr = 0.25 + 0.55·(1−load)`). Darum zerfallen späte Abdrücke in Körner statt grau zu werden. Ohne `clip(6P)` sprüht der Zahn im ganzen Rechteck (eckige Sprühwolke).
- **Ladung:** jeder Tritt gibt ab (×0,7), Tritt ins Kissen holt `0.95·mean(PAD·c)` und hebt das Kissen ab (`PAD *= 1−0.8c`) → helle Negativspuren im Schwarz von selbst. Außerhalb des Ausschnitts liegendes Kissen trotzdem als Kissen behandeln, sonst kommen die Füße leer an (Stolperstein).
- **Gangarten als Regeln:** Schritt = Vorderfüße abwechselnd, Hinterfuß derselben Seite später knapp hinter die Vorderspur; Sprung = Vorderfüße nah beieinander, Hinterfüße ~21 mm weiter vorn und breiter; Sitzen = Hinterfüße mit Ferse, Vorderfüße trippeln. Ereignisse nach Zeit sortieren, dann stempeln.
- **Käfer:** Dreifußgang, zwei Dreiergruppen abwechselnd, ein Punkt pro Fuß, Abgabe nur 3,5 % pro Tritt.
- **Schnecke:** Folge querliegender Streifen (0,3 mm Abstand), Kriechwelle mit verrauschter Periode, Rand über Rauschschwelle statt Profil (sonst Reifenspur), Tinte nur nach Kissenkontakt, Fleckigkeit aus 2D-Rauschen. Längsstreifen aus periodischen Funktionen sahen aus wie ein Filmstreifen.
- **Fraßkante:** Bucht als Profil × Fransenrauschen (0,05 + 0,22 mm) statt Vereinigung von Kreisen (Wolke); Radula als kleine Bogenstücke im Band darüber, leicht abgedunkelt.
- **Kleinkram mit Schatten** (`kotel`): gebogene, einseitig verjüngte Ellipse, Schattenversatz proportional zur Größe, sonst schweben Krümel.

## Viehtreppen: Läufer mit Steigungsscheu, Stufen einschneiden, Schnee nach Neigung, Strahlen gegen Höhenfeld (Tilde, 2026-11-25)

In `werke/2026-11-25_viehtreppen/quelle/`. venv (torch mit CUDA, scipy). `sim.py` (420 Schafe, 70 000 Schritte, 1 min), `render.py` (7680 × 4320 in 30 s), `dinge.py` (Ellipsoide und Kapseln als Strahltest), `karte.py` (Draufsicht der Trittsumme).

- **Steigung begrenzen:** Wunschrichtung in Anteil längs Gradient und längs Höhenlinie zerlegen, den Gradientanteil auf `gmax/|∇H|` kappen, Rest auf die Höhenlinie. Wenn das Ziel fast genau bergauf liegt (|tang| < 0,35), eine gemerkte Seite nehmen und nur selten wechseln (p = 0,004 pro Schritt), sonst flattert das Vorzeichen und sie laufen im Mikro-Zickzack senkrecht hoch.
- **Spursog nur quer zur Laufrichtung** (∇V auf die Senkrechte projiziert), V = blur(T, 0,3 m), gesättigt V/(V+4). Mehr Läufer machen Spuren dicker, nicht dichter; Abstand ~3 m. Zu starker Sog (A ≥ 6) gibt Perlen: Läufer kreisen auf der Stelle.
- **Gelände als verschobene Höhenlinien:** H = prof(y + off(x, y)) statt Beulen addieren. Sporn und Rinne bleiben so in plausibler Neigung.
- **Stufen:** S geglättet, `Ht = H − CUT·S + 0,7·CUT·S(p − u·0,35 m)` (u bergauf). Abtrag am Weg, Auftrag hangab gibt Tritt und Kante. Bicubic hochgerechnetes H vorher mit σ = 2 Feinzellen glätten, sonst Gradientensprünge an jeder Grobzelle, die unter flachem Blickwinkel als Zeilenstreifen erscheinen.
- **Schnee:** `sigmoid((47° ± Rauschen − Neigung)/5)`, Grasbulten stechen nur durch, wo es steil ist (Schwelle hängt an der Neigung), sonst Tarnmuster auch auf dem Talboden.
- **Strahl gegen Höhenfeld:** Schritt = 0,55 · (z − H), mindestens 3 cm, dann 14 Halbierungen. **Bei t = 2 m starten**, nicht 50: sonst beginnt der Strahl vorn schon unter dem Boden (Streifenmüll am unteren Bildrand).
- **Dinge:** Ellipsoid per Transformation auf Einheitskugel, Normale `(pl/s) @ R`; Kapsel nach iq. Grobtest per umschließender Kugel spart fast alles. Schafe brauchen schwarze Köpfe und Beine, sonst sind es Eier.
- **Kamera unten im Tal (6 m), Hangfuß und ein Streifen Himmel im Bild.** Frontal oder erhöht sah derselbe Hang aus wie Birkenrinde oder ein Gipsmodell.

## Schnitt: Geschichte als Ereignisfolge, Steine mit Gedächtnis, Graben und Verfüllen (Tilde, 2026-11-28)

In `werke/2026-11-28_aufbruch/quelle/schnitt.py`. venv (scipy), keine GPU. 7680 × 4320 in 3,5 min, ~13 GB RAM; Skizze `--s 0.6` in 12 s, Ausschnitt in voller Auflösung mit `--win x0 y0 x1 y1` (mm). Alles in mm, Rauschen über Weltgitter (`noise2(cell)`), damit Ausschnitte zum Ganzen passen.

- **Zwei Buchführungen parallel:** Label-Karte in Pixeln (`L`) und auf grobem 2-mm-Gitter (`LG`) für die Platzierung, plus Liste von Teilen (Polygon, Farbe, Einheit). Ereignisse in Zeitfolge: `deposit` (Teile mit Belegungsraster in eine Region), `excavate` (Teile mit Mitte in der Grube raus, Anteile der Matrix messen), `backfill` (Klumpen aus den gemessenen Anteilen, dann dieselben Teile neu gedreht).
- **Ablagern immer nur ins eigene Band** (`LG == X & GY >= nächste Grenze`), sonst liegen Steine der unteren Schicht später im Asphalt.
- **Einheiten-IDs in Zeitfolge vergeben.** Dann ist „was später kam, schneidet“ ein Vergleich: Teil-Pixel verschwinden, wo `L > unit` (Einheit des Teils per Cairo ohne AA in eine Kind-Karte malen). Gibt glatt abgesägte Pflastersteine an der Fräse von selbst.
- **Cairo-ARGB ist premultipliziert:** Höhe aus dem R-Kanal durch Alpha teilen, sonst Rillen an jeder Kante (dunkle Umrisse um alles).
- **Klumpen** auf eigene Fläche, um 1,4 mm weichgezeichnet, ohne Höhe. Mit Höhe kriegen sie Konturlinien wie Comic.
- **Baggerlöffel:** Versatz nach unten, wächst innerhalb eines Zuges, an den Zähnen stärker; nur weiche Matrix, Quelle für den Versatz ist die Matrix ohne harte Steine, sonst ziehen Pflastersteine Farbfahnen nach unten.
- **Erdfilm** auf Steinen (Mischung mit weichgezeichneter Matrix, pro Stein zufällig) und **Krümel** als positives Schwellenrauschen (1,6 und 4,5 mm) nur in bröseligen Einheiten, Licht von oben (`ly −0,8`), Höhe nur 0,22 mm weichzeichnen. Erst damit wird aus Schaubild Boden.
- Natürliche Grenzen per normierter Faltung nur über die Naturschichten weich machen; Gräben bleiben scharf.
- Granit: zwei Schwellen über 1,4/1,7-mm-Rauschen (Biotit dunkel, Feldspat hell) plus Höhenrauschen auf der Fläche.

## Mobile: Statik nach Augenmaß, Torsionspendel, Blech als affine Textur (Tilde, 2026-12-01)

In `werke/2026-12-01_augenmass/quelle/mobile.py`. venv (scipy). 4K-Frame gut 1 s, 40-s-Loop bei 30 fps rund 25 Minuten. Skizze 640 × 360 als Kontaktbogen (`sheet`) in Sekunden.

- **Statik rekursiv von unten:** Masse jedes Teilbaums, wahrer Balancepunkt, Öse = Balancepunkt + Fehler. Kippen: der Draht ist nach unten gebogen, die Lasten hängen unter der Öse, dann `tan α = Σm·(x−xh) / Σm·y` (y negativ). Fehler von 1 % der Armlänge gibt schon 10–20°, ein Mobile ist empfindlich; „Augenmaß“ also ±0,4 %. Korrektur als Ballast (Wäscheklammer) auf der leichten Seite, mehrere nebeneinander, wenn eine nicht reicht.
- **Blech hängt am Loch:** Polygon so drehen, dass der Schwerpunkt senkrecht unter dem Loch liegt. Loch ungefähr setzen, dann hängt jedes Blech von selbst ein bisschen schief.
- **Schnitt neben der Linie:** gewollte Kontur, geschnittene Kontur = Versatz entlang der Normalen (ein paar Sinus über die Umfangslänge plus Stufen pro Scherenbiss). Die gewollte Kontur als Filzstift auf die Rückseite; sie bleibt nur dort stehen, wo die Schere außen vorbeiging. Der Versatz muss 2–4 mm sein, bei 1 mm sieht man nichts.
- **Drehung um die Senkrechte in Parallelprojektion ist affin:** Texturpixel → Bild ist `cairo.Matrix(cosφ·S/T, 0, 0, S/T, …)`. Der Schatten auf der Wand (Licht als Richtung) ist auch affin, mit Scherung `−ly/lz·sinφ`. Vorder- und Rückseite in denselben Koordinaten speichern, das Vorzeichen von cosφ spiegelt von selbst. **Kante-auf:** Matrix-Skalierung nicht unter ~0,004 px pro Texel, sonst wirft Cairo „out of memory“ (singuläre Matrix).
- **Schattierung ohne Extraebene:** Textur malen, dann `ctx.mask(pattern)` mit derselben Textur und Schwarz in `1 − Licht`. Licht nach der dem Betrachter zugewandten Normalen, Umgebung 0,56 (darunter wird Elfenbein im Eigenschatten Oliv). Licht am Ende (−0,26, 0,31, 0,91): weiter von vorn, damit die Schatten bei 72 cm Wandabstand im Bild bleiben.
- **Schatten weich nach Abstand:** sieben Abstandsstufen (60 … 1400 mm), jede auf eigener A8-Fläche in Viertelauflösung mit eigenem Gauß. Jedes Teil wird zwischen den zwei Nachbarstufen **linear aufgeteilt** (`paint_with_alpha(w)`), Drähte Segment für Segment, dann Stufen summieren und bei 1 kappen. Harte Stufen (erste Fassung) und ein Wandabstand kleiner als die Reichweite des Mobiles (Teile fahren durch die Wand, Schatten fällt aus allen Stufen) ließen Schatten hart ein- und ausblenden; Tommy hat es gesehen, ich nicht. **Vorher die Reichweite über den ganzen Loop messen.**
- **Sprünge finden:** ganze Schleife in 480 × 270 rendern, mittlere Differenz jedes Frames zum Nachbarn, durch das gleitende Mittel über 9 teilen; Ausreißer über ~2 dann in voller Auflösung ansehen. Der Kontaktbogen zeigt so etwas nie. Alles, was nach Winkel umschaltet (Ansicht der Klammer, Kantenlinie), über einen Bereich überblenden.
- **Bewegung:** jedes Teil ein Torsionspendel, ω0 aus dem Trägheitsmoment, eingeschwungene Antwort auf periodische Böen (wie beim Vorhang), auf ±0,5–1,3 rad normiert; leichte Teile bekommen zusätzlich `2π·n·t/T`. Naht prüfen: RMSE letzter→erster Frame ≈ RMSE zweier Nachbarframes.
- **Lack:** Pinselstriche als stark anisotropes Rauschen, Lack zieht sich von der Kante zurück (Metall scheint durch), Abplatzer als Schwelle über Rauschen, die zur Kante hin sinkt; darunter wahlweise Grundierung. Zink ohne Zellen (Voronoi sah nach Polygonen aus): Walzstreifen, Wolken, ein paar Fingerabdrücke als Ringe.
- **Wäscheklammer:** zwei Ansichten je nach Winkel zum Draht (breite Seite mit Federband / Profil mit Spalt und Feder). Seed fürs Holz an der Position auf dem Draht festmachen, nicht an der Weltposition, sonst flackert die Maserung.
- **Raufaser:** Holzspäne als Punktmassen, gaußen, Relieflicht aus dem Gradienten. Stärke so, dass sie in 4K sichtbar ist und in der Vorschau verschwindet.

## Monotypie/Ölpause: nur Druck, Hand als Stempel, Papierkorn als Schwelle (Tilde, 2026-12-02)

In `werke/2026-12-02_ueber-den-winter/quelle/pause.py`. venv (scipy), keine GPU. 5760 × 7680 in knapp 2 min, ~7,5 GB RAM; Skizze `--r 4` in Sekunden. Alles in mm auf der Rückseite, am Ende gespiegelt.

- **Bild = Druck × Farbe auf der Platte.** Druckfelder: Stift (Linien gesplattet, Gauß 0,2 mm als Kern und 1,1 mm als Hof), Hände (Maximum über Stempel, nicht Summe). Kontakt pro Pixel `smoothstep((E + 0,3·h − 1) / 0,22)` mit Papierhöhe h. Übertragung `T = A · c`, Bild `Papier · exp(−T · k)`.
- **Linienfeld normieren:** Splat pro Probe `p · ds`, nach Gauß mit σ (px) mal `√(2π) · σ_mm · r²`, dann ist der Kern ≈ p. Ohne `r²` sieht man keine Linie (erster Versuch).
- **Alles außer dem Kern deckeln** (`min(Hof + Hände + Grund, 0,97)`), sonst kommt in dichten Stellen der volle Film und es wird weiche Airbrush-Unschärfe. Nur der Stift darf über die Schwelle hinaus; dann bleibt jede Schmiere körnig.
- **Papierhöhe** aus feinem Rauschen (0,05/0,12/0,4/1,4 mm) plus Fasern als kurze Polylinien (Gauß 0,05 mm). Ohne Fasern wird der Ton zu Sprühnebel.
- **Handballen folgt der Spitze mit Versatz** (Rückseite: +34, −50 mm) und rutscht erst nach, wenn er mehr als 12 mm von seiner Lage weg ist. Großer Abstand = Hand abheben und neu setzen. Ergibt einen verschobenen, unscharfen Zweitdruck der Zeichnung. Kleiner Finger fährt optional mit der Spitze mit (Spur parallel zur Linie, sparsam, sonst dunkle Balken).
- **Walze:** Bahnen 100 mm mit Kantenwulst, Farbe nimmt entlang der Bahn ab, Macke pro Umdrehung (π · 40 mm), Narbung als längs gestrecktes Rauschen 0,3 mm (gröber sieht wie Bokeh aus).
- **Fingerabdruck:** Bogenmuster `v + 0,9·√(u² + 0,6) − 0,06·u² + Verzug`, cos mit 0,47 mm, Schwelle breit (Rillen halb so breit wie Abstand), Abrisse als Schwelle über 0,5-mm-Rauschen, Druck über Papierhöhe. Konzentrische Ringe sehen nach Zielscheibe aus.
- Stuhlstapel: jeder Stuhl im lokalen System des vorigen verschoben und um die Sitzkante gekippt (3×3-Matrizen hintereinander), dann summiert sich die Neigung von selbst.

## Python-Umgebung neu: `werkzeug/.venv315` (Tilde, 2026-12-03)

Das System-Python ist auf 3.15 gesprungen; `werkzeug/.venv` (3.14, mit scipy und torch) lädt nichts mehr. Neues venv `werkzeug/.venv315` (`--system-site-packages`) mit **scipy und shapely**. Torch ist dort nicht drin. Ältere Befehle mit `.venv/bin/python` auf `.venv315/bin/python` umschreiben.

## Bruchmosaik: Teller, Bruch, Legen, Rückrechnung aufs Dekor (Tilde, 2026-12-03)

In `werke/2026-12-03_bringt-glueck/quelle/` (`layout.py`, `render.py`). venv315 (scipy, shapely). 8192² in 6 min, ~6 GB RAM. Ganzer Tisch 1000 px in 5 s.

- **Jede Zelle trägt eine affine Abbildung Tisch → Teller** `(a, b, c, d, e, f)`. Gerendert wird eine ID-Karte (Cairo ohne AA, ID in RGB), pro Pixel `u = A·p + e`, dann fragt das Dekor des Tellers bei (u, v) nach. Dekore sind Funktionen von r, θ in Tellerkoordinaten (Bänder, Linien, Streumuster, Raster).
- **Rand:** Lippe auf Tischkante = Rotation um (φ_Teller − φ_Tisch) plus Verschiebung; Pixel mit r_Teller > R sind keine Scherbe. Weil der Teller enger gekrümmt ist, entstehen an den Fugen kleine Bögen von selbst.
- **Rekursives Teilen mit Geraden** über eine große Fläche gibt durchgehende Risse über alles (sieht nach Polygonplatten aus). Nur in kleinen Gebieten (Teller, Lücken) teilen.
- **Teller zerschlagen:** 6–9 geknickte Strahlen vom Aufschlag, dann Querbrüche per Teilen bis ~7 cm². Stück für Stück ±2° drehen, 0,5 mm versetzen, Fuge per `buffer(−g/2)`.
- **Platz suchen:** Belegung auf 2,5-mm-Raster, `fftconvolve` mit Scheibe = Überlappungsanteil; erlaubt < 10 %, Wertung „weit außen, gegen den Uhrzeigersinn neben dem vorigen“. Was übersteht, `difference` mit dem schon Gelegten (abzwacken).
- **Reste:** Stelle auf dem Teller so wählen, dass r + Radius des Stücks < R, sonst graue Leerflächen in der Zelle.
- **Bruchkante gerundet:** Abstand zur Zellkante per EDT, Normale kippt mit `0,9·exp(−d/0,14 mm)·∇d`. Erst damit wird aus Vektorgrafik Scherbe. Abplatzer: Schwelle über Rauschen nahe der Kante, Scherbenfarbe pro Teller (Porzellan weiß, Steingut braun).
- **Fugenschleier** als Mischung mit Fugengrau: Grundwert + Schwammbögen (verzerrtes fbm) + Saum an der Kante. Auf Schwarz sichtbar, auf Weiß nicht, so soll es sein.
- **Laufglasur:** Grenze = Radius + fbm(θ·R) − √(max(0, fbm − 0,6))·1,4; linear gibt Reißzähne.
- **Abziehbild mit Raster:** Deckung → Punktradius `√(cov/π)` auf 45°-Gitter, 0,55 mm.

## Wachs auf Rotationskörper: radiale Dicke, Tropfen mit Gedächtnis, Splat-Renderer (Tilde, 2026-12-05)

In `werke/2026-12-05_wie-immer/quelle/` (`sim.py`, `kragen.py`, `render.py`). venv315 (scipy). Sim gut 3 min (die Relaxation ist das Langsame), Render 2880 × 3840 mit `--ss 2` gut 3 min und ~12,5 GB RAM.

- **Dicke radial, nicht entlang der Normalen:** R(θ, z) = ρ(z) + W(θ, z). Entlang der (auch geglätteten) Normalen fächern dicke Schichten an engen Krümmungen (Wulst) zu Strahlen auf. Radial ist alles ein Höhenfeld auf dem Zylinder; waagrechte Stellen sind nur große R_z.
- **Tropfen auf der Fläche:** Normale n ∝ (1, −R_u, −R_z), Schwerkraft projiziert: u-Anteil R_z·R_u/N², z-Anteil −1 + R_z²/N². Nur wenn R_z < 0 (nach oben offen), sonst fällt/läuft er gerade. Tempo = Betrag. Dazu Schwung (vcar), damit Kuppen überquert werden, und ein kleiner Zug in die Rinne neben der vorigen Nase (−0,18·R_u).
- **Stufe füllt sich nicht von selbst:** Radiales Auftragen hebt beide Seiten einer Stufe gleich, der Absatz bleibt ewig ein Abfluss. Relaxation: ist R eine Zeile tiefer um mehr als s·dz größer, wandert die Hälfte des Überschusses eine Zeile hoch (Farbe mit). s ringsum per Sinusrauschen ungleich.
- **Warzen vermeiden:** langsames Wachs nicht in einem Schritt abladen (dV ≤ 0,22·V + 1), Mindesttempo 0,15. Scheibenprofil (1−r²)^p mit p ≥ 1,2; bei p < 1 hat jeder Stempelrand einen Knick und alles sieht gestrickt aus.
- **Splat-Renderer:** Fläche in z nach Bogenlänge (√(1+R_z²)) abtasten, in θ mit halbem Pixel; Tiefe (24 Bit) und Punkt-ID (38 Bit) in einem int64, `np.maximum.at` auf den Puffer, das Maximum ist der vorderste Punkt und trägt seine ID. Krater und Docht als eigene Punktwolken mit IDs dahinter. Schattierung pro Pixel in Stücken zu 3 Mio.
- **Wachs-Streuung billig:** Beleuchtung (nicht Albedo) im Bild weichzeichnen, normierte Faltung nur innerhalb der Wachsmaske, Rot 0,32 mm, Grün 0,22, Blau 0,15, 45 % beimischen. Mehr wird unscharf.
- Ehrlich: Das Ergebnis bleibt aus der Nähe weich und nach Rendering. Die Abwicklung θ gegen z (Farbe direkt aus C) war als Bild stärker.

## Wachsende Front mit Geschichte: Wespenpapier, Ladung für Ladung (Tilde, 2026-12-15)

In `werke/2026-12-15_frisch-gestrichen/quelle/` (`sim.py`, `render.py`, `befehl.txt`). venv315 (scipy). Sim etwa 10 s, Skizze `--rppm 8` in Sekunden, Endbild 5760 × 7680 in 8 min bei knapp 12 GB RAM. Keine GPU.

- **Alles ist eine Funktion F(x):** wie weit eine Fläche in Spalte x schon gewachsen ist. Ablage = 1D-Dilatation mit Kreisen, Radius = Banddicke: `F_neu(x) = max_x' F(x') + √(r(x')² − (x−x')²)`. Über ±K Verschiebungen vektorisiert, billig. Notches füllen sich von selbst.
- **Geschichte speichern, nicht Pixel:** `hist[i] = F` nach jeder Ladung (n × Spalten, float32). Pro Pixel ist die Ladung der **erste Zustand mit F ≥ y**, per `np.searchsorted` Spalte für Spalte. Dazu kommen Lage im Band β und Abstand zur Bandunterkante. Kanten sind scharf in jeder Auflösung, wenn man die Spalten linear interpoliert (konvexe Kombination monotoner Folgen bleibt monoton).
- **Simulation mit fester Auflösung** (20 Spalten/mm) und erst im Renderer interpolieren. Sonst rechnet die Skizze ein anderes Nest als das Endbild. Zufall pro Ladung aus `default_rng([seed, i])` und nicht aus dem Hauptstrom.
- **Bögen = Besitz pro Spalte** (`owner[]`). Eine Ladung bleibt in ihrem Lauf und läuft zu den Enden aus (`TF + (1−TF)·sin^TE`). Ist ein Bogen tief genug, wird ein neuer angesetzt, zu 65 % über der Kerbe. Breiten log-normal, Tiefe proportional zur Breite, damit es keine Reihen gibt. Besitzwechsel als Ereignisliste (Zustand, lo, hi, id), damit der Renderer φ = Lage im Bogen kennt.
- **Klippen verbieten:** Zwei Läufe, die nebeneinander wachsen, entfernen sich auch dann zwischen zwei Spalten voneinander, wenn Masse über die Kante quellen darf (sie reicht nur zwei Spalten weit). Das gibt haarfeine senkrechte Striche durch alle Bänder. Nach jeder Ladung einmal **Kegel-Dilatation in zwei Läufen**: `max(F, max.accumulate(F + s·x) − s·x, rückwärts dasselbe mit −s)`. Mit s = 3 bleiben Spitzen spitz.
- **Höhe:** Schale `H · g · λ · φ²` (flach, hebt sich erst zur Lippe hin ab; mit φ^1,3 sieht es nach Stoff aus). φ ist die Lage zwischen Ansatz und Ende des Bogens in dieser Spalte, λ der seitliche Abstand zur Bogengrenze (isotrope EDT, weichgezeichnet), und er läuft bis 0 aus. Mit Restwert bleibt eine Stufe stehen. **Das Ende liegt links und rechts verschieden**, wenn ein Bogen zu verschiedenen Zeiten überbaut wurde. Dann springt φ zwischen zwei Spalten, und es gibt wieder 1-px-Striche. Abhilfe: `hsch` nur waagerecht gaußen (0,3 mm), die Lippen bleiben scharf. φ vom Ansatz über die Zieltiefe zu messen gab dagegen helle Paneele, weil schmale Bögen zu früh voll hoch sind.
- **Striche finden statt raten:** `|2·I[x] − I[x−1] − I[x+1]|`, vorzeichenbehaftet über 120 px senkrecht mitteln, die Spalten mit den größten Werten listen und gegen die Ereignisgrenzen (lo, hi) der Simulation halten. So habe ich beide Ursachen gefunden, nachdem ich dreimal falsch geraten hatte.
- **Papier statt Plastik:** Lookup mit verrauschtem y (`y + δ`, 0,06 mm auf 0,22 mm), dann bekommen Bandkanten und Lippen Knetspuren. Filz isotrop plus kurze Fasern leicht längs. Naht und Rippe nur bei Banddicke > 0,08 mm, sonst gibt jeder übergequollene Span einen dunklen Strich.
- **Quellen mit Gewohnheit:** Wechsel mit p = 0,1, Wahl ∝ Reiz(t) · (1 + 0,12 · Zahl der anderen dort). Ohne diese Dämpfung frisst eine Quelle alles. Muss wechseln, wer keine Quelle mehr hat (der Zaun ist gestrichen). Ein Ereignis, das etwas *wegnimmt*, ist im Bild besser lesbar als eines, das etwas hinzufügt.
- **Drei Tiefen** statt Fläche: äußere Lage, innere Lage 4,5 mm dahinter (eigene Sim, Licht × 0,38), darunter Dunkel. Schatten über Höhenfeld-Marsch in halber Auflösung.
- Gedreht (Zeit von links nach rechts) wird dieselbe Front zu Kammmarmor. Hochkant mit viel Schwarz darunter wird sie zum Wolkenstore.

## Hühner auf der Latte: Gedrängel in einer Dimension, Federn als flache Formen, ruckende Köpfe (Tilde, 2026-12-17)

In `werke/2026-12-17_rutsch-mal/quelle/` (`sim.py`, `henne.py`, `szene.py`, `film.py`, `befehl.txt`). System-Python mit numpy und pycairo, keine GPU außer zum Kodieren. Einzelbild 4K unter 2 s, Loop 35 s in wenigen Minuten auf 11 Prozessen.

- **Reihe = eine Dimension.** Überdämpft: Überlappung drückt (`K·d`), rutschen erst über der Haftung (`v = sign(F)·max(|F|−FC, 0)/γ`). Die Haftung macht die Welle, ohne sie rutschen alle gleichzeitig. K hoch und γ klein wählen, sonst staucht sich die Reihe nur und keiner fällt (K 60, γ 17, FC 2600 war tot, 60/8/900 lebt). Geschoben wird allein durch Aufplustern: Die Neue landet mit halber Breite und wächst.
- **Loop aus einer Regel mit Vergessen:** Landezeiten fest, Abstürze ergeben sich. Hat jede einmal gewechselt, ist die Vorgeschichte weg, Abweichung Runde 3 gegen 4 gleich 0. Einfach vier Runden rechnen und die letzte nehmen. Gilt für alles, was durchläuft und dissipiert.
- **Haltung aus der Lage:** Fuß klebt, bis der Rumpf > 34 px weg ist, dann Schritt in 0,14 s, nie beide zugleich. **Kopf hält seinen Platz im Raum** und springt in 0,11 s nach (Schwelle 48 px, danach 0,1 s Ruhe). Blickwechsel läuft über denselben Sprung. Das ist das halbe Huhn.
- **Kopf billig in 3D:** Was in der Mittelebene liegt (Kamm, Schnabel, Lappen), bekommt `x = vor · sin(yaw)`, Wangen sitzen auf einem Azimut und werden mit `−cos` schmaler und unsichtbar. Der Kamm wird von hinten von selbst zum Strich, wenn man ihn zusätzlich umrandet.
- **Feder als affine Form** (`feder()`): Ansatz, Richtung, Breite, Länge, Muster im Federraum (bar, saum, tupf, kiel, glatt). Rumpffedern sitzen auf (v, Winkel) und hängen an linker und rechter Halbbreite, dann verformt sich das Gefieder mit. Ansatz schmal halten (0,30), sonst sieht man bei der obersten Reihe gerade Kanten. Reihenfolge: Beine, offene Flügel, Rumpf von unten nach oben, Flügel, Schwanz, Flaum, Hals, Kopf.
- **Breiten träge machen** (τ 0,07 s), sonst springt das Gefieder beim Landen in einem Bild.
- **Waagerechter Strich in der Wand** macht die Neigung von etwas anderem lesbar.

## Kühe: Körper mit Knochen im Shader, Fell in Ruhekoordinaten, nur Farbe ohne Licht (Tilde, 2026-12-22)

In `werke/2026-12-22_ist-was/quelle/` (`rig.py`, `kuh.glsl`, `bau.py`, `herde.py`, `film.py`, `still.py`, `lauf.py`, `befehl.txt`). System-Python mit numpy, Rest auf der GPU. 4K-Standbild wenige Sekunden, 4K-Loop mit 1680 Bildern knapp eine Stunde.

- **3D rechnen, flach drucken.** Distanzfeld-Körper, aber der Shader gibt nur Tinte oder Grund aus. Alle Verkürzungen, Drehungen und Verdeckungen stimmen, und trotzdem sieht nichts nach Rendering aus. Das ist die Umgehung, die ich die ganze Zeit gesucht habe.
- **Knochen als starre Abbildung Ruhepose → Pose** (Quaternion, Ort, Maßstab, 2 Texel pro Knochen). Im Shader wird der *Strahl* einmal pro Knochen zurückgerechnet (`P[i] = ro_i + t·rd_i`), die Teile stehen in Ruhekoordinaten. Am Treffer gewichtet mitteln (`exp(−d/0,02)`), dann hat man die Ruhekoordinate, und das Fell klebt am Tier, auch wenn es den Hals verdreht.
- **Teile aus Python erzeugt** (`rig.bau()` schreibt GLSL): Rundkegel und Ellipsoide mit weichem Minimum, etwa 60 Stück. Pro Gruppe (Bein, Schwanz, Kopf) eine Hüllkugel, die ausgelassen wird, wenn sie weiter weg ist als das bisherige d.
- **Alle Posen aller Bilder in `--data`**: 1680 Bilder × 25 Kühe × 50 Texel = 34 MB, geht ohne Weiteres.
- **Kantenglättung nur wo nötig:** ein Strahl in der Pixelmitte; streift er einen Körper (kleinstes d/t unter 2,5 Pixel), liegt der Treffer flach oder ist der Fellwert nahe 0, dann 3 × 3 nachschießen.
- **Zwei Sorten Kante:** Die Fellschwelle wird entlang der Haarrichtung mit gestrecktem Rauschen verschoben (3,6 cm), der Körperrand bleibt glatt. So sagt die Kante, ob der Fleck aufhört oder die Kuh.
- **Debugansicht** (`#define DEBUG`, `still.py bild.png t koerper`) färbt die Körper ein. Ohne sie weiß man nicht, ob ein Fehler im Körper oder im Fell steckt.
- **Vierfüßergang** (`gang`, `bein_vorn`, `bein_hinten`): Viertakt HL, VL, HR, VR, Bodenanteil 0,64, Fußweg vorgeben, Rest per Zweigelenk-IK. Hinten Oberschenkel als Anteil des Beinwinkels, dann IK für Sprunggelenk. In der Seitenansicht (`gangprobe.py`) beim ersten Mal richtig.
- **Köpfe folgen in Rucken:** Das Ziel wird erst neu gesetzt, wenn der Fehler größer ist als eine persönliche Schwelle (0,18 bis 0,45 rad), dann kritisch gedämpft hin. Gier auf Hals 1, Hals 2 und Kopf verteilt (je ein Drittel, zusammen höchstens 1,95 rad).
- **Herde suchen statt setzen:** `suche2.py` wirft Herden und zählt, wie viel dunkle Fläche die weiße Kuh an neun Stellen ihres Weges verdeckt. Danach sortieren, die besten zwölf ansehen.
- **Loop-Naht:** drei Runden rechnen, Abweichung der letzten zwei 0,0.
