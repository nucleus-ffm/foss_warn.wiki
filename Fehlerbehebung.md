**Diese Seite ist evtl. nicht mehr aktuell**

Diese Seite versucht, übliche Fehler zu Beschreiben und eine mögliche Lösung dafür anzubieten.

## **Akkuoptimierung**

**Symptom**: Der Hintergrunddienst arbeitet unzuverlässig und ich bekomme keine Warnungen

**Ursache**: Alle Hersteller sind in Sachen Akku etwas unterschiedlich. Manche Hersteller sind restriktiver und optimieren für eine bessere Akkulaufzeit die
Hintergrundprozesse. Das hat zur Folge, dass man für Apps die im Hintergrund laufen sollen, eine Ausnahme für die Akkuoptimierung einholen muss.

**Behandlung:** Je nach Gerätehersteller etwas anders. Entweder:

Lange auf die APP Drücken dann auf` App-Info` ->` Erweitert `->` Akku `und dort auf Nicht Optimieren schalten.

oder in den Systemeinstellungen über `Akku` -> `Akkuoptimierung` dann dort FOSS Warn suchen.

## **Netzwerk**

**Symptom:** Die geöffnete App funktioniert normal, aber der Hintergrunddienst aktualisiert nicht richtig, aber in der Statusbenachrichtigung steht eine Fehlermeldung
wie Connection refused.

**Ursache:** irgendwas blockiert den Netzwerkzugriff im Hintergrund. Grund für kann bspw. der Datensparmodus oder auch intelligente Datenverbrauchsoptimierung
o.ä. sein.

**Behandlung:** Die entspreche Funktion ausschalten oder für FOSS Warn eine Ausnahme hinterlegen. Je nach Hersteller kann sich das auch hier wieder unterscheiden.

Um den Datensparmodus zu deaktivieren in den Systemeinstellungen unter `WLAN & Netzwerk` -> `SIM & Netzwerk` -> `Datensparmodus` bzw. dort unter `uneingeschränkter Datenzugriff` FOSS Warn hinterlegen

## **Allgemeines**

Um festzustellen, ob FOSSWarn korrekt funktioniert hat FOSS Warn eine Statusbenachrichtigung, mit der man prüfen kann, ob der Hintergrunddienst so funktioniert, wie er soll.