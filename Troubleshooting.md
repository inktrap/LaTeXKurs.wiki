# Allgemeines

 - das Dokument muss aber über Inhalt verfügen. Ansonsten wird es nicht erzeugt: ``Output file `file.pdf' was not produced.``
 - prüfen Sie auch die tatsächlich inkludierten Dateien (siehe ``includeonly``) auf Inhalt.
 - ``biblatex`` mit ``biber`` stellt üblicher Weise die Befehle ``\textcite[]{}`` und ``\autocite[]{}`` bereit
 - vom Stil abhängig können aber auch die von BibTeX gewohnten Befehle der ``\cite[]{}``-Familie verwendet werden (``\citet[]{} \citep[]{}?`` usw.)


# Linguistikpakete

 - ``covington`` funktioniert nicht mit der Beamer-Klasse zusammen: ``covington.sty:92: Command \example already defined.``
 - ``covington`` funktioniert nicht mit ``tipa``
 - ``covington`` funktioniert nicht mit ``gb4e``
