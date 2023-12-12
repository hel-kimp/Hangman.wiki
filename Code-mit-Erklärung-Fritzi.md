JAVA CODE

String[] wortListe = {"adventskranz", "adventszeit", "bratapfel", "besinnlichkeit", "bescherung", "christbaumkugel", "christbaumschmuck", "dezember", "feuerzangenbowle", "gewuerzspekulatius", "gluehwein", "gloeckchen", "gemuetlichkeit", "heiligabend", "kerzenschein", "krippenspiel", "lichterglanz", "lametta", "lebkuchenhaus", "marzipan", "mandarinen", "mistelzweig", "nikolaustag", "nussknacker", "plaetzchen", "plaetzchenduft", "Schneeflocken", "Schneemann", "Strohstern", "tannenbaum", "tannenzweig", "weihnachtslied", "weihnachtsfest", "weihnachtsbaeckerei", "weihnachtsmann", "winterlandschaft", "wunschzettel", "weihnachtstradition", "weihnachtsgeschichte", "zimtsterne"};
String wortRaten = wortListe[new Random().nextInt(wortListe.length)];

char[] gerateneBuchstaben = new char[wortRaten.length()];

int falscheEingaben = 0;

1. wortListe: hier habe ich ein Array von Strings erstellt, das verschiedene Weihnachtsbegriffe enthält. Jeder Begriff ist ein Element im Array.

2. wortRaten: Ein zufälliger Begriff aus der wortListe wird ausgewählt und der Variable wortRaten zugewiesen. Dies geschieht mit Hilfe der Random-Klasse, die einen zufälligen Index im Bereich der Länge der wortListe generiert.

3. gerateneBuchstaben: Ein Array von Zeichen wird erstellt, um die Buchstaben zu speichern, die der Benutzer bereits geraten hat. Die Länge dieses Arrays entspricht der Länge des ausgewählten Wortes.

4. falscheEingaben: Eine Variable vom Typ int wird erstellt, um die Anzahl der falschen Eingaben zu zählen. Diese Variable wird auf 0 initialisiert und später im Programm erhöht, wenn der Benutzer einen falschen Buchstaben rät.
