- [Controller Version 1.1.4](#controller-version-114)
- [Controller Version 1.1.3](#controller-version-113)
- [Controller Version 1.1.2](#controller-version-112)
- [Controller Version 1.1.1](#controller-version-111)
- [Controller Version 1.1.0](#controller-version-110)

Controller Version 1.1.4
====================

Bug fixes:
- Fixed heater fault protection
- Fixed Google Drive shareable link input validation
- Fixed heater fault protection tolerance
- Upravena tolerance teplotniho rozdilu cidel komory na 50°C
- Opraven stitek pro AzteQ Plus Industrial
- Aktivovana komora pro AzteQ Plus Industrial v mobilni aplikaci
- Zkracena purge line pro AzteQ Plus, AzteQ Plus Industrial
- Leveling radius nastaven na 160mm pro AzteQ Plus, AzteQ Plus Industrial
- Pridan status M1115 S3 pro mobilni aplikaci
- Opravene makro Printing_Purge.g, pridana obnova teploty extruderu po safety casovaci
- Opravene kroky Titan extruderu pro rodinu AzteQ
- Opravena delka bowdenu v makru Load, Unload, Purge pro AzteQ Plus Industrial
- Nastaven final DiveHeight pro AzteQ Plus Industrial na 2mm
- Fix GUI

New features:
- Added connection to Google Drive - print files directly from Drive
- Pridana podpora pro AzteQ Plus Industrial
- Pridana podpora pro nove BLE moduly

Improved:
- Updated PrusaSlicer to version 2.3.3
- Added tolerance to Z-Probe offset change to run full calibration
- Uzivatelska makra Load, Unload, Purge nyni volaji systemova makra - odstranuje duplicitu gcodu
- Changed AzteQ Industrial Load, Unload, Purge filament temperature to 250 degrees
- Change tool naming convenience

Controller Version 1.1.3
====================

Bug fixes:
- Fix AzteQ extruder motor direction
- Fix AzteQ probing procedure
- Initialize Duet3 stock board
- Added support for new naming template
- Fixed RepRap 3.x.x firmware update
- Opraven AzteQ Industrial purge-line.g
- Opraveny makra load/unload filament
- Opraveny update duet2 novych desek
- Zobrazeni hlasek spojenych s otevrenymi dvermi v mobilni aplikaci
- Temporarily disabled Mosaic Canvas due to communication interface change
- Confirm reading the change log on the close button
- Modified temperature presets
- Prodlouzeny cas PID pro komoru
- Opravena chyba mobilni aplikace - Invalid tool number
- Fixed default Printhead configuration file
- Fixed chamber temperature tolerance for cooling

New features:
- Added extruder temperature preset 150°C
- Added support for custom printpad dimension
- Added develop AzteQ Industrial printing profiles
- New printer label generator, support for AzteQ
- Podpora pro desku prepinani napeti ventilatoru
- Pridan tiskovy profil Canvas pro AzteQ Industrial
- Pridana podpora pro snimac dveri AzteQ - pozastaveni tisku pri otevreni
- Automaticky reset heater fault po vymene tiskove hlavy
- Pridan novy mod pro M1990 - tuning rychlosti tiskoveho ventilatoru - vice Asana
- Pridany parametry Dive height do konfiguracniho souboru tiskove hlavy a tiskoveho platu
- Pridana podpora M301 H? v konfiguracnim souboru tiskove hlavy
- M109, M190, M191 defaultne ceka na teplotu v tolerancnim pasmu +-1C, tzn ceka i na zchlazeni
- Updated PrusaSlicer to version 2.3.2

Improved:
- Smazana teplota panelu v zavorce u teploty komory
- Upraveny system nestandardnich bedu
- Zvysen teplotni limit pro bocni panely
- Opravene purge-line.g soubory pro vsechny verze AzteQ
- Opraveny tiskove profily PrusaSlicer pro AzteQ Industrial
- Added filament specific chamber temperature to PrusaSlicer for AzteQ Industrial
- Added filament specific chamber temperature to PrusaSlicer for AzteQ Industrial
- Spinac dveri AzteQ - docasne jednorazove vypnuti bez nutnosti ulozeni nastaveni
- Potlaceni hlasky Stopped at height pri oklepavani trysky u AzteQ
- Lehce vycistene a sjednocene konfiguracni soubory

Controller Version 1.1.2
====================

Bug fixes:
- Z-Probe calibration limits
- Fix dropdown chamber temperatures
- Filament change during printing and pause
- Fixed mobile application connection to AzteQ
- Fix external USB camera issue
- Fix internal SD card update error
- Fix SD card update error

New features:
- AzteQ support for heated chamber
- Added flag hasATX, hasChamber for mobile application
- Waiting for the printhead to cool before printing
- Mechanical probing to improve the first layer
- Notification of possible updates of the Delta Control mobile app

Improved:
- Deactivated macro execution during printing
- Allowed gcode file upload when printer busy
- Onboard camera temporarily disabled during file upload, increases file upload speed

Controller Version 1.1.1
====================

Bug fixes:
- Fixed incorrect height of the first layer after full calibration(3 round)
- Fixed G1/G2/G3 intermediate position outside machine limits error
- Fixed sorting of TWC log entries on MacOS
- Fixed shortcut SHIFT + Q
- Fixed javascript error readyState
- Fixed disable update during printing
- Disable the home and upload&start buttons
- Fixed DeltaControl app no filament dialog

New features:
- Added CRC checksum check when uploading file from web interface
- Dialog what's new after the update
- PrusaSlicer added printing profiles for 0.8 nozzle (PLA, PETG)
- Added slicer profiles for PrusaSlicer 2.3.0
- Added slicer profiles for CANVAS

Improved:
- Updated KISSlicer printing profiles
- Updated PrusaSlicer to 2.3.0-alpha4 version
- Updated default FlexPrint extruder steps/mm for FlexPrint 2
- Updated PrusaSlicer to 2.3.0-beta1 version
- Updated KISSlicer PETG bed temperature
- Updated KISSlicer start gcode - added purge line gcode G1009
- Fixed text wrapping of the current offset value
- Updated PrusaSlicer to 2.3.0-beta2 version
- Updated PrusaSlicer to 2.3.0-rc2 version

Controller Version 1.1.0
====================

