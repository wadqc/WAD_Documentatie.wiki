## Indien bij installatie "methode 1" is gevolgd, waarbij de website in C:\xampp\htdocs staat

* Stop de WAD services, en evt de Apache webserver.
* **Maak nu eerst een kopie (backup) van de IQC database, en hernoem (tijdelijk) de WAD-software map.**
* **Kopieer tevens de map C:\xampp\htdocs\uploads want hierin staan uploads van modules en config files**
* Download de nieuwe WAD-QC release.
* Kopieer de map met nieuwe WAD_Collector, WAD_Selector, WAD_Processor en WAD_Interface in de map WAD-software.
* Kopieer de inhoud van C:\WAD-software\WAD_Interface\website naar C:\xampp\htdocs
* Herstel de analyse modules en config files door de map htdocs\uploads uit de tijdelijke (oude) htdocs weer terug te kopieren naar de nieuwe map C:\xampp\htdocs.
* Voor indien nodig een update van de IQC database. Voor instructie (README) en update scripts zie WAD_Interface\create_databases.
* Start Apache en de WAD services.

## Indien bij installatie "methode 2" is gevolgd, waarbij de website in C:\wad-software\WAD_Interface staat
* Stop de WAD services, en evt de Apache webserver.
* **Maak nu eerst een kopie (backup) van de IQC database, en hernoem (tijdelijk) de WAD-software map.**
* Download de nieuwe WAD-QC release.
* Kopieer de map met nieuwe WAD_Collector, WAD_Selector, WAD_Processor en WAD_Interface in de map WAD-software.
* Herstel de analyse modules en config files door de map WAD_Interface\uploads uit de tijdelijke (oude) WAD_Interface weer terug te kopieren naar de nieuwe map WAD_Interface.
* Voor indien nodig een update van de IQC database. Voor instructie (README) en update scripts zie WAD_Interface\create_databases.
* Start Apache en de WAD services.
