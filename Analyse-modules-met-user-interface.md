#Analysemodules met user interface
Primair zijn de WAD Services ontworpen voor analyse modules die geen interactie met de gebruiker vragen, en dus geen user interface hebben. De QC software draait dan "in de achtergrond" als systeem service op een server, waar de gebruikers geen directe interactie mee hebben.

Het is echter wel mogelijk om analyse modules met een user interface aan te roepen, maar de gebruiker moet het systeem dan zodanig opzetten dat deze interactie mogelijk is, bijvoorbeeld door alles op een reguliere PC te intstalleren en in de WAD Services op de voorgrond te draaien (niet als Windows service).

In principe kunnen alle onderdelen van WAD Services in de achtergrond op deze PC draaien, behalve de WAD_Processor. De WAD_Processor roept namelijk de analysemodule aan, en importeert de resultaten. Pas wanneer de gebruiker inlogt en de WAD_Processor opstart, zullen de analyse modules van binnengekomen QC onderzoeken gestart worden. Wel moet de analyse module zich conformeren aan de XML input en output formats.
