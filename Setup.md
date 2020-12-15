# Setting up Microsoft Excel
## DefineLCA
Define impact categories, flowables, units, and compartments for used in other sheets
## DefineFFs
SDMs: Includes a table to describe the spatial distribution matrices (SDMs, or SDMats).  The SDM is the geospatial intersection of two different polygons, creating a matrix of the polygon IDs of each of the inputs, where the matrix value of the intersection of the row and column represents area fraction.  SDMs are used in creating a ‘GeoPath’ (see below).  Calculation options include:

•	Force the intersection value to be 1 (used, for example, when mapping NEWS2 drainage to LME, as area is not used in this case).
•	Create a new SDM as the element by element product of two that other SDMs

GeoFFi: geometry files for an individual fate factor.  For example, 
•	The freshwater eutrophication fate factor has a 0.5° grid cell, and this GeoFFi would link to that 0.5° shapefile.
•	The air source receptor matrix has a 2 x 2.5° grid cell.

FFi: descriptions of the individual fate factors, or components of fate factors.  (Note that an SDM could be such a component, as we transform between different polygons.)

GeoPath: an ordinal combination of all the fate factors required to make an FF “pathway.” For example,
•	Freshwater eutrophication has just one fate factor (the published FF relates emission to receiving directly).  
•	Marine eutrophication due to air emissions couples the air source-receptor matrix (conceptually the same as an FF) with an LME fate factor.  Note that an air-LME SDM is also an intermediate step in this pathway.
GeoTot: descriptions of all the pathways required to make and overall fate factor.  For example,
•	Freshwater eutrophication has just one pathway.
•	Marine eutrophication from air emissions has three pathways, air to LME, air to freshwater to LME, and air to soil to LME.
DefineCalc
This is the master calculation setup.  Each row describes the following:
* Impact category
* Flow
* Units: start and end
* Compartments: emitting and receiving
* GeoTot (the spatial/GIS connection between the emitting and receiving compartments)
* Aggregation target
* Projection (the projection can affect the area calculations)
* Calculation type (default or sensitivity: that this appears that in a column in the output allowing for filtering), and if needed, sensitivity type (also for filtering)
* Sector for likelihood (agricultural, non-agricultural, or general)
* Data for likelihood (if two datasets are combined, there is also an input to describe how they should be weighted)
