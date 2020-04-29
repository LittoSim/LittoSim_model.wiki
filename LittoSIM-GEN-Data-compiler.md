# LittoSIM-GEN
LittoSIM-GEN is a project that aims at extending the LittoSIM model to many territories in metropolitan France (low sandy coasts, estuary coasts, cliff coasts, ...). LittoSIM is a participatory simulation platform that aims at modeling the effects of coastal flooding on inhabited areas and the impact of land use management and defense measures on the extent of flood events.

## LittoSIM-GEN model
LittoSIM is implemented as a participatory computer game through a set of agent-based models under the GAMA platform. The graphical interface of LittoSIM uses the features of GAMA. Network communications use the Apache ActiveMQ wrapper to run the game between different participants over the network. The flooding module integrates a 2D hydrodynamical model called LISFLOOD-FP.

## LittoSIM-GEN data
LittoSIM is a data-specific model that needs predefined data files and formats to run correctly. These files represent different spatial aspects of the study area that are deemed necessary to approach the problem of coastal flooding management.

The next table lists all the necessary files to run the LittoSIM model. Files marked as primary must be downloaded from dedicated geospatial databases to provide real relevant data (districts, urban_plan, land_cover, buildings, coastal_defenses, coastline, spa, rpp, dem, and file.bdy). Some files (roads, water) are optional and can be omitted as they serve only for visualization purposes.

The other files marked as secondary in the table (convex_hull, buffer_in_100m, land_use, rugosity, and file.bci) are created based on primary shapefiles using GIS and data processing techniques.

|File|Type|Nature|Description|
|----|----|------|-----------|
|districts|shapefile|primary|the districts of the study area|
|convex_hull|shapefile|secondary|a rectangular buffer enveloping the study area|
|buffer_in_100m|shapefile|secondary|a buffer of 100m inside the districts’ shape|
|land_use|shapefile|secondary|a grid of land use and planning cells|
|urban_plan|shapefile|primary|the local urban plan (PLU: Plan Local d’Urbanisme) specifying the town planning|
|land_cover|shapefile|primary|the Corine Land Cover (CLC) specifying the land cover type|
|buildings|shapefile|primary|the buildings of the study area|
|roads|shapefile|primary|lines representing principal roads (optional)|
|water|shapefile|primary|lines representing principal rivers (optional)|
|coastline|shapefile |primary|a line representing the coast|
|coastal_defenses|shapefile |primary|dunes and dikes protecting the coast|
|spa|shapefile|primary|natural and special protected areas|
|rpp|shapefile|primary|the risk prevention plan of flooding risk areas|
|dem|raster|primary|the digital elevation model (soil altitude) grid|
|rugosity|raster|secondary|soil roughness (resistance to water) grid|
|file.bdy|text|primary|a time series of the water elevation scenario|
|file.bci|text|secondary|geographical boundaries of the domain|

The LittoSIM model require these files to have a specified data structure as depicted in the next table. Besides theses attributes, all shapefiles have an additional automatic ID of type integer.

|File|Attribute|Type|Values|Description|
|----|---------|----|------|-----------|
|districts|dist_code|String||unique code of the district|
|         |dist_pop|Double||total population|
|buildings|bld_type|String|{Residential, Other}|type of the building|
|urban_plan|unit_code|Integer|[1,5]|PLU type of the area|
|land_cover|cover_type|Integer|{111, …, 523}|CLC type (44 classes)|
|coastal_defenses|dist_code|String||district code of the object|
|                |type|String|{Dike, Dune}|type of the object|
|                |status|String|{Good, Medium, Bad}|status of the object|
|                |alt|Double||the altitude of the object|	
|                |height|Double||height of the object|			
|land_use|unit_code|Integer|[1,5]|type of the cell|
|        |sub_type|Integer||sub-type of the cell|
|        |unit_pop|Integer||the population of the cell|
|        |dist_code|String||district code of the cell|


## LittoSIM-GEN data compiler
LittoSIM-GEN data compiler is a couple of processing script (R) and configuration (XML) files to transform raw data (shapefiles and rasters) gathered from different sources to the structure required by LittoSIM inputs (previous tables).

### Shapefiles and rasters
#### Mapping configuration file (XML)
The following XML file is conceived to allow the structuration and the mapping (linking) between input and output data. XML tags make the correspondance between input files/attributes, their output format/name, and precise the transformations to make. 

```XML
<!-- @Authors: Ahmed Laatabi
     @Description: This file stores the structures and the
     mapping of LittoSIM input and output data -->

<?xml version="1.0" encoding="UTF-8" standalone="no" ?>

<mapping>
    <app-name>rochefort</app-name>
    <!-- Folders to read and write files -->
    <input-files>rochefort_input_files</input-files>
    <output-files>rochefort_output_files</output-files>
    <!-- The land use grid size. 200 means the cells will be 200mx200m -->
    <grid-cell-size>200</grid-cell-size>

    <!-- shape files that need no attributes. An ID of type integer is generated for each file -->
    <file output-name="roads.shp" input-name="routes.shp"></file>
    <file output-name="coastline.shp" input-name="TCH.shp"></file>
    <file output-name="rpp.shp" input-name="PPR.shp"></file>
    <file output-name="spa.shp" input-name="ZPS.shp"></file>
    <file output-name="water.shp" input-name="COURS_D_EAU.shp"></file>
    <file output-name="dem.asc" input-name="recalcul_mnt_val_pt.asc"></file>

    <!-- Each file/attribute is read as [input-name] and renamed to [output-name] -->
    <!-- replace replaces attribute values -->  
    <file output-name="buildings.shp" input-name="BATIMENT.shp">
        <attribute output-name="bld_type" type="string">
            <input-name>USAGE1</input-name>
            <replace value="Résidentiel">Residential</replace>
            <replace value="*">Other</replace>
        </attribute>
    </file>

    <file output-name="urban_plan.shp" input-name="sig_agglo_PLU_ZONE_URBA_c.shp">
        <attribute output-name="unit_code" type="string">
            <input-name>typezone</input-name>
            <replace value="N">1</replace>
            <replace value="NA">1</replace>
            <replace value="Nh">1</replace>
            <replace value="Nj">1</replace>
            <replace value="Nr">1</replace>
            <replace value="U">2</replace>
            <replace value="UA">2</replace>
            <replace value="AU">4</replace>
            <replace value="AUb">4</replace>
            <replace value="AUc">4</replace>
            <replace value="A">5</replace>
            <replace value="Ax">5</replace>
            <replace value="AUs">7</replace>
        </attribute>
    </file>
	
    <file output-name="land_cover.shp" input-name="CLC18_FR.shp">
        <attribute output-name="cover_type" type="string">
	    <input-name>CODE_18</input-name>
        </attribute>
    </file>
    
    <file output-name="districts.shp" input-name="COMMUNE_clip_m_Charente2.shp">
        <attribute output-name="dist_code" type="string">
	    <input-name>INSEE_COM</input-name>
	</attribute>
	<attribute output-name="dist_pop" type="integer">
	    <input-name>POPULATION</input-name>
	</attribute>
        <!-- codes of the active districts (the area that will be played in the game) -->
        <active-districts>
            <district>17299</district>
            <district>17353</district>
            <district>17375</district>
            <district>17484</district>
        </active-districts>
    </file>

    <file output-name="coastal_defenses.shp" input-name="defense_cote1_JS_nonull.shp">
        <attribute output-name="dist_code" type="string">
            <input-name>GroupID</input-name>
        </attribute>
        <attribute output-name="type" type="string">
            <input-name>Position</input-name>
            <replace value="Digue levee">DIKE</replace>
            <replace value="*">DUNE</replace>
        </attribute>
        <attribute output-name="status" type="string">
            <input-name>etat</input-name>
            <replace value="*">GOOD</replace>
        </attribute>
        <attribute output-name="alt" type="double">
            <input-name>MAX_POINT_</input-name>
        </attribute>
        <attribute output-name="height" type="double">
            <input-name>Height</input-name>
        </attribute>
    </file>
	
    <!-- The rugosity grid is generated as a raster of nrowsxncols with a resolution,
     based on the land_cover file. manning tags replaces each value of the land cover
     classes with the corresponding manning coefficient -->
    <rugosity>
        <nrows>472</nrows>
        <ncols>730</ncols>
        <resolution>20</resolution>
        <manning value="111">0.12</manning>
	<manning value="112">0.12</manning>
	<manning value="121">0.12</manning>
	<manning value="122">0.12</manning>
	<manning value="123">0.12</manning>
	<manning value="131">0.04</manning>
	<manning value="142">0.03</manning>
		
	<manning value="211">0.032</manning>
	<manning value="231">0.04</manning>
	<manning value="242">0.06</manning>
	<manning value="243">0.04</manning>
		
        <manning value="311">0.15</manning>
		
        <manning value="411">0.055</manning>
	<manning value="421">0.055</manning>
	<manning value="423">0.025</manning>
	
	<manning value="511">0.025</manning>
	<manning value="512">0.025</manning>
	<manning value="522">0.025</manning>
	<manning value="523">0.02</manning>
    </rugosity>
</mapping>
```

#### Processing script file (R)
The following processing script reads the previous configuration file and transforms source data according to the target structure and to the set of transformations to make.

```R

```

### LISFLOOD files
The generated file is the "bci" file that we get from the characteristics (boundaries) of some study area shapefiles (convex hull and districts).

![Capture](https://user-images.githubusercontent.com/15381143/80583784-f6073a00-8a10-11ea-9bbc-2b7e327e4143.png)

The configuration file specifies the required parameters to make the automatic generation possible.
* **app-name**: application name, which will be used to name the points.
* **inputs-files**: the folder containing the convex hull and district files.
* **direction**: the side where the segments will be located (W, E, N or S).
* **segments** : the number of segments in each side (direction).

```XML
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<convex-hull-to-bci>

<app-name>rochefort</app-name>
<input-files>rochefort_output_files</input-files>

<direction>W</direction>
<segments>4</segments>
<direction>S</direction>
<segments>1</segments>

</convex-hull-to-bci>
```

This configuration file is used by the following R script to extract boundaries and build segments:

```R
#############################################################################
# R script for generating data to the LittoSIM model						#
# @Authors: Ahmed Laatabi													#
# @Description: this script generates the bci file for Lisflood model		#
# by reading the convex_hull and districts shapefiles and parameters from 	#
# the XML input configuration file:
# It also generates the following files:									#
#	+ 															#
#############################################################################
library('XML')
library('methods')
library('rgdal')
library('rgeos')
library('sp')
library('stringr')

# reading the configuration file
config_file <- xmlTreeParse(file = 'convex_hull_to_bci.xml', useInternalNodes = TRUE);
config_node <- xmlRoot(config_file);

# reading processed input files
input_folder <- xmlValue(xmlElementsByTagName(el = config_node, 'input-files')[[1]]);
if(!file.exists(input_folder)){
	stop(paste(input_folder,': input files folder does not exist!'));
}

# reading parameters : the number and the direction of BCI segments
app_name 	<- xmlValue(xmlElementsByTagName(el = config_node, 'app-name')[[1]]);
lista 		<- xmlElementsByTagName(el = config_node, 'direction');
directions 	<- c(xmlValue(lista[[1]]), xmlValue(lista[[2]]));
lista 		<- xmlElementsByTagName(el = config_node, 'segments');
my_segments <- as.integer(c(xmlValue(lista[[1]]), xmlValue(lista[[2]])));

# shapefiles 
convex_hull <- readOGR(dsn = input_folder, layer = 'convex_hull', verbose=FALSE);
districts <- readOGR(dsn = input_folder, layer = 'districts', verbose=FALSE);

bounds <- convex_hull@bbox;

if (directions[1] == 'E'){
	my_bound1 <- c(bounds[1,2],bounds[2,1]);
	my_bound2 <- c(bounds[1,2],bounds[2,2]);
	if (directions[2] == 'S'){
		my_bound3 <- c(bounds[1,1],bounds[2,1]);
	} else{ # N
		my_bound3 <- c(bounds[1,1],bounds[2,2]);
	}
} else{ # W
	my_bound1 <- c(bounds[1,1],bounds[2,1]);
	my_bound2 <- c(bounds[1,1],bounds[2,2]);
	if (directions[2] == 'S'){
		my_bound3 <- c(bounds[1,2],bounds[2,1]);
	} else{ # N
		my_bound3 <- c(bounds[1,2],bounds[2,2]);
	}
}

coords 		<- matrix(c(my_bound1,my_bound2,my_bound3,my_bound1), ncol = 2, byrow=TRUE);
spoly 		<- SpatialPolygons(list(Polygons(list(Polygon(coords)), ID = "a")), proj4string= CRS(proj4string(convex_hull)));
my_shapes 	<- disaggregate (raster::intersect(spoly, convex_hull - districts));
my_shp 		<- my_shapes[1,];

for (ix in (2:length(my_shapes))){
	if(my_shapes@polygons[[ix]]@area > my_shp@polygons[[1]]@area){
		my_shp <- my_shapes[ix,];
	}
}

bounds <- my_shp@bbox;
xinterv <- (bounds[1,2] - bounds[1,1]) / my_segments[2]; # S or N
yinterv <- (bounds[2,2] - bounds[2,1]) / my_segments[1]; # E or W

str_to_save <- "";
bnd <- bounds[2,2];
for (ix in(1:my_segments[1])){
	str_to_save <- paste(str_to_save, directions[1], '\t\t', as.integer(bnd), '\t\t', as.integer(bnd - yinterv), '\t\tHVAR', '\t\t', directions[1] , '_', app_name, ix, '\n', sep='');
	bnd <- bnd - yinterv;
}
bnd <- bounds[1,2];
for (ix in(1:my_segments[2])){
	str_to_save <- paste(str_to_save, directions[2], '\t\t', as.integer(bnd), '\t\t', as.integer(bnd - xinterv), '\t\tHVAR', '\t\t', directions[2] , '_', app_name, ix, '\n', sep=''); 
	bnd <- bnd - xinterv;
}

writeLines(str_to_save, paste(app_name,".bci",sep=''));
```