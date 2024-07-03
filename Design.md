Das Design convertiert die Liste der Piet Commands in ein Bild, das von einem Piet Interpreter verarbeitet werden kann.

# Grundkonzept
Bei Piet gibt es einen Pointer, der durch Farbblöcke läuft. Bei einem Farbwechsel wird ein Command ausgeführt.

Für das Kompilieren aus einer anderen Sprache verwenden wir Blöcke. Das Konzept besteht darin, dass das Programm eine Grundreihe abläuft. In der Grundreihe wird der aktuelle Wert auf dem Stack abgefragt und mit einer Blocknummer verglichen. Bei einer Übereinstimmung läuft das Programm den angehängten Block ab. Nach Ablauf des Blocks wird die Nummer des nächsten Blocks auf den Stack gepusht. Dann läuft das Programm weiter beim Start der Grundreihe. So wird dann wieder der aktuelle Wert auf dem Stack mit den Blocknummern verglichen. Das ermöglicht es, Schleifen und sogar Funktionen zu realisieren.

Die Grundreihe bleibt immer gleich und wiederholt sich, bis auf die Größe des Push Blocks, der für die Blocknummer benötigt wird. Der Ablauf ist folgender:
- Duplicate: Dupliziert den aktuellen Wert auf dem Stack, der die Nummer des Blocks ist, in den gesprungen werden soll.
- Push: Die Nummer des angehängten Blocks wird auf den Stack gepusht.
- Sub: Die beiden Werte auf dem Stack werden voneinander abgezogen. Wenn das Resultat 0 ist, dann stimmen die Nummern überein.
- Not: Wenn der Wert nicht 0 ist, wird er 0. 0 wird zu 1. Das bezweckt, dass der nächste Command richtig ausgeführt wird.
- Pointer: Der Pointer dreht sich um den Wert, der auf dem Stack liegt. Das heißt, dass wenn die Nummern übereinstimmen, wird der Pointer gedreht.

Wird in den Block gesprungen, dann wird noch einmal Pop ausgeführt um die Blocknummer, die noch auf dem Stack liegt, zu entfernen.

# Bildgröße ausrechnen
Das Bild muss erstellt werden, bevor man darin die Pixel setzen kann. Dafür wird die Breite und Höhe benötigt. Die Breite lässt sich einfach berechnen. Sie berechnet sich wie folgt:
- Breite = Rand_Pixel + Anzahl_Blöcke * Block_Breite
Die Höhe ist allerdings in der Compact Version des Parsers nicht so leicht vorherzusagen. Deshalb werden in der Compact Version des Parsers erst alle Blöcke generiert und dann die Höhe bestimmt.

## Höhe für Basic Version
Die Höhe ist nicht so leicht zu ermitteln wie die Breite. Dafür werden drei verschieden Zahlen addiert:
- Grundlegende Höhe
- Zusätzliche Höhe nach oben
- Höhe des höchsten Blocks

### Grundlegende Höhe
Die Basishöhe schließt die Pixel oben und unten ein. Das sind insgesamt 7 Pixel.

### Zusätzliche Pixel oben
Jeder Block hat eine Breite von 7. Zur Überprüfung, ob in den Block gesprungen wird, ist ein Farbblock mit der entsprechenden Größe oben angehängt. Die Blöcke haben eine Breite von 6 Pixeln. Einer ist standardmäßig immer in der Reihe. Das bedeutet, dass wenn die Blocknummer größer als 13 ist, weitere Reihen oben ans Bild angehängt werden müssen. Jede 6 Pixel muss eine Reihe nach oben angehängt werden. Die Formel dafür:
- Zusätzliche_Pixel_oben = Max(0, (Höchste_Block_Nummer - 2) / 6 - 1)

Die zusätzlichen Pixel werden auch noch in einer Klassenvariablen gespeichert. Die Zahl wird später beim Setzen der Pixel zum y-Wert addiert.

### Höhe des höchsten Blocks
Hierfür wird die Höhe jedes Blocks ausgerechnet und verglichen. Für jeden Command wird 1 addiert. Beim Pointer Command werden stattdessen 4 addiert. Beim Push Command und beim Pointer Command wird zusätzlich ausgerechnet, wie hoch die enthaltenen Blöcke sind.

## Höhe für Compact Version
Die Höhe des Bildes für die Compact Version lässt sich leichter berechnen, weil schon die Blöcke generiert wurden. Hier werden die höchste Blockhöhe und die höchste Chooser Höhe addiert.

# Grundpixel setzen
Die Grundpixel bestehen aus folgenden Bereichen:
- Oben links: Der Pointer wird an die richtige Position gelenkt. Zusätzlich wird die Nummer des Startblocks gepusht, i.d.R 1.
- Unten links: Der Codel Chooser wird zurückgesetzt. Ist wichtig für den korrekten Ablauf des Bildes. Was der Codel Chooser ist kann im Piet Wiki nachgelesen werden. Ist nicht für die Compact Version nötig.
- Rechts: Wenn in kein Block gesprungen wurde, dann terminiert das Programm.
- Grundreihe: Die Grundreihe überprüft, ob in einen Block gesprungen werden soll.

# Main Loop
Der Main Loop unterscheidet sich für die Versionen.

## Basic Version
In der Parse Funktion wird nach den Grundpixeln durch jeden Block iteriert. Bei jedem Block wird folgendes ausgeführt:
- Die aktuelle Blockposition wird gesetzt.
- Der yOffset wird auf 0 zurückgesetzt.
- Hue und Shade werden auf die Farbe dunkelgrün zurückgesetzt.
- Für jede Operation wird "Paint Operation" ausgeführt.
- Es wird "Paint Operation" für NOOP ausgeführt. Das ist nötig, weil ein zusätzlicher Pixel gesetzt werden muss. Piet Commands werden beim Farbübergang ausgeführt.

### Paint Operation
Zuerst wird der Pixel mit der aktuellen Farbe gesetzt. Beim Push und Pointer Command werden entsprechend mehr Pixel gesetzt. Das geschieht durch geschicktes iterieren des x und y Offsets.
Dann wird yOffset erhöht für den nächsten Command. Danach wird Hue und Shade entsprechend des Commands verändert.

### Pixel setzen
Das Setzen der Pixel benötigt 3 Werte:
- X Pos: Block_Position * 7 - xOffset
- Y Pos: 5 + Zusätzliche_Pixel_oben + yOffset
- Farbe: matrix_of_color[Hue][Shade] (Zugriff auf eine Farbmatrix mit der aktuellen Farbe)

## Compact Version
Die Parse Funktion teilt sich wie folgt auf:
- Alle Blöcke und Chooser generieren
- Breite und Höhe ausrechnen
- Bild auf weiß initialisieren
- Grundpixel setzen
- Ruft paint für alle Blöcke mit x und y offset auf

### Kompakte Push Blöcke
Push Blöcke lassen sich kompakter gestalten. Dafür wird die Zahl in ihre Ziffern aufgeteilt. Dann wird die Zahl, die auf dem Stack liegen soll, nacheinander aufgebaut. Man multipliziert die vorhandene Zahl mit 10 und addiert die Ziffer, für alle Ziffern. Angenommen wir haben die Zahl 234. Die Ziffern sind 2, 3 und 4. Es wird mit der ersten Ziffer begonnen:
- Push 2
- Push 10
- Multiply
- Push 3
- Add
- Push 10
- Multiply
- Push 4
- Add

Mit dieser Abfolge erhält man 234 auf dem Stack. Damit spart man sich viele Pixel, vorallem bei großen Zahlen. Dieses Konzept wird in dem Chooser und dem Block verwendet.

### Chooser
Der Chooser ist der Entscheider, ob in einen Block gesprungen wird. Um hier die kompakten Push Blöcke zu verwenden muss von oben begonnen werden. Dafür wird eine Leiste links aufgebaut. Dann werden von oben die Operationen abgearbeitet. Unten angekommen wird nach rechts gewendet und entscheidet, ob in den Block gesprungen wird.

### Block
Hier werden die Operationen eines Blocks in Farben umgewandelt. Man arbeitet in Schlangenlinien nach unten. Bei Push Blöcken wird die Schlangenlinie temporär ausgesetzt. Man kann einige Pixel sparen, wenn man auf Kollisionen achtet und meidet. Der Pointer kann Schlangenlinien abfahren, indem man den Codel Chooser mit gebraucht. Dafür wird bei einer Wende von links nach rechts ein Farbblock mit 3 vertikalen Pixeln gesetzt. So springt der Pointer an die rechts untere Position des Farbblocks und der Pointer macht bei der nächsten Operation weiter. Schwarze Balken blockieren, dass der Pointer in eine ungewollte Richtung fährt.