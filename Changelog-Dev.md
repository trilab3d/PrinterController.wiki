- [Controller Version 1.1.5.dev7](#controller-version-115dev7)
- [Controller Version 1.1.5.dev3](#controller-version-115dev3)
- [Controller Version 1.1.5.dev2](#controller-version-115dev2)
- [Controller Version 1.1.5.dev1](#controller-version-115dev1)
- [Controller Version 1.1.4.dev12](#controller-version-114dev12)
- [Controller Version 1.1.4.dev11](#controller-version-114dev11)
- [Controller Version 1.1.4.dev10](#controller-version-114dev10)
- [Controller Version 1.1.4.dev9](#controller-version-114dev9)
- [Controller Version 1.1.4.dev8](#controller-version-114dev8)
- [Controller Version 1.1.4.dev7](#controller-version-114dev7)
- [Controller Version 1.1.4.dev6](#controller-version-114dev6)
- [Controller Version 1.1.4.dev5](#controller-version-114dev5)
- [Controller Version 1.1.4.dev4](#controller-version-114dev4)
- [Controller Version 1.1.4.dev3](#controller-version-114dev3)
- [Controller Version 1.1.4.dev2](#controller-version-114dev2)
- [Controller Version 1.1.4.dev1](#controller-version-114dev1)
- [Controller Version 1.1.3.post1](#controller-version-113post1)
- [Controller Version 1.1.3.rc8](#controller-version-113rc8)
- [Controller Version 1.1.3.dev22](#controller-version-113dev22)
- [Controller Version 1.1.3.dev21](#controller-version-113dev21)
- [Controller Version 1.1.3.rc7](#controller-version-113rc7)
- [Controller Version 1.1.3.dev20](#controller-version-113dev20)
- [Controller Version 1.1.3.dev19](#controller-version-113dev19)
- [Controller Version 1.1.3.dev18](#controller-version-113dev18)
- [Controller Version 1.1.3.rc5](#controller-version-113rc5)
- [Controller Version 1.1.3.dev17](#controller-version-113dev17)
- [Controller Version 1.1.3.dev16](#controller-version-113dev16)
- [Controller Version 1.1.3.dev15](#controller-version-113dev15)
- [Controller Version 1.1.3.dev14](#controller-version-113dev14)
- [Controller Version 1.1.3.dev13](#controller-version-113dev13)
- [Controller Version 1.1.3.dev12](#controller-version-113dev12)
- [Controller Version 1.1.3.dev11](#controller-version-113dev11)
- [Controller Version 1.1.3.dev10](#controller-version-113dev10)
- [Controller Version 1.1.2.post2](#controller-version-112post2)
- [Controller Version 1.1.2.post1](#controller-version-112post1)
- [Controller Version 1.1.2.rc3](#controller-version-112rc3)
- [Controller Version 1.1.2.dev8](#controller-version-112dev8)
- [Controller Version 1.1.2.dev4](#controller-version-112dev4)
- [Controller Version 1.1.2.dev3](#controller-version-112dev3)
- [Controller Version 1.1.2.dev2](#controller-version-112dev2)
- [Controller Version 1.1.2.dev1](#controller-version-112dev1)
- [Controller Version 1.1.1.dev13](#controller-version-111dev13)
- [Controller Version 1.1.1.dev12](#controller-version-111dev12)
- [Controller Version 1.1.1.dev11](#controller-version-111dev11)
- [Controller Version 1.1.1.dev10](#controller-version-111dev10)
- [Controller Version 1.1.1.dev9](#controller-version-111dev9)
- [Controller Version 1.1.1.dev8](#controller-version-111dev8)
- [Controller Version 1.1.1.dev7](#controller-version-111dev7)
- [Controller Version 1.1.1.dev6](#controller-version-111dev6)
- [Controller Version 1.1.1.dev5](#controller-version-111dev5)
- [Controller Version 1.1.1.dev4](#controller-version-111dev4)
- [Controller Version 1.1.1.dev3](#controller-version-111dev3)
- [Controller Version 1.1.1.dev2](#controller-version-111dev2)
- [Controller Version 1.1.0](#controller-version-110)

Controller Version 1.1.5.dev7
====================

New features:
- Pridano ukladani ukladani Axis skew compensation do config-override.g

Controller Version 1.1.5.dev3
====================

Improved:
- Increasing the current of the FlexPrint extruder motor - increasing the maximum retraction speed
- Added support for google drive shortcuts

Controller Version 1.1.5.dev2
====================

Bug fixes:
- Fixed filament purge macro stuck

Controller Version 1.1.5.dev1
====================

New features:
- Added link to full version changelog

Controller Version 1.1.4.dev12
====================

Improved:
- Change tool naming convenience

Controller Version 1.1.4.dev11
====================

Bug fixes:
- Fix GUI

Controller Version 1.1.4.dev10
====================

Bug fixes:
- Nastaven final DiveHeight pro AzteQ Plus Industrial na 2mm

Improved:
- Changed AzteQ Industrial Load, Unload, Purge filament temperature to 250 degrees

Controller Version 1.1.4.dev9
====================

Bug fixes:
- Opravene makro Printing_Purge.g, pridana obnova teploty extruderu po safety casovaci
- Opravene kroky Titan extruderu pro rodinu AzteQ
- Opravena delka bowdenu v makru Load, Unload, Purge pro AzteQ Plus Industrial

Improved:
- Uzivatelska makra Load, Unload, Purge nyni volaji systemova makra - odstranuje duplicitu gcodu

Controller Version 1.1.4.dev8
====================

Bug fixes:
- Pridan status M1115 S3 pro mobilni aplikaci

Controller Version 1.1.4.dev7
====================

Bug fixes:
- Aktivovana komora pro AzteQ Plus Industrial v mobilni aplikaci
- Zkracena purge line pro AzteQ Plus, AzteQ Plus Industrial
- Leveling radius nastaven na 160mm pro AzteQ Plus, AzteQ Plus Industrial

Controller Version 1.1.4.dev6
====================

Bug fixes:
- Opraven stitek pro AzteQ Plus Industrial

New features:
- Pridana podpora pro nove BLE moduly

Improved:
- Added tolerance to Z-Probe offset change to run full calibration

Controller Version 1.1.4.dev5
====================

Bug fixes:
- Upravena tolerance teplotniho rozdilu cidel komory na 50°C

Controller Version 1.1.4.dev4
====================

New features:
- Pridana podpora pro AzteQ Plus Industrial

Controller Version 1.1.4.dev3
====================

Bug fixes:
- Fixed heater fault protection tolerance

Controller Version 1.1.4.dev2
====================

Bug fixes:
- Fixed heater fault protection
- Fixed Google Drive shareable link input validation

Controller Version 1.1.4.dev1
====================

New features:
- Added connection to Google Drive - print files directly from Drive

Improved:
- Updated PrusaSlicer to version 2.3.3

Controller Version 1.1.3.post1
====================

Bug fixes:
- Fixed default Printhead configuration file
- Fixed chamber temperature tolerance for cooling

Controller Version 1.1.3.rc8
====================

New features:
- Updated PrusaSlicer to version 2.3.2

Controller Version 1.1.3.dev22
====================

Bug fixes:
- Prodlouzeny cas PID pro komoru
- Opravena chyba mobilni aplikace - Invalid tool number

Controller Version 1.1.3.dev21
====================

Bug fixes:
- Modified temperature presets

New features:
- Pridany parametry Dive height do konfiguracniho souboru tiskove hlavy a tiskoveho platu
- Pridana podpora M301 H? v konfiguracnim souboru tiskove hlavy
- M109, M190, M191 defaultne ceka na teplotu v tolerancnim pasmu +-1C, tzn ceka i na zchlazeni

Improved:
- Potlaceni hlasky Stopped at height pri oklepavani trysky u AzteQ
- Lehce vycistene a sjednocene konfiguracni soubory

Controller Version 1.1.3.rc7
====================

Bug fixes:
- Temporarily disabled Mosaic Canvas due to communication interface change
- Confirm reading the change log on the close button

New features:
- Pridan novy mod pro M1990 - tuning rychlosti tiskoveho ventilatoru - vice Asana

Controller Version 1.1.3.dev20
====================

Bug fixes:
- Zobrazeni hlasek spojenych s otevrenymi dvermi v mobilni aplikaci

New features:
- Automaticky reset heater fault po vymene tiskove hlavy

Improved:
- Spinac dveri AzteQ - docasne jednorazove vypnuti bez nutnosti ulozeni nastaveni

Controller Version 1.1.3.dev19
====================

New features:
- Pridana podpora pro snimac dveri AzteQ - pozastaveni tisku pri otevreni

Controller Version 1.1.3.dev18
====================

Bug fixes:
- Opraveny update duet2 novych desek

Controller Version 1.1.3.rc5
====================

Improved:
- Added filament specific chamber temperature to PrusaSlicer for AzteQ Industrial

Controller Version 1.1.3.dev17
====================

Improved:
- Added filament specific chamber temperature to PrusaSlicer for AzteQ Industrial

Controller Version 1.1.3.dev16
====================

Bug fixes:
- Opraven AzteQ Industrial purge-line.g
- Opraveny makra load/unload filament

New features:
- Podpora pro desku prepinani napeti ventilatoru
- Pridan tiskovy profil Canvas pro AzteQ Industrial

Improved:
- Opraveny tiskove profily PrusaSlicer pro AzteQ Industrial

Controller Version 1.1.3.dev15
====================

New features:
- New printer label generator, support for AzteQ

Improved:
- Smazana teplota panelu v zavorce u teploty komory
- Upraveny system nestandardnich bedu
- Zvysen teplotni limit pro bocni panely
- Opravene purge-line.g soubory pro vsechny verze AzteQ

Controller Version 1.1.3.dev14
====================

New features:
- Added extruder temperature preset 150°C
- Added support for custom printpad dimension
- Added develop AzteQ Industrial printing profiles

Controller Version 1.1.3.dev13
====================

Bug fixes:
- Fixed RepRap 3.x.x firmware update

Controller Version 1.1.3.dev12
====================

Bug fixes:
- Added support for new naming template

Controller Version 1.1.3.dev11
====================

Bug fixes:
- Initialize Duet3 stock board

Controller Version 1.1.3.dev10
====================

Bug fixes:
- Fix AzteQ extruder motor direction
- Fix AzteQ probing procedure

Controller Version 1.1.2.post2
====================

Bug fixes:
- Fix SD card update error

Controller Version 1.1.2.post1
====================

Bug fixes:
- Fix external USB camera issue
- Fix internal SD card update error

Controller Version 1.1.2.rc3
====================

New features:
- Notification of possible updates of the Delta Control mobile app

Controller Version 1.1.2.dev8
====================

New features:
- Waiting for the printhead to cool before printing
- Mechanical probing to improve the first layer

Controller Version 1.1.2.dev4
====================

Bug fixes:
- Fixed mobile application connection to AzteQ

New features:
- Added flag hasATX, hasChamber for mobile application

Improved:
- Onboard camera temporarily disabled during file upload, increases file upload speed

Controller Version 1.1.2.dev3
====================

Bug fixes:
- Filament change during printing and pause

Controller Version 1.1.2.dev2
====================

Bug fixes:
- Fix dropdown chamber temperatures

Improved:
- Allowed gcode file upload when printer busy

Controller Version 1.1.2.dev1
====================

Bug fixes:
- Z-Probe calibration limits

New features:
- AzteQ support for heated chamber

Improved:
- Deactivated macro execution during printing

Controller Version 1.1.1.dev13
====================

New features:
- Added slicer profiles for PrusaSlicer 2.3.0
- Added slicer profiles for CANVAS

Controller Version 1.1.1.dev12
====================

Improved:
- Updated PrusaSlicer to 2.3.0-rc2 version

Controller Version 1.1.1.dev11
====================

Bug fixes:
- Fixed DeltaControl app no filament dialog

Improved:
- Updated PrusaSlicer to 2.3.0-beta2 version

Controller Version 1.1.1.dev10
====================

Bug fixes:
- Fixed disable update during printing
- Disable the home and upload&start buttons

Improved:
- Fixed text wrapping of the current offset value

Controller Version 1.1.1.dev9
====================

Improved:
- Updated KISSlicer PETG bed temperature
- Updated KISSlicer start gcode - added purge line gcode G1009

Controller Version 1.1.1.dev8
====================

Bug fixes:
- Fixed shortcut SHIFT + Q
- Fixed javascript error readyState

Improved:
- Updated PrusaSlicer to 2.3.0-beta1 version

Controller Version 1.1.1.dev7
====================

Bug fixes:
- Fixed sorting of TWC log entries on MacOS

Controller Version 1.1.1.dev6
====================

Improved:
- Updated default FlexPrint extruder steps/mm for FlexPrint 2

Controller Version 1.1.1.dev5
====================

Bug fixes:
- Fixed G1/G2/G3 intermediate position outside machine limits error

Controller Version 1.1.1.dev4
====================

Bug fixes:
- Fixed incorrect height of the first layer after full calibration(3 round)

Improved:
- Updated PrusaSlicer to 2.3.0-alpha4 version

Controller Version 1.1.1.dev3
====================

New features:
- Dialog what's new after the update
- PrusaSlicer added printing profiles for 0.8 nozzle (PLA, PETG)

Improved:
- Updated KISSlicer printing profiles

Controller Version 1.1.1.dev2
====================

New features:
- Added CRC checksum check when uploading file from web interface

Controller Version 1.1.0
====================

