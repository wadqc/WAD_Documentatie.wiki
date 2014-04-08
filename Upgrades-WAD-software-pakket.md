Algemeen:
* Stop de WAD services, en evt de Apache webserver.
* **Maak nu eerst een kopie (backup) van de IQC database, en hernoem (tijdelijk) de WAD-software map.**
* Download de nieuwe WAD-QC release.
* Kopieer de map met nieuwe WAD_Collector, WAD_Selector, WAD_Processor en WAD_Interface in de map WAD-software.
* Herstel de analyse modules en config files door de map WAD_Interface\uploads uit de tijdelijke (oude) WAD_Interface weer terug te kopieren naar de nieuwe map WAD_Interface.
* Voor indien nodig een update van de IQC database. Voor instructie (README) en update scripts zie WAD_Interface\create_databases.
* Start Apache en de WAD services.
