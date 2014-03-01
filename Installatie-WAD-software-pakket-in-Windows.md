##Overzicht
Onderstaande beschrijving geldt voor Windows XP of Windows Server 2003.

Het WAD software pakket maakt gebruik van enkele open source software pakketten:
* Java development kit
* DCM4CHEE
* JBOSS (vereist voor DCM4CHEE)
* XAMPP (distributie van o.a. Apache en MySQL)

##Stappenplan
Hieronder volgt een stappenplan voor de installatie van bovenstaande software.

1. Maak de folder c:\WAD-software aan en kopieer de mappen WAD_Interface en WAD_Service hier naartoe.  
   * WAD_Interface bevat de website en de database create-scripts
   * WAD_Service bevat de benodigde java applicaties

1. Installeer [xampp](http://www.apachefriends.org/en/xampp-windows.html#641) (versie >=1.8.0) in c:\xampp  
   Installeer apache en mysql als service, of zorg dat deze draaien voordat dcm4chee wordt gestart (vanuit de xampp control panel)  
  N.B. apache geeft mogelijk problemen mits de volgende applicaties zijn geinstalleerd:
  * teamviewer: poorten 80/8080 niet laten gebruiken  
                extras > options > advanced > show advanced options > advanced network settings > "don't use incoming ports 80 and 443"
  * vmware: service "vmware workstation server" niet automatisch laten starten  

1. xampp security console:  <http://localhost/security/xamppsecurity.php>  
  Verander het mysql password voor gebruiker "root"

1. xampp / php: open de php configuratie file c:\xampp\php\php.ini in een teksteditor.
  * Verander de regel "upload_max_filesize = 2M" in "upload_max_filesize = 200M" en "post_max_size = 8M" in "post_max_size = 200M" (toestaan van uploaden van grote bestanden, nodig voor het uploaden van analyse module executables) 
  * activeer de optie extension=php_fileinfo.dll door het leesteken ; vooraan de regel te verwijderen.

1. Installeer jdk-6u31-windows-i586.exe

1. Installeer dcm4chee versie 2.17.1-mysql  (<http://www.dcm4che.org/confluence/display/ee2/Installation>)
  - extraheer dcm4chee-2.17.1-mysql.zip naar de folder c:\WAD-software\dcm4chee-2.17.1-mysql
  - extraheer jboss-4.2.3.GA-jdk6.zip naar de folder c:\WAD-software\jboss-4.2.3.GA
  - _optioneel:_ extraheer dcm4chee-arr-3.0.11-mysql.zip naar de folder c:\WAD-software\dcm4chee-arr-3.0.11-mysql
  - ga naar c:\WAD-software\dcm4chee-2.17.1-mysql\bin en voer uit:  
       install_jboss.bat c:\WAD-software\jboss-4.2.3.GA
       _optioneel:_ install_arr.bat c:\WAD-software\dcm4chee-arr-3.0.11-mysql
  - zorg ervoor dat omgevingsvariabele JAVA_HOME wijst naar je jdk-installatie  
    ("c:\Program Files\Java\jdk1.6.0_31" of "c:\Program Files (x86)\Java\jdk1.6.0_31")  
     XP/2000		: right-click "my computer" > properties > advanced > environment variables  
     Vista/win7	: right-click "my computer" > properties > advanced system settings > environment variables  
    Vervolgens: System variables > New > JAVA_HOME + jdk-pad invullen.  
    Om DCM4CHEE als _service_ te starten is verder nog nodig om %JAVA_HOME%\bin aan de systeem variabele PATH toe te voegen.
  - maak de dcm4chee en WAD databases aan: ga naar folder c:\WAD-software\WAD_Interface\create_databases en voer de beide cmd-files uit (pas evt de paden hierin aan).  
    Wanneer wordt geprompt voor een wachtwoord, gebruik dan het mysql root-wachtwoord.

1. Start dcm4chee dmv het script: dcm4chee-2.17.1-mysql\bin\run.bat

1. Test de installatie:
  - <http://localhost:8080/dcm4chee-web3>     log in met: admin/admin
  - <http://localhost:8080/jmx-console>       log in met: admin/admin

1. _optioneel:_ creeer evt extra Dicom-nodes binnen dcm4chee voor het ontvangen van data. Standaard draait er al een dicom-service op poort 11112 met AET=DCM4CHEE

1. _optioneel:_ aanpassen max geheugen voor DCM4CHEE in run.bat:
```
rem JVM memory allocation pool parameters. Modify as appropriate.
set JAVA_OPTS=%JAVA_OPTS% -Xms128m -Xmx512m -XX:MaxPermSize=128m
```

1. _optioneel:_ toevoegen van "series custom attributes" om selectie regels te kunnen maken op basis van vrij te kiezen DICOM tags, zie <http://www.dcm4che.org/jira/browse/DCMEE-438>. Standaard zijn aanwezig o.a. modality, body_part, laterality, series_desc, institution, station_name, department, perf_physician.  
In de file conf/dcm4chee-attribute-filter.xml toevoegen:
```
    <dcm4chee-attribute-filter>  
      [..]  
      <series>
        [..]  
        <attr tag="00081090" field="seriesCustomAttribute1"/> <!-- WAD-JK 20120521 Manufacturer Model Name -->
        <attr tag="00181000" field="seriesCustomAttribute2"/> <!-- WAD-JK 20120521 Device Serial Number -->
        [..]
      </series>
      [..]
    </dcm4chee-attribute-filter>
```

1. _optioneel:_ verkorten tijdsinterval van binnenkomst laatste beeld van een serie totaan de uitgifte van SeriesStoredNotification. Hierdoor wordt sneller gestart met de analyse.  
    In de JMX Console http://localhost:8080/jmx-console ga naar service=StoreScp, pas hier de tijdsduur van CheckPendingSeriesStoredInterval en SeriesStoredNotificationDelay aan (default: 1 minuut)

1. Test het sturen van dicom-data naar dcm4chee (bijv dmv dcmtk binaries):  
    `storescu -v -aet CALLINGNODE -aec DCM4CHEE localhost 11112 *.dcm`

1. Als dcm4chee naar behoren werkt, kan deze als service worden geinstalleerd door het volgende commando uit te voeren in de folder "dcm4chee-2.17.1-mysql\bin":  
    `install_service.bat server`  
NB: log file DCM4CHEE in C:\WAD-software\dcm4chee-2.17.1-mysql\server\default\log\server.log  
NB: standaard account voor Windows services mag geen Matlab executables draaien, hiervoor moet een aparte account (bijv. lokaal account) worden gemaakt, en de service moet hiermee worden gestart (in de lijst met services: rechter muisknop --> properties, tab Log On).

1. _Optioneel voor de service:_ Console logging uitzetten zie http://forums.dcm4che.org/jiveforums/thread.jspa?messageID=4787&#4787  


##Installatie en configuratie WAD services en interface
**TODO:** deze beschrijving compleet maken!!
* Download de WAD software (nog te bepalen locatie)
* Pak de zip file uit in C:\
* _Methode 1 (aanbevolen voor gebruikers)_ : Kopieer de inhoud van c:\WAD-software\WAD_Interface\website naar c:\xampp\htdocs  
   _Methode 2 (aanbevolen voor ontwikkelaars)_ : Pas de website-lokatie als volgt aan in de apache-configuratie:   
   * xampp control panel > stop Apache   
   * xampp control panel > "config" button achter Apache > Apache (httpd.conf) 
    (of aanpassen in c:\xampp\apache\conf\httpd.conf)
   * Vervang `DocumentRoot "C:/xampp/htdocs"` door `DocumentRoot "C:/WAD-software/WAD_Interface/website"`  
      en `<Directory "c:/xampp/htdocs">` door `<Directory "C:/WAD-software/WAD_Interface/website">`
   * Start de apache server opnieuw op

* **TODO:** beschrijving configuratie WAD
   * Edit de WAD services configuratie file config.xml (in de directory WAD-software). Aanpassen van database toegang (mySQL usernaam en wachtwoord), en diverse file locaties.

##Testen WAD services en interface
* Typ op de adresbalk van je internet brouwser de naam van de server / PC in. Als dit je eigen PC is, kun je ook de naam localhost gebruiken.
* Eerste login met gebruikersnaam "root" en wachtwoord "iqc_123". Dit is ook het standaard wachtwoord voor nieuwe gebruikers en bij een wachtwoord reset. Na de eerste login wordt de gebruiker om een nieuw wachtwoord gevraagd.

**TODO:** testcase met beelden + selector + analysemodule beschrijven

##Installeren van de WAD services als Windows systeem service
**TODO:** beschrijving services install scripts

##Development WAD software

* installeer [netbeans](http://netbeans.org/downloads/start.html?platform=windows&lang=en&option=javase)
* installeer [github for windows](http://windows.github.com)
* kloon de github repositories (zie [github handleiding](https://github.com/jpakuijer/WAD_Documentatie/wiki/Praktische-handleiding-github)) naar c:\WAD-software
* WAD_Collector, WAD_Processor en WAD_Selector kunnen in netbeans als project worden ingeladen en worden gecompileerd naar jar-executables.