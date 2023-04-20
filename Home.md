# Situation
Es müssen jeweils zwei Dateien importiert werden, einmal eine Excel-Datei im alten Format, und eine CSV, und müssen anschließend angezeigt werden. Hierbei handelt es sich um eine Liste von Personen und eine Einkaufsliste. Danach müssen sie verknüpft werden, um bildlich darzustellen, wer was gekauft hat. 
# Herausforderungen
Es sollte eine möglichst stabile Lösung sein, die nicht so leicht abbricht. 
Entwickelt wurde die Lösung für einen Rechner, auf dem kein Microsoft Office installiert. Da es sich bei der Excel-Datei um eine binäre Datei handelt, muss ein entsprechendes Tool gefunden werden, das diese Aufgabe erfüllen kann. (Verwendung von Microsoft Office Interop nicht möglich.)
# Lösungsskizze
Suchen nach einem geeignetem Tool zum Importieren von Excel-Dateien. Die CSV können durch ein Self-Made-Tool importiert werden. 
Dazu braucht man eine Liste von Entities vom Personenstamm, der Einkäufe und für die Darstellung des Endergebnisses. 
# Lösungsweg
1. Gefunden habe ich das Nuget-Paket **„ExcelDataReader.DataSet“** 
2. Das hat die schöne Funktionalität, dass die Daten in nicht typisierte DataTables importiert werden können, CSV-Dateien inklusive. 
3. Beim Einsatz des DataGridViews ergibt sich, wenn beim DataSource ein DataTable angegeben wird, dann bleibt der Inhalt ohne weiteres editierbar und man kann Zeilen hinzufügen oder löschen. Daher benutze ich beim DataSource DataTables als Daten-Container für den Import. 
4. An für sich könnte man das Endergebnis ebenfalls in einem DataTable halten, nur wenn man auf strenge Typisierung wert legt, dann macht wiederum eine Liste von Objekten durchaus Sinn. 
5. Das Umwandeln der Data-Tables nach List of Objects erfolgt mit einem Codeschnipsel, den ich im Internet gefunden und anpassen musste.
# ToDo
* Die Anwendung soll über einen Link im Startmenü gestartet werden können. 
* Ein Export der Ergebnisse nach PDF würde erfordern, dass ich mir weitere Pakete von Nuget installieren muss und mich mit deren Funktionalität vertraut machen muss. Erfordert zusätzliche Arbeit. Ich gehe davon aus, dass dies entfallen würde, hätte ich Excel installiert.
# Bekannte Bugs
* Nach dem Editieren der neuen Zeile im DataGrid werden die Zeilen zuvor bei der Kartennummer und Betrag ebenfalls editierbar. Direkt nach dem Laden sind sie das nicht.
* Beim Editieren der neuen Zeile wird sofort eine neue Zeile eingefügt, obwohl die Zeile noch nicht zu ende editiert wurde.
* Beim Editieren einer Zeile ist nur die entsprechende Zelle und nicht die ganze Zeile im Edit‑Mode.
