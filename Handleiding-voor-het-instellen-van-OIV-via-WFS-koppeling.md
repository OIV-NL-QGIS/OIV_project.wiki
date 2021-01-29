# WFS installatie OIV
In plaats van een directe database koppeling is het vanaf 3.2.0 ook mogelijk om de koppeling via GeoServer (WFS-T) te laten lopen. Hierdoor is er meer controle en zijn er meer mogelijkheden voor beveiliging van OIV en kan de tool ook extern worden gebruikt.
Indien bij de installatie wordt aangevinkt dat WFS gebruikt gaat worden zullen alle kaartlagen vanuit GeoServer worden opgehaald. Hiervoor is het dan noodzakelijk om van te voren de GeoServer op de juiste wijze in te richten. In dit document wordt het inrichten van de GeoServer beschreven.
Alle kaartlagen in OIV moeten beschikbaar komen als WFS laag in GeoServer.
Aanmaken omgeving en bron
1.	Maak in GeoServer een aparte omgeving (workspace) aan voor OIV
 
2.	Maak voor OIV een aparte bron aan voor elk schema in de database:
a.	algemeen
b.	bluswater
c.	objecten
Kies hiervoor de “PostGis – PostGis database” als bronsoort.
3.	Instellingen voor de bron:
a.	Omgeving -> OIV
b.	Bron -> schema-naam vanuit database
c.	Host -> host van de database, als GeoServer op dezelfde server staat is dit waarschijnlijk localhost
d.	Port -> Postgresql poort – 5432 (is default)
e.	Database -> databasenaam, bijvoorbeeld oiv_prod of oiv_test
f.	Schema -> schema-naam vanuit database
g.	user/password -> inlog op de Postgres server (admin)
h.	Expose primary keys -> True (dus aanvinken)
i.	Primary key metadatatable -> gt_pk_metadata_table
De andere instellingen kunnen op default blijven staan. Zie ook een voorbeeld van de instellingen in het screenshot op de volgende pagina.
   
Aanmaken van de lagen
Omdat OIV alleen de WFS gebruikt en niet de WMS (styling wordt in QGIS gedaan) is het niet nodig om stijlen aan te maken.
Alle kaartlagen in OIV moeten worden gepubliceerd en ontsloten via GeoServer. De volgende kaartlagen dienen te worden aangemaakt.
- alle views voorafgaand met bouwlaag_ uit de bron “objecten”
- alle views voorafgaand met object_ uit de bron “objecten”
- de management views voorafgaand met stavaza uit de bron “objecten”
- onderstaande lijst (indien het een andere bron als “objecten” betreft staat de bronnaam (algemeen of bluswater) voor de laagnaam.
•	algemeen.veiligheidsregio_huidig
•	algemeen.teamlid
•	algemeen.styles
•	algemeen.styles_symbol_type
•	algemeen.applicatie
•	bluswater.brandkraan
•	bluswater.leidingen
•	bluswater.alternatieve
•	bluswater.alternatieve_type
•	schade_cirkel_calc
•	status_objectgegevens
•	historie_aanpassing_type
•	historie_status_type
•	bereikbaarheid_type
•	afw_binnendekking_type
•	contactpersoon_type
•	veilighv_org_type
•	gevaarlijke_stof_eenheid
•	gevaarlijke_stof_toestand
•	beheersmaatregelen_inzetfase
•	label_type
•	object_type
•	opstelplaats_type
•	gevaarlijkestof_schade_cirkel_type
•	sectoren_type
•	veiligh_bouwk_type

Er zijn 2 verschillende soorten lagen, met geometrie of zonder geometrie. Het aanmaken van de laag gaat op dezelfde wijze. Om een laag aan te maken gaat u als volgt te werk.
1.	Kies “Laag toevoegen”
2.	Kies de bron (in voorbeeld wordt “objecten” gebruikt). U ziet nu alle reeds gepubliceerde lagen of lagen welke nog gepubliceerd kunnen/moeten worden.
3.	Zoek de laagnaam op in de lijst en klik op “Publiceren”
4.	Alle vooraf ingevulde gegevens moet u laten staan. LET OP: nooit de laagnaam wijzigen aangezien QGIS die laagnaam zoekt op de GeoServer.
5.	Voor lagen zonder geometrie stel bij “Opgegeven project” EPSG 28992 in als waarde (via Zoek..). Voor geometrie lagen is dit reeds ingesteld.
 
6.	Bij begrenzingsrechthoeken klikt u op “Compute from SRS bounds” en op “Bereken op basis van bronprojectie”
 
7.	Klik op opslaan
8.	Herhaal deze stappen voor alle lagen uit de bovenstaande lijst.
Instellen autorisaties
U kunt verschillende rollen aanmaken voor de autorisatie en u kunt gebruikers weer koppelen aan een bepaalde rol. In de database wordt gewerkt met oiv-admin, oiv-write en oiv-read. Deze kunt ook in GeoServer terug laten komen als rollen. Rollen worden weer geautoriseerd voor specifieke gegevens toegang.
1.	Ga naar het tabblad “Rollen”
2.	Kies “Nieuwe rol toevoegen”
3.	Kies een naam voor de rol (bijv. Tekenaar) en sla op
Om de gegevens toegang te verzorgen voor verschillende gebruikers kunt u onder “Gebruikers” menu “Beveiliging” gebruikers aanmaken.
1.	Kies tabblad “Gebruikers/groepen”
2.	Kies “Nieuwe gebruiker toevoegen”
3.	Vul de gebruikersnaam in
4.	Maak een wachtwoord aan voor de gebruiker (2 maal invoeren ter verificatie)
5.	Selecteer de gewenste rol onder “Rollen voor service default”
6.	Herhaal deze stappen voor alle gebruikers die u wilt aanmaken.
Nu kunt u de rollen authenticeren voor de gegevens. Ga daarvoor als volgt te werk:
1.	Ga naar “Gegevenstoegang”
2.	Kies “Nieuwe regel toevoegen”
3.	Kies de omgeving OIV
4.	Kies het gewenste Autorisatie niveau (Admin, Read, Write)
5.	Selecteer de rollen welke u dit niveau toe wilt kennen.
6.	Herhaal deze stappen voor elke Autorisatie niveau (3x)
Omdat u specifieke autorisatie toewijst op de OIV omgeving is deze niet meer publiekelijk zichtbaar, tenzij ANONYMOUS is ingesteld.
Zie ook onderstaande screenshots ter verduidelijking.
 
 
