# Grundkonzept
**Was macht der BasicBlock Programmteil?**\
Dieses Modul bekommt den AST-Baum und wandelt diesen in einen Kontrollflussgraphen um, 
der als Knoten BasicBlocks besitzt.

BasicBlocks sind Code-Teile, die komplett linear ausgeführt werden (Zeile für Zeile).
Innerhalb der Blöcke gibt es keine Sprünge.
An den Anfang der Blöcke können mehrere Sprünge führen und vom Ende eines Blockes können mehrere
Sprünge wegführen.

Dieser Kontrollflussgraph wird an das nächste Team als Liste weitergegeben.
Die Elemente in der Liste sind BasicBlock Objekte (Java) und haben mindestens eine "next"-Variable,
die den (Listen-)Index des folgenden BasicBlocks angibt.
Innerhalb der BasicBlock-Elemente liegt der linear auszuführende Code (in der Form: Teilstück des AST-Baums).

Funktionsdefinitionen liegen auch als Blockabfolge in dieser Liste.
Zusätzlich zur Liste wird (dem nächsten Team) eine HashMap mitgegeben, die die Namen der Funktionen (als Key) in Verbindung mit der 
Position (in der BlockListe) des ersten Blockes der Funktionsdefinition (als Value) speichert.

Trifft man auf einen BasicBlock vom Typ FunCallBlock, so kann man anhand des Namens in der HashMap nachschauen, wo man für die Definition der Funktion
hinspringen muss.

# Block-Typen 
_(werden in Datenstruktur weitergegeben, alle Block-Klassen für folgendes Team interessant !)_\
Für die sinnvolle Verteilung des Kontrollflusses werden verschiedene Arten von BasicBlöcken benötigt.
Diese erben jedoch alle vom grundlegenden BasicBlock (BBlock):
Werden die geerbten Variablen andersartig oder besonders verwendet (verglichen mit dem BBlock), dann werden die Variablen noch einmal aufgeführt.

> Das Schema für die Variablendarstellung ist wiefolgt:
> - **variablenName (variablenTyp) [Geerbt von]:** Beschreibung

## BBlock (Basic Block)
Standard BasicBlock; sämtliche weiteren Blöcke erben direkt von BBlock
- **positionInArray (int):** Eigener Index im Bezug der Gesamt-Liste
- **next (Integer):** Index des folgenden BBlocks in Bezug der Gesamt-Liste
- **body (List<Node>):** Programminhalt; alle Instruktionen innerhalb sind linear

## CondBlock (Conditional Basic Block)
Entscheider-Block; besitzt einen weiteren, alternativen Index für Entscheidungsfindung
- **alt (Integer):** Index eines BBlocks für eine False-Entscheidung
- **next (Integer) [BBlock]:** Index eines BBlocks für eine True-Entscheidung
- **body (List<Node>) [BBlock]:** Entscheidungsformel; "condition"-Node

## FunCallBlock (Function-call Block)
Funktionsaufruf; beinhaltet den Namen der aufgerufenen Funktion, die übergebenen Parameter, und ein Rückgabeobjekt
- **parameterList (List<Node>):** Inhalte der übergebenen Parameter (aus Aufrufsicht)
- **nameOfFunction (String):** Name der definierten Funktion
- **returnObject(FunctionTempReturn):** Platzhalter-Variable, in die der Return-Value gelegt wird
- **next (Integer) [BBlock]:** Index des nächsten BBlocks **NACH** dem Funktionsablauf

## FunDefBlock (Function Definition Block)
Funktionsdefinition; beinhaltet eine Parameter-Liste aus Funktions-Perspektive; Das Ende einer FunDefBlock
- **parameterList (List<Node>):** Definition der Parameter (aus Funktionssicht)

## TermBlock (Termination Block)
Terminator-Block; ist nur zur Vollständigkeit definiert, besizt keinen Inhalt.

# Weitere Klassendefinitionen
_(hauptsächlich nur intern genutzt - Ausnahme: BlockLists Klasse (definiert in der BBMain Klasse)._\
_BlockList ist der Container, der an das folgende Team übergeben wird und die Datenstruktur enthält -> für folgendes Team interessant !)_

## BBMain
Zentrale Parser-Klasse; der gesamte Programmablauf verläuft hier

### BlockLists
Interne Übergabe-Klasse; beinhaltet die BBlock-Liste und eine FunctionIndex-HashMap
- **blockList (List<BBlock>):** Indizierte Liste aller angelegten BBlocks
- **functionIndexMap (HashMap<String,Integer>):** Liste der hinterlegten Funktionen mit Index zum startenden Funktions-Block


### parse (Node rootNode): BlockLists
Aufgerufene parse-Funktion; erhält Programm-Node vom AST als Parameter und gibt BlockLists-Objekt mit einer BBlock- und Funktionsindex-Liste zurück.<br>
Algorithmus iteriert linear durch den body der Programm-Node und untersucht jedes Element, ob es sich dabei um eine Variablendeklaration oder um eine Funktionsdefinition handelt.<br>
Bei einer Variablendeklaration wird jene Deklaration direkt in den zuvor erstellten Start-Block eingefügt, bei einer Funktionsdefinition wird ein neuer BBlock erzeugt und der Inhalt der Funktion in dessen body eingefügt. Anschließend wird die Funktion walktree() mit dem neu erstellten Funktionsblock aufgerufen. Wenn es sich bei der behandelten Funktion um die main-Funktion handelt, wird zusätzlich die next-Referenz des Start-Blocks auf den Index des main-Blocks gesetzt

### walkTree (BBlock blockOfCode): void
Liste von Nodes für lineare Abläufe deklarieren
Liste der Nodes linear durchiterieren und Fallunterscheidung:
- Function call
- Binary expression
- While Statement
- Else Statement
- If Statement 
- Declaration

In nahezu jedem Fall wird eine Kombination aus der splitblock()- und der createFork()-Methode verwendet 

### splitBlock (BBlock oldBlock, List<Node> stayBehind): BBlock
„Standard“-Split eines Blocks in zwei Blöcke<br>
Die Nodes der stayBehind-Liste bleiben im ursprünglichen Block zurück,  alle weiteren Nodes werden in den neu angelegten BBlock gespeichert und per return zurückgegeben

### createFork (BBlock oldBlock, List<Node> leftPath, List<Node> rightPath, Node condition): List<BBlock>
OldBlock wird in einen ConditionBlock umgewandelt und mit der condition-Node gefüllt.<br>
Ein bzw. Zwei neue Blöcke werden erzeugt als true- bzw. Else-Blöcke, deren Bodys mit den jeweiligen Node-Listen gefüllt werden, diese beiden Blöcke werden per return ausgegeben.

### addBefore (BBlock addBlock, BBlock oldBlock): void
AddBlock wird in die BlockLists-Struktur eingefügt, sodass der addBlock vor dem oldBlock eingepflegt wird.

## SearchFunCall
Die Klasse SearchFunCall bietet (Such-)Funktionalitäten, um alle Funktionen in bestimmten Verschachtelungen zu finden.
Gefundene Funktionen werden in der Verschachtelung durch einen FunctionTempReturn ersetzt.
Dies wird in der BBMain Klasse genutzt, um diese Funktionen vor der Verschachtelung einzufügen ("vorzuziehen").
Das Ergebnis jeder Funktion wird dem FunctionTempReturn Objekt zugeordnet, welches schon in der Verschachtelung steckt.
Dies verbessert die Lesbarkeit des Codes (der dann in BasicBlock Struktur daliegt) und vereinfacht die Bearbeitung durch das nächste Team.

Beispiel:
`x = subtract(5, add(3,1));` wird zu:

`temp1 = add(3,1);`
`temp2 = subtract(5, temp1);`
`x = temp2;` 

Es wird (bisher) in "Declaration", "Binary Expression" und in den Argumenten von "Function Call" gesucht und vorgezogen.
## FunctionTempReturn
FunctionTempReturn erbt von Node und stellt eine spezielle Variable da:
Die Variable, in die das Ergebnis einer Funktion gelegt wird (wenn eine Funktion vorgezogen wird.

Der einzige Grund, weshalb diese Variable 
speziell ist bzw. eine neue Node rechtfertigt: hier wird zu Compilezeit eine neue Variable definiert-> damit nicht
durch Zufall eine Variable definiert wird, die vorher schon vom Benutzer definiert wurde (->error: Variable mit gleichem Namen),
werden diese Variablen speziell markiert.

## funCallInfo
Datenklasse, die einige Informationen beinhaltet, die gebraucht werden, um einen FunctionCall-BBlock zu erstellen.
Wird intern genutzt, um die Informationen von in Verschachtelungen gefundenen Funktionen  zu bündeln, damit diese dann als
eigene Function Calls "vorgezogen" werden können.











