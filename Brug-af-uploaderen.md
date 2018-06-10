# Intro
 
FKG uploader har til formål at få fil-baseret data indlæst i [OpenFKG](https://github.com/OpenFKG/fkg-postgresql) databasen.

## Start

Start FKG Uploader her: [fkg.mapcentia.com/apps/FKGuploader](https://fkg.mapcentia.com/apps/FKGuploader/)

Log ind og start upload ved klik på "Upload filer". Der popper nu et vindue op.

Der kan nu enten trækkes og slippes filer ind i vinduet eller også kan knappen "Tilføj filer" anvendes.

Følgende formater er understøttet: Shape, MapInfo, GeoJSON, GML, Mif/Mid og FileGDB. 

Ved Shape og MapInfo skal alle filsættets dele tilføjes. Dvs. .shp, .dbf og .shx ved Shape og .tab, .dat, .id og .map ved MapInfo

Du kan også uploade datasæt pakket med zip eller rar. En FileGDB folder skal være pakket. 

Man skal angive to ting ved upload:
1. Hvilken tabel data skal uploades til og
2. Hvilken tegnkodning data har.

Ang. #1. Så er det pt. kun `t_5710_born_skole_dis`, at der kan uploades til.

Ang. #2. Hvis dataene indholder danske bogstaver (eller andre specialtegn), skal tegnkodningen angives rigtigt. Hvis det angives til UTF8 men er LATIN1 fås denne fejl:

> ERROR 1: COPY statement failed.
> ERROR:  invalid byte sequence for encoding "UTF8": 0xf8

Hvis omvendt, at der angives LATIN1 og dataene er kodet i UTF8 fås ingen fejl, men danske bogstaver bliver kodet forkert.

Valg af tegnkodning er underordnet hvis der ikke er danske bogstaver i dataene.

## Upload af filer
Upload startes ved klik på "Start upload". En række trin sker nu på serveren:
1. Data indlæses i en midlertidig tabel. Her tjekkes om dataene overhovedet kan indlæses i en tabel.
2. Den midlertidig tabel tjekkes nu efter om alle de obligatoriske felter findes. Hvis nogle mangler fås en fejl, fx:

> Obligatorisk felt 'bruger_id' mangler

3. Hvis alle felter er der, overføres dataene fra den midlertidige tabel til OpenFKG datamodellen. Her sker et tjek af om dataene opflyder modellens forskellige krav. Hvis ikke fås en database genereret fejl, fx

> SQLSTATE[23503]: Foreign key violation: 7 ERROR:  insert or update on table "t_5710_born_skole_dis_t" violates foreign key constraint "t_5710_born_skole_dis_d_basis_trin_starttrin_fk"

> DETAIL:  Key (starttrin_kode)=(0) is not present in table "d_basis_trin".

Her er det feltet `starttrin_kode`, som ikke må have talværdien 0.

Hvis dataene er valide bliver de indsat i modellen, og man får: 

> Indsatte nye id'er:

> c463e568-8d7c-11e7-ba48-0242ac120015

> c4651e38-8d7c-11e7-ba48-0242ac120015

Bemærk, at enten bliver alle data fra et filsæt indsat eller ingen.

VIGTIGT * VIGTIGT * VIGTIGT  
Søg for at `objekt_id` feltet tomt. Ellers vil systemet forsøge at opdatere i stedet for at insætte.   

## Opdatering af FKG data
Opdatering af allerede indsatte data kan gøres på to måder:
1. Gennem WFS vha. MapInfo eller QGIS.  
2. Upload af datasæt med `objekt_id` udfyldt.   

Ang. #1: WFS Service URL'en: https://fkg.mapcentia.com/wfs/username@fkg/fkg/25832   

Udskift **username** med dit brugernavn (fx "kom851@fkg"). Når du gemmer en ændring (i MapInfo el. QGIS)  vil du blive bedt om at taste brugernavn og kodeord. Her skal du bruge "**username**@fkg" som brugernavn og dit udleverede kodeord.   

Servicen er testet i QGIS og MapInfo.

Ang. #2: Hvis et datasæt uploades med feltet `objekt_id` udfyldt sker en opdatering af det eks. objekt. Her et eksempel på en respons:

>Opdatere id'er:

>ca8945fa-8d81-11e7-b4e9-0242ac120015

>ca897cc8-8d81-11e7-b4e9-0242ac120015

>

>Indsatte nye id'er:

>ca885820-8d81-11e7-b4e9-0242ac120015

>ca8902ac-8d81-11e7-b4e9-0242ac120015   

VIGTIGT * VIGTIGT * VIGTIGT *  
Hvis en uploaded fil har `objekt_id` udfyldt, men id'erne ikke findes i databasen, får man alligevel at vide, at id'erne er opdaterede. Vi arbejder på at give et resultat som viser hvilke features, som reelt er opdaterede. 

## Felt aliaser i filer
Da visse filformater har en begræsning i længden af feltoverskrifter, KAN forkortede udgaver anvendes i alle formater.

Rækkefølgen og typen af felter er underordnet. Der må også gerne være andre felter i datasættet.

`"t_5710_born_skole_dis" => [
                "objekt_id" => ["objekt_id", false, "uuid"],
                "cvr_kode" => ["cvr_kode", true, "int"],
                "bruger_id" => ["bruger_id", true, "varchar"],
                "oprindkode" => ["oprindkode", true, "int"],
                "statuskode" => ["statuskode", true, "int"],
                "off_kode" => ["off_kode", true, "int"],

                "udd_distrikt_nr" => ["udd_d_nr", false, "int"],
                "udd_distrikt_navn" => ["udd_d_nv", false, "varchar"],
                "udd_distrikt_type_kode" => ["udd_tpkode", false, "int"],
                "starttrin_kode" => ["strtr_kode", false, "int"],
                "sluttrin_kode" => ["slutr_kode", false, "int"],
                
                "noegle" => ["noegle", false, "varchar"],
                "sagsnr" => ["sagsnr", false, "varchar"],
                "link" => ["link", false, "varchar"],
                "geometri" => ["the_geom", true, "geometry"],
            ]`

`bruger_id: bruger_id`

`oprindkode: oprindkode`

`statuskode: statuskode`

`off_kode: off_kode`

**Valgfrie felter**

`objekt_id: objekt_id`

`udd_distrikt_nr: udd_d_nr`

`udd_distrikt_navn: udd_d_nv`

`udd_distrikt_type_kode: udd_tpkode`

`starttrin_kode: strtr_kode`

`sluttrin_kode: slutr_kode`

`noegle: noegle`

`sagsnr: sagsnr`

`link: link`

### Udstilling af data
Alle FKG lagene kon ses her: https://fkg-kort.mapcentia.com  

### Testdata
Du kan hente et eksempel dataset i Shape format her: 
https://github.com/mapcentia/FKGuploader/tree/master/data