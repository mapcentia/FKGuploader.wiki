# Intro
 
FKG uploader har til formål at få fil-baseret data indlæst i [OpenFKG](https://github.com/OpenFKG/fkg-postgresql) databasen.

## Start

Start FKG Uploader her: [fkg.mapcentia.com/apps/FKGuploader](https://fkg.mapcentia.com/apps/FKGuploader/)

Log ind og start upload ved klik på "Upload filer". Der popper nu et vindue op.

Der kan nu enten trækkes og slippes filer ind i vinduet eller også kan knappen "Tilføj filer" anvendes.

Følgende formater er understøttet: Shape, MapInfo, GeoJSON (skal have fil-extension `.geojson`), GML (skal have fil-extension `.gml`), Mif/Mid og FileGDB.    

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

Ang. **#1**: WFS Service URL'en: https://fkg.mapcentia.com/wfs/username@fkg/fkg/25832   

Udskift **username** med dit brugernavn (fx "kom851@fkg"). Når du gemmer en ændring (i MapInfo el. QGIS)  vil du blive bedt om at taste brugernavn og kodeord. Her skal du bruge "**username**@fkg" som brugernavn og dit udleverede kodeord.   

Servicen er testet i QGIS og MapInfo.

Ang. **#2**: Hvis et datasæt uploades med feltet `objekt_id` udfyldt sker en opdatering af det eks. objekt. Her et eksempel på en respons:

>Opdatere id'er:

>ca8945fa-8d81-11e7-b4e9-0242ac120015

>ca897cc8-8d81-11e7-b4e9-0242ac120015

>

>Indsatte nye id'er:

>ca885820-8d81-11e7-b4e9-0242ac120015

>ca8902ac-8d81-11e7-b4e9-0242ac120015   

VIGTIGT * VIGTIGT * VIGTIGT *  
Hvis en uploaded fil har `objekt_id` udfyldt, men id'erne ikke findes i databasen, får man alligevel at vide, at id'erne er opdaterede. Vi arbejder på at give et resultat som viser hvilke features, som reelt er opdaterede. 

### Hvis man ikke kan benytte WFS-T og skal slette objekter?
Den nuværende løsning forudsætter, at data vedligeholdes ved brug af WFS-T, herunder sletning af data. Hvis det af hensyn til arbejdsgange i kommunen ikke er muligt i den konkrete situation at benytte denne arbejdsgang, kan data slettes ved direkte kontakt til MapCentia. Så ved ved ændringer, der kræver sletning, skal man sende en mail til Martin Høgh (mh@mapcentia.com) med identifikation af de objekter, som skal slettes.   

## Felt aliaser i filer
Da visse filformater har en begræsning i længden af feltoverskrifter, KAN forkortede udgaver anvendes i alle formater.

Rækkefølgen og typen af felter er underordnet. Der må også gerne være andre felter i datasættet.   

Nedenfor ses hvilke felter, der kan forkortes.

   
### t_5710_born_skole_dis

`"udd_distrikt_nr" => "udd_d_nr"    `
    
`"udd_distrikt_navn" => "udd_d_nv"    `
    
`"udd_distrikt_type_kode" => "udd_tpkode"    `
    
`"starttrin_kode" => "strtr_kode"    `
    
`"sluttrin_kode" => "slutr_kode"    `
    
### t_5711_and_dis
`"an_distrikt_nr" => "an_dis_nr"    `
    
`"an_distrikt_navn" => "an_dis_na"    `
    
`"an_distrikt_type_kode" => "an_dis_ty_k"    `

### t_5712_plej_aeldr_dis
`"plej_distrikt_nr" => "pl_dis_nr"    `
    
`"plej_distrikt_navn" => "pl_dis_na"    `
    
`"plej_distrikt_type_kode" => "pl_dis_ty_k"   `   
    
### t_5713_prog_stat_dis
`"prog_distrikt_nr" => "pro_dis_nr"    `
    
`"prog_distrikt_navn" => "pro_dis_na"    `
    
`"prog_distrikt_type_kode" => "pro_di_ty_k"    `
    

### Udstilling af data
Alle FKG lagene kon ses her: https://fkg-kort.mapcentia.com/app/fkg/?config=/api/v2/configuration/fkg/configuration_fkg_udgivet_5f465f5d3181f687353260.json

### Services
Data kan hentes via to forskellige services:   
1. WFS   
2. SQL  
   
#### 1. WFS
Servicen endpoint findes her:   
https://fkg.mapcentia.com/ows/fkg/fkg    

Eksempel på et GetFeature kald med filter på kommunekode:

`https://fkg.mapcentia.com/ows/fkg/fkg?VERSION=2.0.0&SERVICE=wfs&REQUEST=GetFeature&TYPENAME=fkg.t_5710_born_skole_dis&SRSNAME=EPSG:25832&FILTER=<Filter><PropertyIsEqualTo><PropertyName>kommunekode</PropertyName><Literal>751</Literal></PropertyIsEqualTo></Filter>`    

#### 2. SQL   
Service endpoint:   
https://fkg.mapcentia.com/api/v2/sql/fkg

Eksempel på et SELECT kald med WHERE på kommunekode:

`https://fkg.mapcentia.com/api/v2/sql/fkg?srs=25832&q=SELECT * FROM fkg.t_5710_born_skole_dis WHERE kommunekode=751`   

Læs mere om muligheder i SQL API'et her: [http://mapcentia.screenstepslive.com/s/da/m/24713/l/852354-sql](http://mapcentia.screenstepslive.com/s/da/m/24713/l/936374-sql)   


### Testdata
Du kan hente et eksempel dataset i Shape format her: 
https://github.com/mapcentia/FKGuploader/tree/master/data