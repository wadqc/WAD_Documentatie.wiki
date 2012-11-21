# Algemene beschrijving NVKF WAD QC software

Vanuit de Nederlandse Vereniging voor Klinische Fysica (NVKF) [NVKF website](http://www.nvkf.nl/) is de Werkgroep Apparatuur in de Diagnostiek (WAD) opgestart. Deze werkgroep heeft als doel om te documenteren hoe je precies een meting kunt uitvoeren, en waarom je dit zou doen. De subwerkgroep Software heeft als doel om een raamwerk te bouwen waarmee de uitvoering van reguliere kwaliteitscontroles op basis van DICOM beelden geautomatiseerd kan worden.

De WAD QC software is ontworpen op basis van de volgende functionele eisen:
* (beeld) informatie is beschikbaar in DICOM format
* (beeld) analyse kan volledig automatisch uitgevoerd worden, dus zonder interactie met een gebruiker
* QC resultaten zijn via een web interface in te zien

Het hart van de WAD software wordt gevormd door de analyse modules:
* analyse modules berekenen de QC parameters (bijvoorbeeld SNR) uit de beeldinformatie
