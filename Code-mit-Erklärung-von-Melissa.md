JAVA CODE:

        if (wortRaten(gerateneBuchstaben)) {
            System.out.println("Herzlichen Glückwunsch, du hast gewonnen! Das Wort ist: " + wortRaten);
            break;
        }
    } //klammer war hier falsch geschlossen, war zu weit oben

        if (falscheEingaben == 6)
        {
            System.out.println("Du hast leider verloren. Das richtige Wort wäre gewesen: " + wortRaten);
        }
        scanner.close(); //scanner nicht geschlossen gehabt
    }


1. im ersten im "if" wird überprüft ob das Wort vollständig geraten wurde, durch das abrufen der Funktion "wortraten(gerateneBuchstaben)". falls ja wird eine Erfolgsmeldung, die auch das richtige wort enthält, an den Spieler gegeben. Zum Schluss wird die Schleife mit einem "break" beendet.

2. im zweiten "if" wird die Anzahl der falschen Eingaben überprüft, wenn die eben " falscheEingaben == 6" ist wird auch hier wieder eine Rückmeldung an den Spieler gegeben, dass man verloren hat.

3. Am ende wird dann noch der Scanner Geschlossen. 