# Algemene beschrijving NVKF WAD QC software

Vanuit de Nederlandse Vereniging voor Klinische Fysica (NVKF) [NVKF website](http://www.nvkf.nl/) is de Werkgroep Apparatuur in de Diagnostiek (WAD) opgestart. Deze werkgroep heeft als doel om te documenteren hoe je precies een meting kunt uitvoeren, en waarom je dit zou doen. Dit is beschreven in de WAD protocollen. WAD Software heeft als doel om een raamwerk te bouwen om de automatisering van reguliere kwaliteitscontroles te faciliteren.

De WAD QC software is ontworpen op basis van de volgende functionele eisen:
* invoer van (beeld) informatie in DICOM format (bijv. via een DICOM transfer)
* op basis van selectie regels wordt een QC analyse module aangeroepen
* deze QC analyse module werkt zonder interactie met een gebruiker
* opslag van resultaten van de QC analyse module in een database
* toegang tot resultaten via een web interface

De subwerkgroep Software implementeert alleen de "overhead" rondom een automatische QC analyse, en niet de daadwerkelijke analyse modules. De overhead is: de DICOM ontvanger, een selectiemechanisme, de aanroep van een analyse module, het importeren van de resultaten van deze analyse module in de database en de toegang tot de resultaten. Dit noemen wij de "WAD Services".

Er is gekozen om de analyse modules niet binnen de werkgroep te ontwikkelen, omdat dit deel van QC software zeer divers is. Denk aan de vele modaliteiten, fabrikanten, types, QC tests en varianten van tests niet centraal te ontwikkelen is. Voor het implementeren van analysemodules wordt dus een nadrukkelijk beroep op het werkveld gedaan! Idealiter groeit de verzameling analysemodules uit tot een complete implementatie van de QC tests zoals beschreven in de WAD protocollen.
