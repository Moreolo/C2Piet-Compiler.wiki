Die Schnittstelle zwischen Piet und Design enthält die Piet Commands. (einige Assembly-commands + roll, pointer)
Die Commands werden als LinkedList übergeben und enthalten die einzelnen Blöcke.
Die Blöcke bestehen wiederum aus ihrer Nummer und einer Liste an Commands.

### Conditions

Dadurch, dass es nur einen atomaren Vergleichsoperator "greater" gibt, müssen die anderen Vergleiche simuliert werden:
(Wahr oder Falsch werden durch 1 bzw. 0 dargestellt)

"<" : Werte auf dem Stack tauschen und dann den greater-Command ausführen

">=" : gleiche Operationen, wie bei "<" und dann Wert mit dem "not" Command umkehren

"<=" : greater-Command und Wert dann mit "not" umkehren

"==" : Vergleichswerte von "<" und ">" addieren und "not" ausführen -> falls Wert auf Stack 1 ist, sind die beiden Vergleichswerte gleich

### Stackbelegung

Der Stack ist folgendermaßen belegt:
1. globale Variablen
2. Parameter
3. lokale Variablen
4. momentane Operationen

Es wird ein Zähler mitgeführt, welcher die momentane Größe des Stacks repräsentiert. Dies wird gebraucht falls man globale Variablen/Parameter aus dem Stack "graben" muss. Um an z.B. die 3. Variable zu kommen, muss man die Stackgröße - 3 pushen und dann mit -1 rollen.

### Funktionen

Funktionen sind Call-By-Value implementiert
Ist aufgeteilt in Funktionsdefinition und Funktionsaufruf
In dem Block Funktionsdefinition wird die Logik der Funktion behandelt.
Der Block Funktionsaufruf schickt dem Block Funktionsdefinition zum einen die Position, zu der wieder zurückgesprungen werden muss, also der Block nach dem Funktionsaufruf. Zum anderen gibt er auch die Parameter mit, welche dann auf den Stack gelegt werden. Der Funktionsaufruf wird aus anderen Blöcken extrahiert, damit Expressions leichter zu verarbeiten sind und die Parameter direkt auf den Stack gelegt werden können, ohne darauf achten zu müssen, ob über den globalen Variablen schon etwas auf dem Stack liegt.

## Return

Beim Funktionsaufruf wird der Return-Punkt in eine Liste geschrieben. Sobald auf ein "returned" wird, wird der oberste Wert aus der Liste genommen und als nächstes ausgeführt. So wird sichergestellt, dass auch bei geschachtelten Funktionsaufrufen immer zum richtigen Punkt gesprungen wird.

### übergebene Commands

Die Commands bestehen aus einem Enum (ihrem Command) und zwei Werten. Die zwei Werte sind meistens -1 außer bei drei Commands.
Bei dem Command "push" wird der erste Wert mit der Zahl belegt, die gepusht werden soll. 
Bei dem Command "pointer" wird der erste Wert mit dem nächsten Block bei Wahr belegt. Der zweite Wert wird mit dem nächsten Block bei Falsch belegt. 
Bei dem Command "roll" wird die erste Zahl mit der Anzahl an Elementen belegt, welche vom Stack "gerollt" werden. Die Zweite Zahl ist die Anzahl der Drehungen.