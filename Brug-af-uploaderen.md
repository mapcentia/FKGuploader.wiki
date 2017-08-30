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

Ang. #1. Så er det pt. kun t_5710_born_skole_dis, at der kan uploades til.

Ang. #2. Hvis dataene indholder danske bogstaver (eller andre specialtegn), skal tegnkodningen angives rigtigt. Hvis det angives til UTF8 og er LATIN1 fås denne fejl:

    ERROR 1: COPY statement failed.
    ERROR:  invalid byte sequence for encoding "UTF8": 0xf8

Hvis omvendt, at der angives LATIN1 og dataene er kodet i UTF8 fås ingen fejl, men danske bogstaver bliver kodet forkert.

Bemærk, at der er kun HVIS der er danske bogstaver i dataene, at valg af tegnkodning betyder noget.

## Upload
Upload startes ved klik på "Start upload"