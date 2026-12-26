# FRC Swerve Drivebase
![image of the drivebase](screenshot.png)
An FRC swerve drivebase made in solidworks for personal practice.
[Check it out in 3d!](https://thecheetoman.github.io/cheetocad/FRCDrivebaseSplit/FRCDrivebaseLoader.html)
> Left click to rotate, right click and move to pan, and use mouse buttons to interact with edrawings menus

## Features
 - 4x SDS Mk5n swerve modules with a Kraken x60 and Kraken x44
 - Modeled electronics including
    - Power Distribution Hub
    - Pigeon 2.0 IMU
    - Circuit breaker
    - Allen Bradley RSL
    - Battery
    - Systemcore Controller
    - Mini Power Distribution Hub
    - 2x Voltage Regulator Modules
 - 1x2 in. Box tubing with gussets
 - Bumpers

## Local setup
All parts of the assembly should be in this folder, but if there are any rebuild errors in the assembly, open a github issue.
### Requirements
 - Git
 - Solidworks 2026 or newer
### Cloning
```
git clone https://github.com/thecheetoman/FRCSwerveDrivebaseCAD
```
### Opening and file structure
For the main assembly, double click or open `FullAssembly.SLDASM`
For drivebase related parts, such as the tubing, gussets, bumpers, mounts, and bellpan, look in the `1000 DRIVETRAIN` folder. If you are looking for any COTS (Common Off The Shelf) parts, look in the `0000 COTS` folder.

## AI use disclosure:
This project did not use any AI throughout its creation.