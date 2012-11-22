De WAD Services 

### Aanroep van de analyse module
De WAD_Processor start de module met als enige argument de filenaam van de XML input file. Dus bijvoorbeeld:
`jouwanalysemodulenaam.exe 20121113165017889.xml`

### Analyse input file
De analyse module krijgt een XML file aangeboden waarin de DICOM files vermeld zijn. Afhankelijk van de selectieregels (de parameter "analyselevel") kan dit een complete DICOM study zijn, of een series, of een instance. De standaard DICOM hierarchie wordt aangehouden, dwz patient - study - serie - instance. Verder worden er enkele gegevens uit de WAD (IQC) database beschikbaar gesteld. Deze zijn in feite gekopieerd uit de DCM4CHEE database.

TODO: toelichting schrijven voor velden:
```XML
<version>

<analysemodule_cfg>

<analysemodule_output>

<analyselevel>

<instance>
  <number>
  <filename>
```

Voorbeeld van een analyse module input file:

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
