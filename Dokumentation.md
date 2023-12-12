# **Dokumentation: Hangman**

Melissa Bartels, Nicole Jaufmann, Helene Kimpel, Friederike Egner, Lana Klein

**Inhaltsverzeichnis**

1 Hangman Spielanleitung
	
2 Erste Vorüberlegungen	

3 Arbeitseinteilung und Git Hub	

4 Endgültiger Code

## **Hangman Spielanleitung**
Hangman ist ein einfaches Buchstabenratespiel. Im Deutschen ist es bei den meisten unter dem Namen Galgenmännchen bekannt. 

Benötigt werden üblicherweise Stift und Papier. Es können beliebig viele Mitspieler mitspielen, häufig sind es jedoch nur zwei. Der erste Spieler denkt sich jetzt ein beliebiges Wort aus. Anstatt der Buchstaben zu schreiben, markiert er die einzelnen Buchstaben durch Striche „_“. Der andere Spieler beginnt jetzt einzelne Buchstaben zu erraten. Sollte der Buchstabe in dem Wort vorhanden sein, trägt der erste Mitspieler den Buchstaben an passender Stelle ein. Falls der Buchstabe mehrfach vorkommt, wird er an all diesen Stellen eingetragen. Ist der Buchstabe jedoch nicht in dem Wort vorhanden, wird der erste Strich des Galgenmännchens gemalt. Der erste Spieler würde gewinnen, wenn die Zeichnung des Galgenmännchens vervollständigt ist. Der ratende Spieler würde gewinnen, wenn er das Wort errät, bevor das Galgenmännchen vervollständigt wird.

Es gibt verschieden Varianten des Galgenmännchens, sodass der der ratende Spieler verschieden viele Versuche hat, das Wort zu erraten. Je nach Schwierigkeitsgrad schwankt die Anzahl meist zwischen 10 – 15 Versuchen.

![galgenmännchen bild](https://play-lh.googleusercontent.com/P5-sFBrl6SRilx3XZEz_b5Hqw4V-7ftTC56hnkk-_nWDbcnmXjoAaS6oFzqvdFC6K0w)
 
## **Erste Vorüberlegungen**
* 	40 Wörter rausuchen, die erraten werden können
* 	Benutzer spielte gegen Computer
* 	Computer sucht random ein Wort aus. Dies wird mit _ angezeigt
* 	Dann fragt Comupter den Benutzer nach einem Buchstaben
* 	Buchstabe richtig: er wird an passender Stelle eingetragen! Beachte: doppelte Buchstaben in einem Wort
* 	Buchstaben nicht enthalten: Computer malt ersten Strich des Galgenmännchens "Falsch geraten!"
* 	Buchstabe schon geraten: Computer gibt zurück, dass schon geraten wurde
* 	Falsche Zeichen, Zahlen oder mehrere Buchstaben: Computer sagt „Cheater“!
* 	Wie sieht Galgenmännchen aus? Wie viele Striche (falsche Versuche) gibt es?		->Recherche/ausprobieren mit ASCII 
* 	Verlieren: neues Bild, alles andere weg "Du hast leider verloren. Das richtige Wort wäre gewesen: ____"
* 	Gewonnen: neues Bild, alles andere weg "Herzlichen Glückwunsch! Du hast gewonnen! Das Wort ist ___"

## **3 Arbeitseinteilung und Git Hub**
Die in den Vorüberlegungen festgelegten Schritte werden auf die einzelnen Gruppenmitglieder verteilt. In Git Hub ist ein eigenes Repository erstellt worden. Alle Mitglieder der Gruppe sind auch gleichzeitig Contributors und können am Projekt weiterarbeiten. In der Main ist der grundlegende Code, für den jedes Mitglied einen Part geschrieben hat. Probleme, die hier noch auftreten, werden jetzt in einzelnen Branches versucht zu lösen.

**Die Aufgaben wurden folgendermaßen aufgeteilt:**
* **Friederike:** Sucht 40 Wörter heraus, die am Ende erraten werden können.
* **Helene:** Kümmert sich um die while-Schleifen, also um das, das ausgeblendet wird, je nachdem welches Zeichen eingegeben wird.
* **Nicole:** Gestaltet das Galgenmännchen, sodass der ratende Spieler 6 Versuche hat, und die Reihenfolge, in der die Striche angezeigt werden.
* **Melissa:** Definiert, welche Sätze angezeigt werden, wenn man verliert bzw. gewinnt.
* **Lana:** Schreibt die Dokumentation und erstellt die Präsentation.

Die Aufgabe von allen Gruppenmitgliedern ist es, Probleme im Code zu suchen und zu versuchen diese zu beheben. Dies geschieht alleine daheim, aber auch in Videokonferenzen, die regelmäßig stattfinden, oder in persönlichen Treffen. In den Meetings besteht außerdem die Möglichkeit sich gegenseitig zu helfen und auch sich außerhalb von Git Hub auf den neuesten Stand zu bringen.

## **4 Endgültiger Versuch**
### **(3.1 Versuch 1**
Vor dem Treffen am 6.12 hat jedes Mitglied die Aufgabe angefangen, die ihm zugeteilt worden ist. Im Meeting dann werden die Codes zusammengeführt. Dabei ergeben sich einige Probleme, die im Folgenden dann besprochen werden.

Probleme | Lösungsansätze

Galgenmännchen nach einer Buchstabeneingabe schon fast vollständig. | Die Benennung der cases wird verändert, sodass anstatt case 6 case 0 als Erstes im Code steht.

Buchstaben, die geraten werden, entweder falsch oder anscheinend schon geraten, auch wenn dies nicht der Fall ist oder der Code von Neuem ausgeführt wird. | Einen Punkt finden, an dem ein break in die Schleife eingebaut werden könnte oder anderen Fehler in der Schleife finden.

Striche, die für die Buchstaben stehen, werden nicht angezeigt. | Einfügen eines neuen Strings.

Buchstaben, die richtig erraten werden, werden nicht anstatt des Striches angezeigt. | 

### **3.2 Versuch 2**
Während des Treffens am 6.12 werden einige der Probleme aus Versuch 1 gelöst, einige der Probleme bleiben jedoch bestehen.  Zum einen ist die Reihenfolge, in der das Galgenmännchen angezeigt wird, jetzt richtig. Die cases sind unbenannt worden, sodass case 0 jetzt als Erstes im Code steht und nicht case 6 wie im vorherigen Versuch. Außerdem ist ein neuer String eingefügt worden. Dieser sorgt dafür, dass die Striche jetzt an Stelle der Buchstaben angezeigt werden. Für die anderen beiden Probleme sind bisher keine Lösungen vorhanden.)
 
Die while-Schleife läuft solange, wie die Anzahl der falscheEingaben kleiner als 10 ist. Dies bedeutet, dass der Spieler bis zu 10 falsche Eingaben machen darf, bevor das Spiel endet.
System.out.print("Gib einen Buchstaben ein: ");: Gibt eine Aufforderung aus, einen Buchstaben einzugeben.
char eingabe = scanner.next().toLowerCase().charAt(0);: Nimmt die Eingabe des Spielers entgegen, wandelt sie in Kleinbuchstaben um und speichert den ersten Buchstaben in der Variable eingabe.
if (!Character.isLetter(eingabe)): Überprüft, ob die Eingabe ein Buchstabe ist. Falls nicht, wird eine Fehlermeldung ausgegeben, und die Schleife wird erneut durchlaufen.
if (bereitsGeraten(eingabe, gerateneBuchstaben)): Überprüft, ob der eingegebene Buchstabe bereits zuvor geraten wurde. Falls ja, wird eine entsprechende Meldung ausgegeben, und die Schleife wird erneut durchlaufen.
if (überprüfeEingabe(eingabe, gesuchtesWort, gerateneBuchstaben)): Überprüft, ob der eingegebene Buchstabe im gesuchten Wort vorkommt. Falls ja, wird eine Erfolgsmeldung ausgegeben.
Andernfalls (else-Zweig) wird die Anzahl der falscheEingaben erhöht, eine entsprechende Meldung ausgegeben, und eine Funktion zeigeGalgenmännchen aufgerufen, um den Spielstand visuell darzustellen.

