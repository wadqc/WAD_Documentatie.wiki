## Algemeen
Git is een versiebeheer tool waarmee lokaal een repository (verborgen .git folder)
wordt aangemaakt in een projectfolder. In deze repository worden incrementeel de
wijzigingen bijgehouden in de lokale projectfolder door tussentijds een "commit" uit te
voeren. Tenslotte kan deze lokale repository worden gesynchroniseerd met een
remote repository (zoals bijv github).
Zie http://git-scm.com/book/en/Getting-Started voor meer informatie.

Op github.com hebben we een aantal WAD repositories staan [dd 27-05-2015]:  
* https://github.com/jpakuijer/WAD_Interface
* https://github.com/jpakuijer/WAD_Services
* https://github.com/jpakuijer/WAD_Documentatie
* https://github.com/wadqc/WAD_AnalysisJava
* https://github.com/wadqc/WAD_AnalysisMatlab

Deze public repositories zijn benaderbaar zonder github account. Om bij te dragen is echter een account nodig:  
 - maak een gratis github account aan (https://github.com/signup/free)  
 - regel toegang tot de WAD repositories via Joost Kuijer
 - de repositories kunnen via de webinterface en via een git applicatie worden benaderd. Een voorbeeld van zo'n applicatie is [git](http://git-scm.com) of [github for windows](http://windows.github.com) (uitleg volgt hieronder).
  

## Initiele setup
* Installeer "github for windows" (http://windows.github.com)
* Start github en log in op je github account
  - Mocht het niet lukken om connectie te maken omdat een proxy benodigd is,
    voeg deze dan als volgt toe aan "c:\documents and settings\username\\.gitconfig"
    en probeer dan opnieuw in te loggen:  
    _[http]_  
    _proxy = http://myproxy.mycompany.nl:8080_  
    _[https]_  
    _proxy = http://myproxy.mycompany.nl:8080_
  - Wijzig de lokale repository folder:   
        tools > options > default storage directory = c:\WAD-software\  
    Hieronder zullen de folders WAD_Interface en WAD_Services komen te staan.
  - Klik links op je github account; je ziet nu de github WAD repositories
  - Klik (eenmalig) op "clone" voor de respositories die je wilt hebben;
    deze worden naar je lokale repository gekopieerd.

	
## Werken met github
Voordat je begint te werken aan een project, vergeet dan niet eerst via de github
applicatie een sync uit te voeren om de remote/local repositories gelijk te trekken!
Het is aan te raden om direct vanuit deze projectfolders te gaan werken.  
Alternatief: in eigen development omgeving werken en nieuwe versies naar de
projectfolders kopieren.  
Git kan gebruik maken van meerdere branches. De "master" branch bevat de stabiele en geteste code. Bij het uploaden van wijzigingen wordt het afgeraden om direct naar deze master-branch te pushen. In plaats daarvan moet eerst lokaal een eigen branch worden aangemaakt, die vervolgens naar github kan worden gepushed.  
Aanmaken/uitchecken van een branch:  
  - klik 2e icoontje rechtsboven in github for windows
  - selecteer een bestaande branch of typ een nieuwe branchnaam in.

Zodra je wijzigingen hebt gemaakt, start je de github applicatie en ga je
naar de lokale repository > rechtermuis > open.
Vervolgens een titel en omschrijving toevoegen van de wijzigingen en
daarna "commit" (is nog steeds lokaal).
Klik vervolgens op "sync" of "publish" om deze te syncen met github.

N.B. wacht niet te lang met committen van wijzigingen; dan is het mergen van je branch met de master-branch voor de beheerder eenvoudiger. eerst een merge
moet uitvoeren tussen de gewijzigde code op github en je lokale code.

## Pull request
Als de remote branch op github gereed is en klaar voor publicatie kan via de github website een "pull request" worden aangemaakt. Hierdoor krijgt de beheerder het verzoek om de branch te testen en indien akkoord bevonden, te mergen in de master-branch.

## Mergen
Als er een nieuwere versie op github staat dan de versie die je hebt uitgechecked en waarop je je wijzigingen hebt gebaseerd, zijn er een aantal opties:  

1. [ **aanbevolen** ] Doe een commit + sync met de bestaande bestanden. Je krijgt dan de volgende foutmelding (tenzij de merge automatisch heeft plaatsgevonden):  There was a conflict while syncing. Open a shell to resolve and stage conflicts, then continue the merge with "git rebase --continue". Or click "Abort Sync" to go to back to where you were before syncing.  
De oplossing is dan:  
  - kies de optie "open shell"
  - typ hierin "git diff" ; hierdoor zie je de conflicterende bestanden met daarin de verschillen:  
tussen `<<<<<<< HEAD` en `=======` de versie die op de server staat en tussen `=======` en `<<<<<<< Dit is een test` de versie die lokaal staat met commit-omschrijving "Dit is een test".  
Los de verschillen op en typ dan:
  
    `git add <filename1> <filename2> <etc>`  (voor alle aangepaste files)  
    `git rebase --continue`  
    `git push`               (of "sync" binnen de github applicatie)  


1. [ **alternatief** ] Stel je lokale bestanden veilig en haal de versie van github op: bijv door de hele projectfolder te hernoemen en opnieuw te klonen of door een shell te openen (onder "tools") vanuit de github applicatie.
Voor de shell-optie typ dan "git pull"  
Kopieer vervolgens de gewijzigde bestanden van je backup terug naar de projectfolder en doe vervolgens een nieuwe commit + sync.  
N.B. wees erg voorzichtig met deze methode, want hiermee doe je eventuele wijzigingen van iemand anders teniet! Doe dit alleen als je eerst hebt gekeken naar de wijzigingen in de meest actuele versie op github.  

## Nuttige git console commando's
In de praktijk zal je de git shell niet vaak nodig hebben. Toch kan deze wel handig zijn en is er veel meer mogelijk dan via de github applicatie. Een aantal voorbeelden volgen hieronder:

Haal meest actuele versie op van de lokale repository (toegevoegde files worden niet gewist!):  
    `git checkout master`
	
Haal meest actuele versie op van de remote repository (toegevoegde files worden niet gewist!):  
    `git pull`
	
Bekijk de lokale commit-history (changelog):  
    `git log`  
Je krijgt dan bijv:

    commit e6c69df384a06ef6bf6ba12a27498887e8328dfa
    Author: Tim de Wit <t.c.dewit@amc.uva.nl>
    Date:   Sat Nov 17 16:36:50 2012 +0100

        Update README.md

    commit 81282fbce98d5bdbb024a011025ceb1f382ee567
    Author: Tim de Wit <t.c.dewit@amc.uva.nl>
    Date:   Sat Nov 17 16:33:23 2012 +0100

        Initiele commit
	
Ga tijdelijk terug naar een oudere versie (bijv de initiele commit):  
    `git checkout 8128`  (gebruik minimaal 4 karakters van de hash-key van de initiele commit)
	
Ga daarna weer terug naar de meest actuele versie met:  
    `git checkout master`

Maak nieuwe branch "testbranch" aan:  
    `git checkout -b testbranch origin`

Push wijzigingen van testbranch (moet op dit moment uitgechecked zijn) naar github:  
    `git push origin testbranch`

Checkout bestaande branch "testbranch":  
     `git checkout testbranch`

## github applicatie tips & tricks
Als je een (lokale) commit wilt annuleren voordat je 'm hebt gesynchroniseerd,
selecteer dan de meest recente commit uit de history en klik op "roll back to this commit". 
De wijzigingen in de projectfolder worden hiermee niet ongedaan gemaakt!