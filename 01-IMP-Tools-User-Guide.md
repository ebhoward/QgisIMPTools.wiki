IMP Tools for QGIS v2.1

The tools include:
- Node and segment from road center line
- Segment gradient
- Adjust segment gradient
- Drainage deadspot
- Road casing
- Landuse
- Platform extended to road center line
- Calculate cut and fill
- Platform access point
- Adjust platform and create access points
- Auto adjust road gradient and platform elevation
- Quick 3d data


The tools are available from the QGIS >Processing Toolbox >Scripts when installed correctly.

Caveat: the tools have not undergone rigorous unit testing and may abort when incorrect input is encountered.  You are welcome to help modify and improve the code.  

The tools look up the project_folder, project_crs variables and apply style files from the qsettings folder.  These must be correctly set up - see the installation instructions in the README file at the download site.