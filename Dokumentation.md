# **Dokumentation: Hangman**

Melissa Bartels, Nicole Jaufmann, Helene Kimpel, Friederike Egner, Lana Klein

**Inhaltsverzeichnis**

Hangman Spielanleitung	1

Erste Vorüberlegungen	2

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


