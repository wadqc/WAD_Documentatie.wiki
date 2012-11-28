De WAD Services 

### Aanroep van de analyse module
De WAD_Processor start de module met als enige argument de filenaam van de XML input file. Dus bijvoorbeeld:
`jouwAnalyseModuleNaam.exe C:\WAD-software\XML\analysemodule_input\20121113165017889.xml`

### Analyse input file
De analyse module krijgt een XML file aangeboden met daarin referenties naar de DICOM files met QC scans/data/opnames. Afhankelijk van de selectieregels (de parameter "analyselevel") kan dit een complete DICOM study zijn, of een DICOM series, of een DICOM instance. De standaard DICOM hierarchie wordt aangehouden, dwz patient - study - serie - instance. Verder worden er enkele gegevens uit de WAD (IQC) database beschikbaar gesteld. Deze zijn in feite gekopieerd uit de DCM4CHEE database.

Toelichting voor enkele velden die niet direct aan de DICOM files gerelateerd zijn:

`<version>` versie codering van de analyse input file.

`<analysemodule_cfg>` configuratie file van de analysemodule. De module bouwer legt het format van de configuratie file vast.

`<analysemodule_output>` output file waar de module de resultaten van de analyse naartoe moet schrijven. Het format van deze file is later op deze pagina gedefinieerd.

`<analyselevel>` deze waarde is door de gebruiker in de selector gekozen, en geeft aan of de analyse module per studie, serie of instance wordt aangeroepen.

De overige, DICOM gerelateerde velden spreken voor zich.

Voorbeeld van een analyse module input file, met analyselevel "study":

```XML
<?xml version="1.0" encoding="UTF-8"?>
<WAD>
    <version/>
    <analysemodule_cfg>C:\WAD-software\WAD_Interface\WAD-IQC\uploads\analysemodule_cfg\WAD_MR_config_Avanto.xml</analysemodule_cfg>
    <analysemodule_output>C:\WAD-software\XML\analysemodule_output\WAD MR\20121113165017889\result.xml</analysemodule_output>
    <analyselevel>study</analyselevel>
    <patient>
        <id>1234567</id>
        <name>QC-MRI- AVANTO^TEST^^^</name>
        <study>
            <uid>1.2.752.24.5.3436465393.20120213140411.3803451</uid>
            <description>QC^ACR</description>
            <series>
                <number>1</number>
                <description>ACR LOC 4CH</description>
                <instance>
                    <number>1</number>
                    <filename>C:\WAD-software\dcm4chee-2.17.1-mysql\server\default\archive\ ... \E2A8F6AD</filename>
                </instance>
                <instance>
                    <number>2</number>
                    <filename>C:\WAD-software\dcm4chee-2.17.1-mysql\server\default\archive\ ... \FAB95E27</filename>
                </instance>
                <instance>
                    <number>3</number>
                    <filename>C:\WAD-software\dcm4chee-2.17.1-mysql\server\default\archive\ ... \617A0D3B</filename>
                </instance>
            </series>
            <series>
                <number>2</number>
                <description>ACR SAG DIS2D</description>
                <instance>
                    <number>1</number>
                    <filename>C:\WAD-software\dcm4chee-2.17.1-mysql\server\default\archive\ ... \A0FC1665</filename>
                </instance>
            </series>
            <series>
                ...
            </series>
        </study>
    </patient>
</WAD>
```

### Analyse output file
Dit betreft dus de file die in de analyse input file gegeven is bij het veld `<analysemodule_output>`. Het 