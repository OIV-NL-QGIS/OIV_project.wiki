
ONDERWERP: DATABASE INSTALLEREN OP SERVER

Om OIV op de juiste manier te installeren is het volgende stappenplan opgezet. Deze stappen moeten in onderstaande volgorde gevolgd worden om een geslaagde installatie te kunnen doen. 
De technische vereisten om een installatie te doen zijn de volgende:
* 	PostgreSql database server, versie 9.6 of hoger
* 	PostGis extensies geïnstalleerd in de database, versie 2.3 of hoger
* 	QGis 3.10 LTR geïnstalleerd op de device waarmee gewerkt gaat worden.
* 	Connectie met de database dient gemaakt te kunnen worden:
* 	Via een direct database-koppeling vanaf de locatie waar QGis is geïnstalleerd of
* 	Via een Web Feature Service (WFS) connectie, bijvoorbeeld via GeoServer
* 	Github account. De installatiebestanden zijn geplaatst in een GitHub omgeving. https://github.com/OIV-NL-QGIS/OIV_database 
* 	Installatie van pg_admin 4 of vergelijkbaar t.b.v. database beheer. 
Als aan de technische vereisten voldaan is, kan het datamodel geïmplementeerd worden. 

Databasemodel OIV installeren:
1.	Download de map aanmaakscripts vanaf https://github.com/OIV-NL-QGIS/OIV_database naar een locatie op je lokale pc. (onthoud waar ze staan) In deze map staan alle benodigde scripts voor het aanmaken van de database.
2.	Open pgAdmin4 en selecteer de server waarop het oiv databasemodel geïnstalleerd moet worden.
3.	Selecteer de postgres database of een andere al bestaande database en open het SQL venster 
4.	Klik op openen en run de eerste twee scripts uit de map aanmaakscripts. Dit zijn  1_create_roles.sql en 
2_create_database.sql 
5.	Klik in de boom binnen pgAdmin4 op databases en daarna op verversen (refresh)
6.	Selecteer nu de oiv_prod database en open opnieuw het SQL venster. Het selecteren van de oiv_prod database is belangrijk!
7.	Run nu 1 voor 1 de volgende sql bestanden:
 3_create_privileges.sql
4a_schema_algemeen.sql
4b_data_algemeen.sql
5a_schema_bluswater.sql
5b_schema_objecten.sql
5c_schema_waterongevallen.sql
6a_data_bluswater.sql
6b_data_objecten.sql
7a_defaults.sql
7b_triggers.sql
9a_views.sql
9b_metadata_table_views.sql
BELANGRIJK!
Voor dat u verder gaat is het belangrijk om eerst de BAG  en BGT in te laden in de database. De BAG en BGT worden gebruikt om de operationele informatie te koppelen aan een landelijke basisregistratie..
De BAG en BGT wordt periodiek beschikbaar gesteld. In samenwerking tussen de verschillende regio’s wordt de BAG en BGT door VRBZO per veiligheidsregio “geknipt” zodat het bestand minder groot is.
Op dit moment is het nog zo dat de bestanden in VR formaat via wetransfer gedeeld worden. Er wordt gekeken naar een minder arbeidsintensieve oplossing.
8.	Download de BAG en BGT bestanden. Zorg bij voorkeur dat het bestand naar de server wordt gekopieerd, i.v.m. dat het uploaden vanaf een lokale machine veel tijd kost. (internetverbinding)
9.	Selecteer de oiv_prod database. Ga naar schemas -> algemeen -> tables ->bag_extent. Klik rechtermuisknop en dan import. Import het juiste BAG bestand.
10.	Selecteer de oiv_prod database. Ga naar schemas -> algemeen -> tables ->bgt_extent. Klik rechtermuisknop en dan import. Import het juiste BGT bestand.
11.	In schema algemeen -> tables -> team, teamlid aanvullen met gegevens medewerkers. Teams is optioneel als er binnen de VR met bijvoorbeeld districten wordt gewerkt.
12.	In schema objecten -> tables-> historie_matrix_code. Klik rechtermuisknop en edit data. Een gedetaileerde beschrijving hiervan is te vinden in Stappenplan: managementlagen invullen
13.	In schema algemeen -> tables ->veiligheidsregio_huidig. Klik rechtermuisknop en edit data. Vul de juiste veiligheidsregio code in (bijv. voor de VRF is dit 02)

Dit is de complete installatie van het databasemodel in de Postgres/PostGIS database. Hierna kan de OIV plug-in worden geïnstalleerd op een device.

Installeren OIV plug-in op een lokale device:
1.	Run het oiv installatie bestand, bijvoorbeeld oiv.3.2.8.exe, klik op Next
2.	Ga stap voor stap door het installatiebestand, op het 2e tabblad kil op “I agree” en Next
3.	Op het derde blad, kan worden gekozen welke projecten moeten worden geïnstalleerd. Als de WFS aangevinkt staat dan wordt er gewerkt met de WFS-T van Geoserver. Let op hiervoor moet je na de installatie van de database eerst GeoServer inrichten. Als de WFS uitgevinkt staat wordt er rechtstreeks gewerkt in de DB welke in pgAdmin staat. Vink projecten uit die niet van toepassing zijn. Klik op Next
4.	Vul de gegevens in van de URL van de database.
5.	Check de settings en Klik op Install en daarna op finish.
6.	De installatie doet gelijk een unistall op eerder geïnstalleerde versies van oiv.
7.	Na de installatie zijn er snelkoppelingen beschikbaar op het bureaublad.

Instellingen in QGIS:
Als QGIS voor de eerste keer wordt gebruikt moeten twee instellingen aangepast worden:
1.	Extra-opties-algemeen-Macro’s toestaan -> Altijd, in verband met zoomen naar VR bij opstarten
2.	Extra-opties-databronnen-Weergave van waarden NULL -> Leegmaken, dus NULL weghalen

